# Operations

Day-to-day running of a Coveralls Enterprise install: checking what's healthy, reading logs, scaling, and the one HTTP quirk worth knowing.

> **Applies to:** Helm chart `v0.2.1`, app `v4.1.30`.
>
> Examples assume the release is named `coveralls` in the `coveralls` namespace, so resources are named `coveralls-coveralls-enterprise-<component>`. Substitute your release name if different.

---

## What's running

```bash
kubectl get pods --namespace coveralls
helm list --namespace coveralls          # shows chart + app version
```

You should see these Deployments, all Ready:

- **`web`** — the Rails web application (UI + API).
- **`worker`** — Sidekiq workers that process coverage.
- **`worker-heavy`** — workers for large-repo / heavy jobs (if enabled).
- **`redis`** / **`postgres`** — only if you run those in-cluster.

---

## Logs

```bash
# Web application
kubectl logs --namespace coveralls deploy/coveralls-coveralls-enterprise-web

# Workers
kubectl logs --namespace coveralls deploy/coveralls-coveralls-enterprise-worker
kubectl logs --namespace coveralls deploy/coveralls-coveralls-enterprise-worker-heavy

# Follow live, with a tail window
kubectl logs --namespace coveralls deploy/coveralls-coveralls-enterprise-web -f --tail=100
```

These are the same logs a support bundle captures. If you're opening a support request, a **[support bundle](Support-Bundles)** is more useful to us than pasted log snippets.

---

## The `/health` endpoint and HTTPS

The app has a `/health` endpoint, but it **redirects HTTP to HTTPS** — so a health check has to look like it arrived over HTTPS or it gets a `301` instead of `200`.

- **In production this is automatic.** Your Ingress Controller terminates TLS and forwards `X-Forwarded-Proto: https`, which the app reads. Standard controllers (nginx-ingress, Traefik, Azure Application Gateway) do this out of the box.
- **Checking locally** (e.g. via port-forward, bypassing the ingress) you have to send the header yourself:

  ```bash
  kubectl port-forward --namespace coveralls svc/coveralls-coveralls-enterprise-web 8080:80 &
  curl -i -H "X-Forwarded-Proto: https" http://localhost:8080/health
  # Expect: HTTP/1.1 200 OK
  ```

If you get a `301`, you're missing that header (or your ingress isn't forwarding it). See [Troubleshooting](Troubleshooting).

---

## Scaling

Scale by editing your values file and running `helm upgrade` — that way the change survives future upgrades:

```yaml
web:
  replicas: 4
worker:
  replicas: 4
```

```bash
helm upgrade coveralls ./coveralls-enterprise \
  --namespace coveralls --values my-values.yaml
```

For a quick, temporary bump you can use `kubectl scale deploy/... --replicas=N`, but be aware the next `helm upgrade` resets it to the value in your file. The values file is the source of truth.

**Sizing guidance** (CPU/memory/heap defaults and the cluster minimum) lives on the [Configuration](Configuration) page.

---

## The heavy-worker tier

`worker-heavy` is a separate worker Deployment for large-repository and heavy coverage jobs, so a few big jobs don't starve everyday processing. It typically runs with more memory and lower concurrency than the regular worker (see the `workerHeavy` block in [Configuration](Configuration)).

- If your repositories are modest in size, you can set `workerHeavy.enabled: false` and run with just the regular worker tier.
- If you see heavy jobs backing up, raise `workerHeavy.replicas` (and give the pods enough memory `limits`).

The chart's structure also supports adding further worker Deployments bound to specific Sidekiq queues for finer isolation — ask your Coveralls contact if you think you need that.

---

## Restarting and rolling pods

```bash
# Roll the web tier (zero-downtime rolling restart)
kubectl rollout restart deploy/coveralls-coveralls-enterprise-web --namespace coveralls

# Watch the rollout
kubectl rollout status deploy/coveralls-coveralls-enterprise-web --namespace coveralls
```

A rolling restart replaces pods gradually, so the web tier stays available throughout (as long as you have more than one replica).

---

## Memory

`memoryMax` sets the JVM max heap (in GB) for the web and worker pods. The container memory `limit` should sit roughly 1 GB above the heap to leave headroom for non-heap memory — otherwise the pod can be OOM-killed by the kubelet even though the JVM thinks it's within budget. The defaults already account for this; preserve the gap if you tune them.

---

## Related

- [Configuration](Configuration) — every value, including sizing.
- [Upgrades](Upgrades) — moving to a new version.
- [Support bundles](Support-Bundles) — collecting diagnostics.
- [Troubleshooting / FAQ](Troubleshooting).
