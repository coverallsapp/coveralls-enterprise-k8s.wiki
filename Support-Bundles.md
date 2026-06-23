# Support bundles

When you open a support request, the most useful thing you can attach is a **support bundle** — a one-command diagnostic snapshot of your install. This page is the quick orientation. The chart ships a fuller reference, **`SUPPORT_BUNDLE.md`**, with a complete inventory of what's collected and how to inspect it before sharing.

> **Applies to:** Helm chart `v0.2.1`, app `v4.1.30`.

---

## What it is

A support bundle is a `.tar.gz` you generate on your own machine, using the open-source [Troubleshoot.sh](https://troubleshoot.sh) CLI. Nothing is uploaded automatically — **you** generate it, optionally inspect it, and choose whether to send it.

---

## Generate one

```bash
# One-time: install the CLI (either works)
brew install replicatedhq/replicated/support-bundle
# or
kubectl krew install support-bundle

# Collect (support-bundle.yaml ships with the chart)
support-bundle support-bundle.yaml \
  --namespace coveralls \
  --output ./coveralls-support-bundle.tar.gz \
  --interactive=false
```

The file is written to your current directory. Typical size is anywhere from ~100 KB to a few tens of MB, depending on log volume.

---

## What it does — and doesn't — collect

**Collected:**

- **Pod logs** for `web`, `worker`, and `worker-heavy` (and `redis`/`postgres` if in-cluster). This is the highest-value data — the same stream you'd see from `kubectl logs`.
- **Kubernetes resource state** — Deployments, Pods, Services, Ingresses, etc., as YAML (the same as `kubectl get -o yaml`).
- **Cluster/node context** — Kubernetes version, node count, per-node CPU/memory/disk snapshot.
- **Secret metadata** — the **names and presence** of Secrets only.

**Never collected:**

- ❌ The **values inside any Secret** — never. The collector is configured to capture names only.
- ❌ **Source code, coverage data, build records, or any database content** — the bundle runs no database queries.
- ❌ **HTTP request bodies**, user-uploaded files, or network packet captures.

The one nuance to be aware of: if your users' email addresses appear in normal HTTP access-log lines, those lines are part of the pod-log capture — exactly as they would be in `kubectl logs`. No other PII is collected.

---

## Inspect before you send

The bundle is just a `.tar.gz` — you can open it and check it before sharing:

```bash
tar xzf coveralls-support-bundle.tar.gz
cd coveralls-support-bundle
ls -R

# The highest-stakes file for privacy — should be ~150 bytes of metadata, no values:
cat secrets/coveralls/*.json
```

If you want to redact anything from the logs, extract, edit, and repackage — it's an ordinary tarball.

For the complete inventory, the parity table with the older Replicated bundle format, and the retention policy, see **`SUPPORT_BUNDLE.md`** in the chart tarball.

---

## Where to send it

Email it to **support@coveralls.io**, or use whatever support-case attachment mechanism your agreement specifies. Files of any size are fine.

---

## Related

- [Operations](Operations) — reading logs directly.
- [Troubleshooting / FAQ](Troubleshooting) — try these first; many issues are self-serve.
