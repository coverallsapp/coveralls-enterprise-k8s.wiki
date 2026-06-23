# Configuration

This page explains the values you set in your `my-values.yaml`. It's organized by area so you can find what you need; the chart's `values.example.yaml` (in the tarball) is the copy-and-fill template, and the chart's `README.md` lists the required values in brief.

> **Applies to:** Helm chart `v0.2.1`, app `v4.1.30`.

Only a handful of values are **required**; everything else has a working default. Required fields are called out below.

---

## Image

```yaml
image:
  repository: ghcr.io/coverallsapp/coveralls-enterprise
  tag: "4.1.30"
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
```

- **`hostname`** — where the install is reached, without `https://`.
- **`adminEmail`** — whoever signs in via OAuth with this email is granted admin rights automatically.
- **`secretToken`** — Rails secret key base. Generate with `openssl rand -hex 64`. Treat it as a secret; prefer storing it in a secrets manager.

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

A managed PostgreSQL service is strongly recommended for production. The full discussion — connection strings, the in-cluster option, and how your data is protected on install — is on **[Database & PostgreSQL](Database-and-PostgreSQL)**. In brief:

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

## Ingress and TLS

```yaml
ingress:
  enabled: true
  className: nginx        # required if your cluster has no default IngressClass
  annotations: {}
  tls:
    enabled: true
    secretName: coveralls-tls   # required when tls.enabled
```

- **`className`** — your Ingress Controller's class: `nginx`, `traefik`, `azure-application-gateway`, etc.
- **`annotations`** — controller-specific tuning. Common nginx examples:

  ```yaml
  annotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    nginx.ingress.kubernetes.io/proxy-body-size: "100m"
  ```

- **`tls.secretName`** — the TLS secret you created, or one cert-manager provisions. For cert-manager, add its issuer annotation (e.g. `cert-manager.io/cluster-issuer: letsencrypt-prod`) under `annotations`.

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
```

Create the OAuth App on your provider with:

- **Homepage URL:** `https://<your-hostname>`
- **Callback URL:** `https://<your-hostname>/auth/github/callback`

If your install's hostname changes later, update the OAuth App's callback URL to match.

> GitLab and Bitbucket sign-in are also supported — see the optional integrations below.

---

## Sizing

The defaults suit roughly 10–100 active users. Scale horizontally with replicas and vertically with heap.

| Tier | Replicas | Heap (`memoryMax`) | CPU req | CPU limit |
|---|---|---|---|---|
| Web | 2 | 4 GB | 500m | 2 |
| Worker | 2 | 4 GB | 500m | 2 |
| Heavy worker | 1 | 8 GB | 1 | 4 |
| Redis (in-cluster) | 1 | 256Mi req / 1Gi limit | 100m | 1 |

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
