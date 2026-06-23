# Database & PostgreSQL

Coveralls Enterprise stores everything — coverage results, builds, users, settings — in PostgreSQL. This page covers choosing a database, connecting to it, and how the installer protects data that's already there.

> **Applies to:** Helm chart `v0.2.1`, app `v4.1.30`.

---

## Supported versions

- **PostgreSQL 16.x is recommended.** 15.x and 16.x are validated.

---

## External vs. in-cluster

**External (managed) Postgres is strongly recommended for production.** A managed service — Azure Database for PostgreSQL, AWS RDS, GCP Cloud SQL — gives you backups, failover, patching, and monitoring that the chart's in-cluster database deliberately does not try to provide.

The **in-cluster** Postgres the chart can deploy is intended for **evaluation only**: quick trials, demos, kicking the tires. Don't run production data on it.

---

## Connecting to an external database

You provide a standard PostgreSQL connection string:

```
postgres://USER:PASSWORD@HOST:5432/DBNAME
```

There are two ways to give it to the chart.

### Option A — reference a Secret (recommended)

Create a Kubernetes Secret holding the connection string, then point the chart at it. The credentials stay out of your values file:

```bash
kubectl create secret generic coveralls-postgres-creds \
  --namespace coveralls \
  --from-literal=url='postgres://coveralls:PASSWORD@your-db.postgres.database.azure.com:5432/coveralls'
```

```yaml
postgresql:
  external:
    enabled: true
    existingSecret: coveralls-postgres-creds
    existingSecretKey: url
```

### Option B — inline (less safe)

Putting the URL directly in your values file works, but the credentials are then visible wherever that file lives:

```yaml
postgresql:
  external:
    enabled: true
    url: "postgres://coveralls:PASSWORD@your-db.postgres.database.azure.com:5432/coveralls"
```

> **Managed-database notes:** make sure the database user has permission to create tables and run migrations, the cluster's egress can reach the database host and port, and TLS/`sslmode` is set the way your provider expects. Connection failures almost always trace back to one of these three — see [Troubleshooting](Troubleshooting).

---

## Using the in-cluster database (evaluation)

```yaml
postgresql:
  external:
    enabled: false
  inCluster:
    enabled: true
    password: "<choose-a-password>"
    persistence:
      enabled: true
      storageClass: ""   # empty = cluster default
      size: 20Gi
```

The data lives on a PersistentVolume. If you later uninstall, **back up the volume first** — see [Upgrades](Upgrades) and the uninstall note in the chart `README.md`.

---

## How your data is protected on install

The most common worry when pointing a new install at an **existing** database is whether install will wipe it. It won't. Here's exactly what happens.

On both `helm install` and `helm upgrade`, the chart runs a one-time database-setup step that **inspects the database first** and then does the right thing:

- **Empty / brand-new database** → it creates the schema (the tables).
- **Database that already has Coveralls data** → it applies only **new migrations**. It never drops or recreates tables that hold data.

In other words, you can safely point a fresh install at a database that already holds all of your coverage history — for example, when moving an existing install onto Kubernetes. The setup step detects the populated database and migrates it forward rather than rebuilding it.

**Still worth doing, every time:**

1. **Confirm which database the install targets** — a new, empty instance, or your existing populated one. Both are safe, but you should know which it is before you run `helm install`.
2. **Take a backup first** if the database holds data you care about. This is ordinary database hygiene, not a chart-specific requirement.
3. **Don't point two app deployments at the same database at once.** If you're migrating from another deployment that's still running and writing to this database, plan the cutover so only one writes at a time. That's an operational concern on your side, not something the chart arbitrates.

---

## Backups

Use your managed provider's backup tooling (automated snapshots, point-in-time restore) — it's the simplest and most reliable path. For the in-cluster evaluation database, snapshot the PersistentVolume with your cluster's volume-snapshot mechanism, or `pg_dump` from the Postgres pod before any upgrade or uninstall.

---

## Related

- [Getting Started](Getting-Started) — where the database is configured during a first install.
- [Configuration](Configuration) — the full `postgresql` value block.
- [Upgrades](Upgrades) — how migrations run on `helm upgrade`.
- [Troubleshooting](Troubleshooting) — connection-failure checklist.
