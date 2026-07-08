# Troubleshooting / FAQ

Fixes for the issues people hit most often. If none of these resolve it, collect a **[support bundle](Support-Bundles)** and contact support@coveralls.io.

> **Applies to:** chart `v0.2.13` · app `v4.1.32`.
>
> Examples assume release `coveralls` in namespace `coveralls`.

---

## Pods stuck in `ImagePullBackOff` / `ErrImagePull`

The cluster can't pull the private image. Check, in order:

1. **The pull secret exists and is referenced.** Its name must match `image.pullSecretName` (default `coveralls-ghcr-pull`).

   ```bash
   kubectl get secret coveralls-ghcr-pull --namespace coveralls
   ```

2. **The username and token are correct** — use the exact pair your Coveralls contact provided. Recreate the secret if unsure (delete, then re-create as in [Getting Started](Getting-Started)).
3. **The token hasn't expired.** Pull tokens are time-limited; if pulls suddenly start failing on a previously working install, ask your contact to reissue.
4. **A `denied` error** specifically means authentication/authorization — the token isn't valid for this image. That's almost always an expired or mistyped token.

Inspect the exact reason:

```bash
kubectl describe pod <pod-name> --namespace coveralls | grep -A5 Events
```

---

## Pods stuck in `CreateContainerConfigError`

The pod references a Kubernetes Secret (or a key inside one) that doesn't exist. The pod events name exactly which:

```bash
kubectl describe pod <pod-name> --namespace coveralls | grep -A5 Events
```

If you're referencing credentials from your own Secrets, make sure the Secret exists in the install namespace and holds the expected key names — see Configuration → Bring your own Secrets.

---

## `/health` returns `301` instead of `200`

The app redirects HTTP to HTTPS, so a request that doesn't look like HTTPS gets a `301`.

- **Checking via port-forward?** You're bypassing the ingress, so send the header yourself:

  ```bash
  curl -i -H "X-Forwarded-Proto: https" http://localhost:8080/health
  ```

- **Happening through your real hostname?** Your Ingress Controller isn't forwarding `X-Forwarded-Proto: https` upstream. Confirm TLS is terminated at the ingress and the controller passes that header (standard nginx-ingress / Traefik / App Gateway configs do).
- **Browser keeps redirecting `localhost`?** That's HSTS caching the earlier redirect. Use `http://127.0.0.1:...` instead of `localhost`, or clear the HSTS entry (`chrome://net-internals/#hsts`).

---

## OAuth sign-in fails or loops back

Almost always the OAuth App's **Callback URL** doesn't match your install:

- It must be exactly `https://<your-hostname>/auth/github/callback`.
- If you changed `hostname` after creating the OAuth App, update the App's callback URL to match.
- For GitHub Enterprise, confirm `github.host` is set to your GHES hostname and `github.type: enterprise`.
- Double-check `clientId` / `clientSecret` were copied without stray whitespace.

---

## Pods stuck in `Pending`

Usually the cluster can't satisfy the pods' CPU/memory requests.

```bash
kubectl describe pod <pod-name> --namespace coveralls | grep -A10 Events
```

If you see `Insufficient cpu` / `Insufficient memory`:

- Add node capacity, **or**
- Lower `replicas` and/or the `resources.requests` for `web` / `worker` in your values file (see [Configuration](Configuration)). A defaults-sized install wants roughly **12 vCPU and 20 GB RAM** across nodes.

A `Pending` PVC instead points at storage — confirm your `storageClass` exists, or leave it empty to use the cluster default.

---

## Database connection failures

Web/worker pods crash-loop with connection errors at startup. Check the three usual suspects:

1. **Reachability** — can the cluster reach the database host and port? Managed databases often need a firewall/VNet rule or private endpoint allowing your cluster's egress.
2. **Credentials & database** — the user, password, and database name in the connection string are correct, and the user can create tables / run migrations.
3. **TLS / `sslmode`** — many managed providers require SSL. Set `sslmode` in the connection string to what your provider expects (e.g. `?sslmode=require`).

```bash
kubectl logs deploy/coveralls-coveralls-enterprise-web --namespace coveralls | grep -i -E "pg|postgres|connection"
```

See [Database & PostgreSQL](Database-and-PostgreSQL) for the connection-string format.

---

## App crash-loops at startup with `ArgumentError: too few arguments`

Despite how it reads, this is almost always the database encryption key being **too short**: `dbEncKey` must be at least 32 characters (see [Database & PostgreSQL](Database-and-PostgreSQL)). Set a full-length key — `openssl rand -hex 32` produces 64 characters — and upgrade with your values file. The same error appears if the key is present but empty.

---

## Coverage uploads fail with HTTP 500 — `OpenSSL::Cipher::CipherError: mac check in GCM failed`

### Symptom

CI coverage uploads fail: every `POST /api/v1/jobs` returns HTTP 500, and the web pod logs show:

```text
method=POST path=/api/v1/jobs ... status=500 error='OpenSSL::Cipher::CipherError: mac check in GCM failed'
```

The dashboard may still look healthy — pages that only read coverage data keep working. Uploads break because the upload path is the first thing that needs to decrypt a stored credential.

### What it means

The app is failing to decrypt a value stored in the database because the current encryption key (`DB_ENC_KEY`, set by `dbEncKey` in your values — see [Database & PostgreSQL](Database-and-PostgreSQL)) is not the key that value was encrypted with. GCM is the AES encryption mode Coveralls uses for sensitive database columns; it includes a built-in authenticity check (the "mac") that only passes with the correct key — which is why a wrong key surfaces as "mac check failed" rather than as garbled data. The values in question are the stored OAuth tokens on user and repo records.

### Why this can happen

Early chart versions never set the key, so the app silently used its built-in default — everything written during that period is encrypted under the default. Current charts require an explicit `dbEncKey`; if the value you set doesn't match the key the existing data was written with, every decryption fails.

Confirm the signature:

```bash
kubectl logs --namespace coveralls deploy/coveralls-coveralls-enterprise-web | grep "mac check in GCM failed" | head -5
```

### Fix A — restore the matching key

*Use when the data was written under a known key — the app's built-in default (a pre-`dbEncKey` install), or a key you still have.*

1. **Obtain the correct key.** If the data was written under the built-in default, request it from Coveralls — it's shared via a secure channel; treat it as a production secret.
2. **Set it as `dbEncKey`** in your values, exactly as provided.
3. **Apply and restart** — a key change alone doesn't restart pods:

   ```bash
   helm upgrade coveralls oci://ghcr.io/coverallsapp/charts/coveralls-enterprise \
     --namespace coveralls --values my-values.yaml
   kubectl rollout restart --namespace coveralls \
     deploy/coveralls-coveralls-enterprise-web \
     deploy/coveralls-coveralls-enterprise-worker \
     deploy/coveralls-coveralls-enterprise-worker-heavy
   ```

4. **Verify** with one real CI coverage upload end-to-end, then **freeze the key**: store it in your secrets manager and supply the exact same string on every future deploy — never change it again.

### Fix B — keep the current key and reset the stored tokens

*Use when the original key is gone for good, or you're deliberately starting fresh.*

Important: just signing in again does NOT fix it — the sign-in flow reads the old stored token before replacing it, and crashes on the same error. The unreadable values have to be cleared first, from a Rails console, and then every affected user signs out and back in.

The full walkthrough — the console commands, a read-only decryption check to run first, and the verification steps for both fixes — is in the **User's Guide** (`USERS_GUIDE.md`) that ships in the chart tarball. If you're unsure which fix applies, contact Coveralls before changing anything: **the key is irreplaceable, and a wrong move here can make encrypted data permanently unrecoverable.**

---

## Coverage uploads rejected with `413` or timing out with `504`

Large coverage reports and large PR diffs produce big requests, and ingress controllers ship small defaults (nginx-ingress caps request bodies at 1 MB).

- **On nginx-ingress:** the chart already raises the limits (100 MB body, 60-second timeouts) via `ingress.proxyBodySize` / `proxyReadTimeout` / `proxySendTimeout`. If you still hit `413`, raise `proxyBodySize` further (e.g. `"250m"`); if you've overridden those values, check them.
- **On any other controller** (Azure Application Gateway, Traefik, etc.): those settings are ignored — set the equivalent limit on your controller or gateway. On Azure Application Gateway the cap lives on the **gateway / WAF policy**, not the Ingress. See [Configuration](Configuration) → Ingress and TLS.

---

## `helm install` timed out

The first image pull is large and can outlast the timeout. A timeout is **not necessarily a failure**:

```bash
kubectl get pods --namespace coveralls
```

If pods are still `ContainerCreating` / pulling, just wait — they'll come up. Use `--timeout 10m` (as in [Getting Started](Getting-Started)) to give the install room. If pods are actually failing, work through the relevant section above.

---

## `helm upgrade` fails immediately with a `nil pointer` template error

You upgraded with `--reuse-values` (or without your values file), so the new chart version's defaults were skipped. Nothing was deployed or harmed — re-run the upgrade passing `--values my-values.yaml`. See [Upgrades](Upgrades) for why this happens.

---

## `another operation (install/upgrade/rollback) is in progress`

A previous upgrade was interrupted and left Helm's release record half-written. Your data and running pods are unaffected. Recover by re-recording the current revision, then re-running the upgrade — the procedure is on [Upgrades](Upgrades).

---

## Install / upgrade ran but the database step's logs are gone

The one-time database-setup Job cleans itself up on success, so its logs are short-lived. To confirm the schema is in place, query the database directly (or check that the app starts cleanly and you can sign in). The setup step is safe to let run again on the next `helm upgrade` — it only applies new migrations. See [Database & PostgreSQL](Database-and-PostgreSQL).

---

## Still stuck?

1. Collect a **[support bundle](Support-Bundles)** — it saves as a local file you can review first.
2. Contact **support@coveralls.io** with a short description of what you expected and what you saw; your Coveralls contact will arrange how to share the bundle.

The bundle contains pod logs and resource state — never secret values — so sharing it saves a round-trip.
