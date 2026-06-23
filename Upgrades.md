# Upgrades

How to move a running install to a new chart or app version safely.

> **Applies to:** Helm chart `v0.2.1`, app `v4.1.30`.

---

## Yes — the chart handles upgrades

Upgrades are a first-class path. A single `helm upgrade` rolls your pods to the new version **and** brings the database schema forward automatically — you don't run migrations by hand.

```bash
helm upgrade coveralls ./coveralls-enterprise \
  --namespace coveralls \
  --values my-values.yaml \
  --timeout 15m
```

---

## How upgrades work

Two things happen during one `helm upgrade`:

1. **A rolling update** of the `web` and `worker` Deployments. Kubernetes starts new-version pods and retires the old ones as the new ones become Ready. With more than one replica, the web tier stays available throughout.
2. **An automatic database step.** The chart runs a one-time Kubernetes Job (a Helm `post-upgrade` hook) that executes the app's `bootstrap_db` task. It **inspects the database first** and does the right thing:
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

> **One nuance worth knowing:** the migration Job runs *alongside* the rolling update, not strictly before it — so briefly a new pod may start before `db:migrate` finishes. For the additive migrations Coveralls ships, that's harmless. Backing up first (below) covers you regardless.

---

## Is this like the Replicated installer?

Yes — the database step is the **same task the Replicated installer runs** (`bootstrap_db`), so the migration behavior is identical to the Replicated path you may already know. The difference is only in how it's triggered:

- **Replicated:** you deploy a new version through the Admin Console, which runs the migration.
- **Helm/Kubernetes:** you run `helm upgrade`, which runs the same migration as a Job.

Same migration logic, same safety guarantees — different front door.

---

## Before you upgrade

1. **Back up the database.** Use your managed provider's snapshot / point-in-time-restore, or `pg_dump` for the in-cluster evaluation database. This is the single most important step, especially for a version jump that includes schema migrations.
2. **Read the release notes** for the version you're moving to — your Coveralls contact provides them with the new chart/tag. They call out anything that needs attention.
3. **Keep your values file under version control.** Upgrades reuse the same `my-values.yaml`, so it should always reflect what's deployed.

---

## Moving to a new app version

The app version is pinned by `image.tag`. To move versions, get the new chart (or the new tag) from your contact, set it, and upgrade:

```yaml
image:
  tag: "4.1.31"   # the version you're moving to
```

```bash
helm upgrade coveralls ./coveralls-enterprise \
  --namespace coveralls --values my-values.yaml --timeout 15m
```

A new chart version may also change defaults or templates, so prefer upgrading with the chart your contact ships for that version rather than only bumping the tag on an older chart.

**Watch it go:**

```bash
kubectl get pods --namespace coveralls -w
kubectl rollout status deploy/coveralls-coveralls-enterprise-web --namespace coveralls
```

---

## Rolling back

Helm can roll back the Kubernetes resources:

```bash
helm history coveralls --namespace coveralls
helm rollback coveralls <REVISION> --namespace coveralls
```

> **Important:** `helm rollback` reverts the *deployment* (images, config, replicas) — it does **not** un-apply database migrations. If an upgrade ran a schema migration, rolling the app back to an older version may leave it pointed at a newer schema. For anything beyond a trivial config change, the reliable recovery path is **restore the database from your pre-upgrade backup**, then roll the app back. This is why the backup above matters.

If you're unsure whether a given upgrade included migrations, ask your Coveralls contact before rolling back.

---

## Related

- [Database & PostgreSQL](Database-and-PostgreSQL) — how migrations run and how your data is protected.
- [Operations](Operations) — watching rollouts, reading logs.
- [Troubleshooting / FAQ](Troubleshooting).
