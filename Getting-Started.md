# Getting Started

This page walks through a complete first install of Coveralls Enterprise on Kubernetes — from an empty namespace to signing in as an admin. It expands on the condensed steps in the chart's `README.md`; if you just want the short version, that file is in the tarball.

> **Applies to:** Helm chart `v0.2.2`, app `v4.1.30`. See [Home](Home) for version coverage.

Plan on **20–40 minutes**, most of which is waiting for the first image pull and the database to initialize.

---

## Before you begin

Have these ready:

- **A Kubernetes cluster, 1.24+**, with an **Ingress Controller** installed (nginx-ingress, Azure Application Gateway, Traefik, etc.), and `kubectl` + `helm` (3.10+) configured to reach it.
- **Your image pull token** — a token (and a username to go with it) issued by your Coveralls contact, delivered securely. It grants read-only access to the private container image.
- **The Helm chart.** The recommended way is to pull it straight from our registry by version (`oci://ghcr.io/coverallsapp/charts/coveralls-enterprise`), using the same username/token as the image — no download needed (see Step 4). A downloadable **tarball** is also available from your contact for air-gapped installs (unpack it to get the `./coveralls-enterprise` directory used below).
- **A TLS certificate** for the hostname you'll serve from — either as files (`tls.crt` / `tls.key`) or provisioned by cert-manager.
- **A PostgreSQL database.** A managed service (Azure Database for PostgreSQL, AWS RDS, GCP Cloud SQL) is strongly recommended for production. The chart can also run an in-cluster Postgres for evaluation — see [Database & PostgreSQL](Database-and-PostgreSQL).
- **An OAuth App** for sign-in on your provider (GitHub, GitLab, or Bitbucket). For GitHub Enterprise the callback URL is `https://<your-hostname>/auth/github/callback`.

---

## Step 1 — Create the namespace and the image pull secret

The container image is private, so the cluster needs credentials to pull it. Your Coveralls contact provides a **username** and a **token** together — use both here.

```bash
kubectl create namespace coveralls

kubectl create secret docker-registry coveralls-ghcr-pull \
  --namespace coveralls \
  --docker-server=ghcr.io \
  --docker-username=<username-from-your-contact> \
  --docker-password=<token-from-your-contact>
```

The secret name (`coveralls-ghcr-pull`) must match `image.pullSecretName` in your values file — that's the default, so leave both as-is unless you have a reason to change them.

> **Production tip:** rather than pull from our registry at runtime, mirror the image once into your own registry (Azure Container Registry, AWS ECR, etc.) and point `image.repository` at your mirror. Your cluster then doesn't depend on an external token to start pods. See [Configuration](Configuration).

---

## Step 2 — Create the TLS secret

Your Ingress Controller terminates HTTPS, so it needs your certificate as a Kubernetes secret:

```bash
kubectl create secret tls coveralls-tls \
  --namespace coveralls \
  --cert=path/to/tls.crt \
  --key=path/to/tls.key
```

If you use **cert-manager**, skip this and instead annotate the Ingress in your values file — see [Configuration](Configuration). The default secret name the chart looks for is `coveralls-tls`.

---

## Step 3 — Configure your values

Copy the template that ships with the chart and fill it in. This file ends up holding credentials, so keep it in your own private repo or a secrets manager — not ours.

```bash
cp values.example.yaml my-values.yaml
```

At minimum you must set:

- **`hostname`** — where you'll reach the install, e.g. `coveralls.example.com` (no `https://`).
- **`adminEmail`** — the email of the person who should get admin rights. Whoever signs in via OAuth with this email becomes an admin automatically.
- **`secretToken`** — generate with `openssl rand -hex 64`. Keep it secret.
- **`license.customer` / `license.seats` / `license.expiresAt`** — the values from your agreement; your contact provides these.
- **The database** — either `postgresql.external.enabled: true` with a connection string (recommended), or the in-cluster option for evaluation. Details and the safety story are on [Database & PostgreSQL](Database-and-PostgreSQL).
- **`ingress.className`** — your Ingress Controller's class (e.g. `nginx`), unless your cluster has a default.
- **`ingress.tls.secretName`** — the TLS secret from Step 2 (`coveralls-tls` by default).
- **`github.host` / `github.clientId` / `github.clientSecret`** — your OAuth App credentials (and `github.host` for GitHub Enterprise).

Every value, including sizing and optional integrations (email, GitLab, Bitbucket), is documented on the **[Configuration](Configuration)** page.

---

## Step 4 — Install

**Recommended — from the OCI registry.** Pull the chart by version (nothing to download or vendor). Log in once with the same username + token your contact provided, then install:

```bash
helm registry login ghcr.io -u <username-from-your-contact> -p <token-from-your-contact>

helm install coveralls oci://ghcr.io/coverallsapp/charts/coveralls-enterprise \
  --version 0.2.2 \
  --namespace coveralls \
  --values my-values.yaml \
  --timeout 15m
```

GitOps tools (Argo CD, Flux) can reference the same `oci://…` chart by version.

**Alternative — from the tarball** (e.g. air-gapped): install the unpacked chart directory instead:

```bash
helm install coveralls ./coveralls-enterprise \
  --namespace coveralls \
  --values my-values.yaml \
  --timeout 15m
```

A few things happen on first install:

- Kubernetes pulls the container image. **This is large and can take several minutes** the first time — the longer `--timeout` gives it room.
- A one-time database setup step runs automatically. On an **empty** database it creates the schema; on a database that **already has Coveralls data**, it only applies new migrations — it never drops or recreates your tables. The install waits for this to finish. (More on this in [Database & PostgreSQL](Database-and-PostgreSQL).)

The command returns once everything is up. If it times out while images are still pulling, that's usually not a failure — check pod status (next step) before re-running.

---

## Step 5 — Verify

**1. All pods are Ready, none crash-looping:**

```bash
kubectl get pods --namespace coveralls
```

You should see `web`, `worker`, and (if enabled) `worker-heavy`, plus `redis` and `postgres` if you're running those in-cluster — all `Running`/`Ready`.

**2. The Ingress exists and your DNS points at it:**

```bash
kubectl get ingress --namespace coveralls
```

Make sure DNS for your `hostname` resolves to your Ingress Controller's external address.

**3. The health endpoint responds.** The app redirects HTTP to HTTPS, so a health check needs to look like it arrived over HTTPS. In production your Ingress sets that automatically. To check from your laptop without DNS, port-forward and send the header yourself:

```bash
kubectl port-forward --namespace coveralls svc/coveralls-coveralls-enterprise-web 8080:80 &
curl -i -H "X-Forwarded-Proto: https" http://localhost:8080/health
# Expect: HTTP/1.1 200 OK
```

If you get a `301` instead of `200`, you're missing the `X-Forwarded-Proto: https` header — see [Troubleshooting](Troubleshooting).

**4. Sign in.** Open `https://<your-hostname>/` and sign in via your OAuth provider as the `adminEmail` you configured. You should land on the dashboard with admin rights.

---

## You're in — what next?

- **[Operations](Operations)** — checking health, reading logs, and scaling day to day.
- **[Upgrades](Upgrades)** — moving to a new version when one's available.
- **[Troubleshooting / FAQ](Troubleshooting)** — if any step above didn't go cleanly.
- Hit a problem you want help with? Collect a **[support bundle](Support-Bundles)** and email support@coveralls.io.
