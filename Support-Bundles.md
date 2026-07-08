# Support bundles

When you open a support request, the most useful thing you can have ready is a **support bundle** — a one-command diagnostic snapshot of your install. This page is the quick orientation. The chart ships a fuller reference, **`SUPPORT_BUNDLE.md`**, with a complete inventory of what's collected and how to inspect it before sharing.

> **Applies to:** chart `v0.2.13` · app `v4.1.32`. The one-command flow below needs chart `v0.2.9`+ — on an older chart, contact Coveralls; there is a no-upgrade fallback.

---

## What it is

A support bundle is a `.tar.gz` collected by the open-source [Troubleshoot.sh](https://troubleshoot.sh) tool, running in a short-lived pod **inside your cluster**. Nothing is installed on your machine (only `kubectl`, which you already have), and **nothing is uploaded anywhere** — the bundle is saved as a local file in your working directory. You generate it, optionally inspect it, and choose whether and how to share it.

The runner uses a dedicated **read-only** identity the chart ships: it can only `get`/`list` in the install namespace, cannot create, change, or delete anything, and cannot read other namespaces.

---

## Generate one

**1. Print the exact command for your install.** The command is personalized with your release name and namespace. Helm prints it at the end of every install and upgrade; reprint it any time:

```bash
helm get notes coveralls --namespace coveralls
```

**2. Run it.** For the default names (release `coveralls`, namespace `coveralls`) the command is:

```bash
kubectl run coveralls-support-bundle --rm -i --quiet --restart=Never \
  --namespace coveralls \
  --image=replicated/troubleshoot:0.130.0 \
  --overrides='{"apiVersion":"v1","spec":{"serviceAccountName":"coveralls-coveralls-enterprise-support-bundle"}}' \
  --command -- bash -c 'support-bundle configmap/coveralls/coveralls-coveralls-enterprise-support-bundle/support-bundle.yaml --namespace coveralls --interactive=false --auto-update=false -o /tmp/coveralls-support-bundle 1>&2 && sha256sum /tmp/coveralls-support-bundle.tar.gz 1>&2 && cat /tmp/coveralls-support-bundle.tar.gz' \
  > coveralls-support-bundle.tar.gz
```

Expect a few minutes on a production install; progress prints to the terminal. When it finishes, `coveralls-support-bundle.tar.gz` is in your current directory and the temporary pod has deleted itself — there is no cleanup step. Typical size is anywhere from ~100 KB to a few tens of MB, depending on log volume.

**3. Verify the file arrived intact.** Near the end of the terminal output is a checksum line — 64 hex characters followed by `/tmp/coveralls-support-bundle.tar.gz`. Run the matching command on the saved file and confirm it prints the same 64 characters:

```bash
sha256sum coveralls-support-bundle.tar.gz        # Linux
shasum -a 256 coveralls-support-bundle.tar.gz    # macOS
```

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

## Inspect before you share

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

## If something goes wrong

- **`pods "coveralls-support-bundle" already exists`** — a previous interrupted run (for example, Ctrl-C) left its pod behind. Remove it and retry: `kubectl delete pod coveralls-support-bundle --namespace coveralls`
- **`serviceaccounts "..." not found` or `configmaps "..." not found`** — the names in the command don't match your install. Use the command printed by `helm get notes`, which always matches.
- **Image pull errors on `replicated/troubleshoot:0.130.0`** — your cluster can't pull from Docker Hub. Mirror that public image into your own registry and set `supportBundle.image` to the mirror's address.
- **arm64-only cluster** — the official runner image is amd64-only. Run the [Troubleshoot.sh CLI](https://troubleshoot.sh/docs) from your own machine instead, pointing at the same in-cluster spec: `support-bundle configmap/<namespace>/<configmap-name>/support-bundle.yaml --namespace <namespace>`
- **Bundle completes but contains "not permitted" notes** — expected when `supportBundle.nodeInfo.enabled` is `false`: node stats are skipped, everything else still collects.

**Chart settings:**

| Setting | Default | Effect |
|---|---|---|
| `supportBundle.enabled` | `true` | `false` removes the collection spec and the runner's read-only identity from the cluster |
| `supportBundle.image` | `replicated/troubleshoot:0.130.0` | Collector image; set to your registry mirror if Docker Hub is unreachable |
| `supportBundle.nodeInfo.enabled` | `true` | `false` withholds the cluster-scope node-stats permission; bundles still complete, without node metrics |

---

## Sharing it

The bundle is a local file on your machine; nothing is uploaded automatically. Your Coveralls contact will arrange how to provide it for your support case.

---

## Related

- [Operations](Operations) — reading logs directly.
- [Troubleshooting / FAQ](Troubleshooting) — try these first; many issues are self-serve.
