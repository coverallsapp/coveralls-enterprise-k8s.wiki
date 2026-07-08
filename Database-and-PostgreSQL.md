# Database & PostgreSQL

Coveralls Enterprise stores everything — coverage results, builds, users, settings — in PostgreSQL. This page covers choosing a database, connecting to it, the database encryption key, and how the installer protects data that's already there.

> **Applies to:** chart `v0.2.13` · app `v4.1.32`.

---

## Supported versions

- **PostgreSQL (11.x–16.x supported; 16.x recommended, 17.x not yet tested)** — the version Coveralls Enterprise is validated against, and what we recommend.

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

The same approach works for every other credential the chart accepts — see Configuration → Bring your own Secrets.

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
      size: 50Gi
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

## The database encryption key (`dbEncKey`)

Coveralls encrypts sensitive database columns — stored OAuth tokens and similar — with a key you supply as `dbEncKey` in your values file. The chart renders it into the app as the `DB_ENC_KEY` environment variable, and it is **required**: the chart refuses to install without it. Two rules govern it:

1. **It must match the key your existing data was encrypted with.** A mismatched key doesn't corrupt anything, but the app can no longer read the encrypted values — coverage uploads start failing with a cipher error (see [Troubleshooting](Troubleshooting) for the exact symptom and the fixes).
2. **It is write-once.** Everything the install encrypts is bound to it. Changing or losing it makes previously-encrypted data unrecoverable.

### Choosing the value

- **New install:** generate one — `openssl rand -hex 32` (produces 64 characters; the minimum is 32 — a shorter key crash-loops the app at startup with an unrelated-looking error, `ArgumentError: too few arguments`).
- **Migrating from a Coveralls Enterprise VM (Replicated) install:** use that install's **Secret Token**, exactly as-is.
- **Install that previously ran an early chart version without a key** (before the key became required): the data was written under the app's built-in default key — contact Coveralls to receive it via a secure channel, then set it as your `dbEncKey`.

### Protecting it

Save the key in your secrets manager as a permanent secret, and supply the exact same string on every future deploy. To keep it out of your values file entirely, reference it from a Kubernetes Secret instead — see Configuration → Bring your own Secrets.

---

## Backups

Use your managed provider's backup tooling (automated snapshots, point-in-time restore) — it's the simplest and most reliable path. For the in-cluster evaluation database, snapshot the PersistentVolume with your cluster's volume-snapshot mechanism, or `pg_dump` from the Postgres pod before any upgrade or uninstall.

One thing backups alone don't cover: a restored database is only fully readable with the matching `dbEncKey`. **Store the key with the same care as the backups themselves** — a backup without its key has unrecoverable encrypted columns.

---

## Related

- [Getting Started](Getting-Started) — where the database is configured during a first install.
- [Configuration](Configuration) — the full `postgresql` value block.
- [Upgrades](Upgrades) — how migrations run on `helm upgrade`.
- [Troubleshooting](Troubleshooting) — connection-failure checklist, and the cipher error a wrong encryption key causes.
