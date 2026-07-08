# Upgrades

An upgrade is a single `helm upgrade` that rolls your pods to the new version **and** brings the database schema forward automatically — you don't run migrations by hand. This page is the step-by-step procedure. For what happens under the hood, see [How upgrades work](#reference--how-upgrades-work) at the bottom.

> **Applies to:** chart `v0.2.13` · app `v4.1.32`.

---

## 1. Pre-upgrade checklist

Before you run anything:

- [ ] **Know your current version** — `helm list --namespace coveralls` (shows the chart + app version you're on).
- [ ] **Get the target from your Coveralls contact** — the new chart version **and its release notes**. The notes call out anything that needs attention, including schema migrations. (The chart pins the matching app version; only override `image.tag` if Coveralls tells you to.)
- [ ] **Back up the database** — your managed provider's snapshot / point-in-time-restore, or `pg_dump` for the in-cluster evaluation database. **Essential** whenever the release includes migrations; it's also your rollback path.
- [ ] **Confirm cluster headroom** — a rolling update briefly runs old *and* new `web`/`worker` pods at the same time. Make sure there's CPU/memory for the overlap.
- [ ] **Pick a low-traffic window** — the rollout is near-zero-downtime, but the migration step touches the database. For extra safety you can freeze ingestion for the window with read-only mode — see [Operations](Operations).
- [ ] **Have your `my-values.yaml` current** and under version control, so it always reflects what's deployed.

---

## 2. Upgrade procedure

Three rules keep upgrades uneventful:

1. **Always pass your values file — never rely on `--reuse-values`.** `--reuse-values` replays only your *old* settings and skips the new chart version's defaults, so any upgrade that crosses a chart version which introduced a new settings block fails immediately with a confusing template error (e.g. `nil pointer evaluating interface {}.inCluster`). Passing `--values my-values.yaml` lets the new chart's defaults fill in everything you haven't customized. (Nothing is harmed when the shortcut fails — the upgrade just refuses to start — but don't use it.)
2. **Allow 10 minutes (`--timeout 10m`).** Each upgrade first runs the one-time database-setup Job, and the app it boots takes a few minutes. Helm's default 5-minute timeout can give up while that Job is still (successfully) working.
3. **If an upgrade is interrupted** (timeout, closed terminal, CI kill), the release can be left half-recorded and the next attempt fails with `another operation (install/upgrade/rollback) is in progress`. Your data and running pods are unaffected. Recovery is below.

**1. Run the upgrade** with the target chart version:

```bash
helm upgrade coveralls oci://ghcr.io/coverallsapp/charts/coveralls-enterprise \
  --version <NEW_CHART_VERSION> \
  --namespace coveralls \
  --values my-values.yaml \
  --timeout 10m
```

(Installing from a tarball instead? Use the new chart directory your contact shipped in place of the `oci://…` reference.)

**2. Watch it roll:**

```bash
kubectl get pods --namespace coveralls -w
kubectl rollout status deploy/coveralls-coveralls-enterprise-web --namespace coveralls
```

New pods replace the old ones as they become Ready, and the database migration runs automatically as a one-time Job. When `rollout status` reports the deployment is complete, move to verification.

### If the upgrade was interrupted

If Helm reports `another operation (install/upgrade/rollback) is in progress`, re-record the current revision, then re-run the upgrade:

```bash
helm history coveralls --namespace coveralls        # note the latest REVISION number
helm rollback coveralls <LATEST_REVISION> --namespace coveralls
helm upgrade ...                                    # re-run as above
```

This "rollback" targets the revision you're already on — it just cleans up Helm's half-recorded state; nothing is deployed or reverted.

### If the database-preparation Job itself fails

Helm marks the whole upgrade `failed` even though the app pods may have rolled out fine. The failed Job stays behind so you can read its logs:

```bash
kubectl logs job/<RELEASE>-coveralls-enterprise-db-load --namespace <NAMESPACE>
```

On chart `v0.2.13`+ the next upgrade replaces the failed Job automatically. On older charts it did not — the leftover Job makes every later upgrade fail with `already exists` until you delete it by hand:

```bash
kubectl delete job <RELEASE>-coveralls-enterprise-db-load --namespace <NAMESPACE>
```

Chart `v0.2.13` also right-sizes this Job's memory (previously it could be killed for exceeding its memory allowance on larger databases mid-upgrade — the Job's pod shows exit code 137). If it still hits the limit on a very large database, raise `dbLoad.memoryMax` and `dbLoad.resources` in your values file.

---

## 3. Post-upgrade verification

Confirm the upgrade actually succeeded — don't assume:

1. **Versions are what you expect:**

   ```bash
   helm list --namespace coveralls          # chart + app version
   ```

2. **All pods Ready, none crash-looping:**

   ```bash
   kubectl get pods --namespace coveralls
   ```

3. **Health endpoint returns `200`.** Through your real hostname the ingress handles this; checking locally via port-forward, send the header yourself:

   ```bash
   kubectl port-forward --namespace coveralls svc/coveralls-coveralls-enterprise-web 8080:80 &
   curl -i -H "X-Forwarded-Proto: https" http://localhost:8080/health   # expect 200
   ```

4. **Sign in** through your hostname, confirm the dashboard loads, spot-check that your existing data is present, and run one real CI coverage upload end-to-end.

(These are the same checks as the end of [Getting Started](Getting-Started).) If anything looks wrong, see [Troubleshooting](Troubleshooting) or jump to rollback below.

---

## 4. Rolling back

Helm can roll back the Kubernetes resources:

```bash
helm history coveralls --namespace coveralls
helm rollback coveralls <REVISION> --namespace coveralls
```

> **Important:** `helm rollback` reverts the *deployment* (images, config, replicas) — it does **not** un-apply database migrations. If an upgrade ran a schema migration, rolling the app back to an older version may leave it pointed at a newer schema. For anything beyond a trivial config change, the reliable recovery path is **restore the database from your pre-upgrade backup**, then roll the app back. This is why the backup in step 1 matters.

If you're unsure whether a given upgrade included migrations, ask your Coveralls contact before rolling back.

---

## Reference — how upgrades work

Two things happen during one `helm upgrade`:

1. **A rolling update** of the `web` and `worker` Deployments. Kubernetes starts new-version pods and retires the old ones as the new ones become Ready. With more than one replica, the web tier stays available throughout.
2. **An automatic database step.** The chart runs a one-time Kubernetes Job (a Helm `post-upgrade` hook) that executes the app's `bootstrap_db` task. It **inspects the database first**:
   - **Database already has data** → applies only **new migrations** (`db:migrate`). It never drops or recreates tables that hold data.
   - **Empty database** → creates the schema. (Rare on an upgrade, but handled.)

   The Job is **not** blindly retried if it fails — a failed migration surfaces for you to inspect rather than re-running and risking a partial state. On success, Helm cleans the Job up automatically.

```mermaid
flowchart TD
    A([You run helm upgrade]) --> B[Helm re-renders the chart<br/>with your values]
    B --> C[Rolling update:<br/>new web &amp; worker pods start,<br/>old pods retire as new ones go Ready]
    B --> D[post-upgrade Job runs<br/>bootstrap_db]
    D --> E{Database<br/>already has data?}
    E -->|Yes| F[db:migrate<br/>apply only new migrations<br/>never destructive]
    E -->|No| G[db:schema:load<br/>create schema]
    F --> H[Job succeeds →<br/>Helm deletes the Job]
    G --> H
    C --> I([New version live])
    H --> I
```

> **One nuance worth knowing:** the migration Job runs *alongside* the rolling update, not strictly before it — so briefly a new pod may start before `db:migrate` finishes. For the additive migrations Coveralls ships, that's harmless, and backing up first (step 1) covers you regardless. A planned chart improvement will hold each pod until the migration completes, making the ordering strict.

### Is this like the Replicated installer?

Partly. The **database step is identical** — it's the same `bootstrap_db` task the Replicated installer runs, with the same safety guarantees. What differs is the **orchestration**:

- **Replicated:** you pick a new release in the Admin Console, and its scheduler recreates the containers.
- **Helm/Kubernetes:** you run `helm upgrade`, and Kubernetes performs a rolling update while the migration runs as a Job.

So your data is migrated the same way you're used to; the new version is rolled out the Kubernetes-native way — a rolling update from the CLI rather than a console deploy.

---

## Related

- [Database & PostgreSQL](Database-and-PostgreSQL) — how migrations run and how your data is protected.
- [Operations](Operations) — watching rollouts, reading logs, read-only mode.
- [Troubleshooting / FAQ](Troubleshooting).
