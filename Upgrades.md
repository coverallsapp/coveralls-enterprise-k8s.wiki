# Upgrades

An upgrade is a single `helm upgrade` that rolls your pods to the new version **and** brings the database schema forward automatically — you don't run migrations by hand. This page is the step-by-step procedure. For what happens under the hood, see [How upgrades work](#reference--how-upgrades-work) at the bottom.

> **Applies to:** Helm chart `v0.2.1`, app `v4.1.30`.

---

## 1. Pre-upgrade checklist

Before you run anything:

- [ ] **Know your current version** — `helm list --namespace coveralls` (shows the chart + app version you're on).
- [ ] **Get the target from your Coveralls contact** — the new chart (or image tag) **and its release notes**. The notes call out anything that needs attention, including schema migrations.
- [ ] **Back up the database** — your managed provider's snapshot / point-in-time-restore, or `pg_dump` for the in-cluster evaluation database. **Essential** whenever the release includes migrations; it's also your rollback path.
- [ ] **Confirm cluster headroom** — a rolling update briefly runs old *and* new `web`/`worker` pods at the same time. Make sure there's CPU/memory for the overlap.
- [ ] **Pick a low-traffic window** — the rollout is near-zero-downtime, but the migration step touches the database.
- [ ] **Have your `my-values.yaml` current** and under version control, so it always reflects what's deployed.

---

## 2. Upgrade procedure

**1. Set the target version** (when moving app versions). Either use the new chart your contact shipped, or bump the tag in your values file:

```yaml
image:
  tag: "4.1.31"   # the version you're moving to
```

> Prefer upgrading with the chart your contact ships for that version — a new chart may change defaults/templates, not just the image tag.

**2. Run the upgrade:**

```bash
helm upgrade coveralls ./coveralls-enterprise \
  --namespace coveralls \
  --values my-values.yaml \
  --timeout 15m
```

**3. Watch it roll:**

```bash
kubectl get pods --namespace coveralls -w
kubectl rollout status deploy/coveralls-coveralls-enterprise-web --namespace coveralls
```

New pods replace the old ones as they become Ready, and the database migration runs automatically as a one-time Job. When `rollout status` reports the deployment is complete, move to verification.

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

4. **Sign in** through your hostname, confirm the dashboard loads, and spot-check that your existing data is present.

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

> **One nuance worth knowing:** the migration Job runs *alongside* the rolling update, not strictly before it — so briefly a new pod may start before `db:migrate` finishes. For the additive migrations Coveralls ships, that's harmless, and backing up first (step 1) covers you regardless. **Planned for chart v0.3.0:** an init container that holds each pod until the migration completes, making the ordering strict.

### Is this like the Replicated installer?

Partly. The **database step is identical** — it's the same `bootstrap_db` task the Replicated installer runs, with the same safety guarantees. What differs is the **orchestration**:

- **Replicated:** you pick a new release in the Admin Console, and its scheduler recreates the containers.
- **Helm/Kubernetes:** you run `helm upgrade`, and Kubernetes performs a rolling update while the migration runs as a Job.

So your data is migrated the same way you're used to; the new version is rolled out the Kubernetes-native way — a rolling update from the CLI rather than a console deploy.

---

## Related

- [Database & PostgreSQL](Database-and-PostgreSQL) — how migrations run and how your data is protected.
- [Operations](Operations) — watching rollouts, reading logs.
- [Troubleshooting / FAQ](Troubleshooting).
