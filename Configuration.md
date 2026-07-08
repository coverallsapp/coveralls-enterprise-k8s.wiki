# Configuration

This page explains the values you set in your `my-values.yaml`. It's organized by area so you can find what you need; the chart's `values.example.yaml` (in the tarball) is the copy-and-fill template, and the chart's `README.md` lists the required values in brief.

> **Applies to:** chart `v0.2.13` · app `v4.1.32`.

Only a handful of values are **required**; everything else has a working default. Required fields are called out below.

---

## Image

```yaml
image:
  repository: ghcr.io/coverallsapp/coveralls-enterprise
  tag: "4.1.32"
  pullSecretName: coveralls-ghcr-pull   # required when pulling from our private registry
```

- **`repository`** — leave as the default to pull from our registry, or point it at your own mirror.
- **`tag`** — the app version. The chart ships pinned to the version it was validated against; override only when you intend to move versions (see [Upgrades](Upgrades)).
- **`pullSecretName`** — the name of the image-pull secret you created in [Getting Started](Getting-Started). If you mirror the image into a registry your cluster already has access to (e.g. AKS + ACR with managed identity), you can set this to `""`.

**Mirroring (recommended for production):** pull the image once, push it to your internal registry, set `image.repository` to your mirror, and use your registry's own pull secret. Your cluster then doesn't depend on an external token at runtime.

---

## Core settings (required)

```yaml
hostname: coveralls.example.com   # no scheme
adminEmail: admin@example.com
secretToken: "<openssl rand -hex 64>"
dbEncKey: "<openssl rand -hex 32>"
```

- **`hostname`** — where the install is reached, without `https://`.
- **`adminEmail`** — whoever signs in via OAuth with this email is granted admin rights automatically.
- **`secretToken`** — Rails secret key base. Generate with `openssl rand -hex 64`. Treat it as a secret — reference it from a pre-created Secret (see **Bring your own Secrets** below) rather than pasting it here.
- **`dbEncKey`** — the database encryption key, used to encrypt sensitive database columns (stored OAuth tokens and similar). **Required, and must be at least 32 characters** — a shorter key crash-loops the app at startup with an unrelated-looking error (`ArgumentError: too few arguments`). New install: generate with `openssl rand -hex 32`. Migrating from a prior install: set it to that install's `DB_ENC_KEY`, exactly, or existing data won't decrypt. **Irreplaceable — never change or lose it**; everything the install encrypts is bound to it. The full story, including migration cases, is on [Database & PostgreSQL](Database-and-PostgreSQL). Referenceable from a pre-created Secret like `secretToken` (see **Bring your own Secrets** below).

## Bring your own Secrets (keep credentials out of your values file)

**Requires:** chart `v0.2.11+`; the GitHub/GitLab/SMTP/Bitbucket toggles also need app `v4.1.32+` (chart `v0.2.12`+ deploys it by default).

Values files tend to end up in git, CI logs, and `helm get values` output. Every credential the chart accepts can instead be **referenced from a Kubernetes Secret you create yourself** — by hand, or synced from your vault (e.g. Azure Key Vault via ExternalSecrets). The credential then never passes through Helm at all.

One Secret can hold everything, under these key names:

```bash
kubectl create secret generic coveralls-app-secrets \
  --namespace=coveralls \
  --from-literal=secret-token="$(openssl rand -hex 64)" \
  --from-literal=db-enc-key="<your DB encryption key>" \
  --from-literal=github-client-id="<OAuth App client id>" \
  --from-literal=github-client-secret="<OAuth App client secret>" \
  --from-literal=github-pr-comment-api-key="<PR commenter token>"
```

```yaml
# my-values.yaml — references only, no credentials
secretToken: ""
secretTokenExistingSecret: "coveralls-app-secrets"
dbEncKey: ""
dbEncKeyExistingSecret: "coveralls-app-secrets"
github:
  enabled: true
  type: enterprise
  host: github.example.com
  # clientId / clientSecret / prCommentApiKey left empty — they come from the Secret
  existingSecret: "coveralls-app-secrets"
```

The same pattern covers `gitlab` (`gitlab-client-id`, `gitlab-client-secret`), `smtp` (`smtp-password`), `bitbucket` (`bitbucket-oauth-consumer-key`), and external PostgreSQL (`postgresql.external.existingSecret`, key `url`). Key names are overridable — see the chart README's "Bring your own Secrets" table for the complete list.

Rules to know:

- **Inline OR referenced, never both.** If a credential has an inline value while its `existingSecret` is set, the install fails and names the field. When migrating, delete the inline value in the same edit — and always pass your full values file (`--reuse-values` merges the old inline value back in and trips this check).
- **These toggles are opt-in per integration.** A block that's disabled, or not pointed at a Secret, is never checked and requires nothing.
- **Missing required keys fail loudly.** If a referenced Secret or key doesn't resolve, new pods refuse to start (`CreateContainerConfigError` — the pod events name exactly what's missing) while existing pods keep serving. The optional keys (`github-client-id`, `github-pr-comment-api-key`) may simply be absent.
- **Rotation needs a restart.** Pods read referenced values at start-up. After rotating a value in the Secret, restart the three app tiers (only they read the credentials — this leaves Redis/Memcached/Postgres alone; drop the worker-heavy line if that tier is disabled):

  ```bash
  kubectl rollout restart --namespace <NAMESPACE> \
    deploy/<RELEASE>-coveralls-enterprise-web \
    deploy/<RELEASE>-coveralls-enterprise-worker \
    deploy/<RELEASE>-coveralls-enterprise-worker-heavy
  ```

- **`dbEncKey` rules still apply** when referenced: at least 32 characters, and the value must match what your data was encrypted with — referencing it is a good moment to confirm that, not to generate a new key.

---

## License

```yaml
license:
  customer: acme-corp     # your organization name, from your agreement
  seats: 25
  expiresAt: "2027-03-01" # ISO 8601 date
```

These come from your agreement — your Coveralls contact provides them. They're displayed in the app (e.g. on the settings screen).

---

## Database (required)

A managed PostgreSQL service is strongly recommended for production. The full discussion — connection strings, the in-cluster option, the encryption key, and how your data is protected on install — is on **[Database & PostgreSQL](Database-and-PostgreSQL)**. In brief:

```yaml
postgresql:
  external:
    enabled: true
    # Recommended: reference a Secret you create, rather than inlining the URL
    existingSecret: coveralls-postgres-creds
    existingSecretKey: url
    # Or inline (less safe — visible in your values file):
    # url: "postgres://user:pass@host:5432/coveralls"
```

---

## Redis

In-cluster Redis is the default and is fine for most installs:

```yaml
redis:
  inCluster:
    enabled: true
    persistence:
      enabled: true
      storageClass: ""   # empty = cluster default
      size: 5Gi
```

Set `redis.inCluster.enabled: false` and configure an external endpoint if you require a managed Redis (e.g. Azure Cache for Redis).

---

## Memcached

Memcached is the app's Rails cache backend — it caches hot lookups (e.g. a pull request's base build). The chart ships a small in-cluster memcached by default:

```yaml
memcached:
  inCluster:
    enabled: true
    memoryLimitMb: 256   # max cache size, in MB
  external:
    enabled: false
    servers: ""          # comma-separated host:port list, e.g. "cache-1:11211,cache-2:11211"
```

It's a cache only — no persistence, nothing to back up. If it's ever unavailable the app degrades to cache misses: results stay correct, the database just works a little harder. To use an external cache instead, set `memcached.inCluster.enabled: false` and list your endpoints in `memcached.external.servers`.

---

## Ingress and TLS

```yaml
ingress:
  enabled: true
  className: nginx        # required if your cluster has no default IngressClass
  proxyBodySize: "100m"   # max request body (coverage uploads, large diffs)
  proxyReadTimeout: "60"  # upstream read timeout, seconds
  proxySendTimeout: "60"  # upstream send timeout, seconds
  annotations: {}
  tls:
    enabled: true
    secretName: coveralls-tls   # required when tls.enabled
```

- **`className`** — your Ingress Controller's class: `nginx`, `traefik`, `azure-application-gateway`, etc.
- **`proxyBodySize` / `proxyReadTimeout` / `proxySendTimeout`** — request-size and timeout limits, shipped as defaults because coverage uploads and large PR diffs can produce sizable requests. Ingress controllers ship small defaults (nginx-ingress caps request bodies at **1 MB**), which reject those requests with `413 Request Entity Too Large` or `504 Gateway Timeout`. The chart's defaults match the packaged VM installer (100 MB body, 60-second timeouts). They render as `nginx.ingress.kubernetes.io/*` annotations, so **on nginx-ingress they take effect automatically**. Raise `proxyBodySize` (e.g. `"250m"`) for very large coverage payloads; set any of the three to `""` to omit it.
- **`annotations`** — free-form, controller-specific tuning, merged with the limits above (yours win on key conflicts). Common examples:

  ```yaml
  annotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
  ```

- **`tls.secretName`** — the TLS secret you created, or one cert-manager provisions. For cert-manager, add its issuer annotation (as above) under `annotations`.

**Not on nginx-ingress?** The `proxy*` annotations are simply ignored by other controllers — set the equivalent limits on **your controller or gateway** instead. On **Azure Application Gateway** the request-size cap lives on the gateway / WAF policy, not on the Ingress: raise **Maximum request body size** and **Maximum file upload size** on the WAF policy (their defaults are far below 100 MB), and set the request timeout on the gateway's backend HTTP settings or via `appgw.ingress.kubernetes.io/request-timeout: "60"`.

Your Ingress Controller terminates HTTPS and forwards plain HTTP to the web service. It must pass `X-Forwarded-Proto: https` upstream (standard controllers do this by default) — see [Operations](Operations) for why this matters.

---

## GitHub (sign-in)

```yaml
github:
  enabled: true
  type: enterprise          # "public" for github.com, "enterprise" for GHES
  host: github.example.com  # required when type: enterprise
  clientId: "<from your OAuth App>"
  clientSecret: "<from your OAuth App>"
  prCommentApiKey: ""       # optional — enables coverage comments on PRs
```

Create the OAuth App on your provider with:

- **Homepage URL:** `https://<your-hostname>`
- **Callback URL:** `https://<your-hostname>/auth/github/callback`

If your install's hostname changes later, update the OAuth App's callback URL to match.

- **`prCommentApiKey`** — a GitHub API key for the user that coverage comments on pull requests are posted as. That user needs permission to comment on the relevant repos. Leave empty to disable PR comments.

> GitLab and Bitbucket sign-in are also supported — see the optional integrations below.

---

## Read-only mode

```yaml
readOnlyMode: false
```

When ON, the install stops accepting new coverage uploads and webhooks (they receive `HTTP 503` with a `Retry-After` header) and shows a site-wide banner, while everything stays viewable. Use it during database migrations or maintenance windows. The toggle procedure and verification steps are on [Operations](Operations).

---

## Sizing

The defaults suit roughly 10–100 active users. Scale horizontally with replicas and vertically with heap.

| Tier | Replicas | Heap (`memoryMax`) | CPU req | CPU limit |
|---|---|---|---|---|
| Web | 2 | 4 GB | 500m | 2 |
| Worker | 2 | 4 GB | 500m | 2 |
| Heavy worker | 1 | 8 GB | 1 | 4 |
| Redis (in-cluster) | 1 | 256Mi req / 1Gi limit | 100m | 1 |
| Memcached (in-cluster) | 1 | 128Mi req / 384Mi limit | 50m | 500m |

```yaml
web:
  replicas: 2
  memoryMax: 4            # JVM max heap, in GB
  resources:
    requests: { cpu: "500m", memory: "2Gi" }
    limits:   { cpu: "2",    memory: "5Gi" }

worker:
  replicas: 2
  memoryMax: 4
  concurrency: 5         # Sidekiq threads per pod
  resources:
    requests: { cpu: "500m", memory: "2Gi" }
    limits:   { cpu: "2",    memory: "5Gi" }

workerHeavy:
  enabled: true          # set false if you don't need queue isolation
  replicas: 1
  memoryMax: 8
  concurrency: 2
  resources:
    requests: { cpu: "1", memory: "4Gi" }
    limits:   { cpu: "4", memory: "9Gi" }
```

- **`memoryMax`** is the JVM max heap in GB. Leave roughly 1 GB of headroom between heap and the container memory `limit`.
- **`workerHeavy`** is a separate worker tier for large-repository and heavy coverage jobs — see [Operations](Operations). Disable it if you don't need that isolation.

A defaults-sized install needs about **12 vCPU and 20 GB RAM** across your nodes.

---

## Optional integrations

**Email (SMTP)** — required if you want email notifications (PR comments, welcome emails):

```yaml
smtp:
  enabled: true
  address: "smtp.example.com:587"
  authentication: "Plain"   # "Plain" | "CRAM-MD5" | "Login"
  username: "<smtp-user>"
  password: "<smtp-pass>"
```

**GitLab / Bitbucket** — enable only if your repositories live there:

```yaml
gitlab:
  enabled: false
bitbucket:
  enabled: false
```

---

## Where the authoritative list lives

For your exact chart version, `values.example.yaml` and `README.md` in the tarball are authoritative. This page explains the *choices*; those files are the canonical field list.
