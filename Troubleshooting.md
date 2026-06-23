# Troubleshooting / FAQ

Fixes for the issues people hit most often. If none of these resolve it, collect a **[support bundle](Support-Bundles)** and email support@coveralls.io.

> **Applies to:** Helm chart `v0.2.1`, app `v4.1.30`.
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

## `helm install` timed out

The first image pull is large and can outlast the default timeout. A timeout is **not necessarily a failure**:

```bash
kubectl get pods --namespace coveralls
```

If pods are still `ContainerCreating` / pulling, just wait — they'll come up. Use a longer `--timeout 15m` next time. If pods are actually failing, work through the relevant section above.

---

## Install / upgrade ran but the database step's logs are gone

The one-time database-setup Job cleans itself up on success, so its logs are short-lived. To confirm the schema is in place, query the database directly (or check that the app starts cleanly and you can sign in). The setup step is safe to let run again on the next `helm upgrade` — it only applies new migrations. See [Database & PostgreSQL](Database-and-PostgreSQL).

---

## Still stuck?

1. Collect a **[support bundle](Support-Bundles)**.
2. Email it to **support@coveralls.io** with a short description of what you expected and what you saw.

The bundle contains pod logs and resource state — never secret values — so it's safe to share and saves a round-trip.
