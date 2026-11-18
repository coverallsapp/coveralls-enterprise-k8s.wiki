# Coveralls Enterprise on Kubernetes

Welcome to the documentation for running **Coveralls Enterprise** on a Kubernetes cluster you operate, installed with our Helm chart. Your coverage data is processed entirely within your own infrastructure.

These pages are the **full, browsable docs**. The Helm chart you receive also ships with a `README.md` and a few reference files inside the tarball — those are the quick, copy-paste reference. This Wiki is where each step is walked through, with the verification commands and the things worth knowing along the way.

---

## Start here

**New install?** → **[Getting Started](Getting-Started)** walks you from an empty namespace to a working sign-in.

Already running and looking for something specific? Use the map below.

---

## Documentation map

- **[Getting Started](Getting-Started)** — a complete first install, from prerequisites to your first sign-in.
- **[Configuration](Configuration)** — every value you can set, grouped and explained (database, ingress/TLS, OAuth, sizing, email).
- **[Database & PostgreSQL](Database-and-PostgreSQL)** — choosing external vs. in-cluster Postgres, the connection string, the database encryption key, and how the installer protects an existing database.
- **[Operations](Operations)** — day-to-day running: checking health, reading logs, scaling, read-only mode, and the `/health` endpoint.
- **[Upgrades](Upgrades)** — moving to a new chart or app version safely.
- **[Support bundles](Support-Bundles)** — collecting diagnostics with one command, and exactly what they do and don't contain.
- **[Troubleshooting / FAQ](Troubleshooting)** — fixes for the issues people hit most often.
- **[AI agents (MCP)](AI-Agents-MCP)** — connect an AI agent or gateway to Coveralls so it can answer coverage questions (app `v4.1.44`+).

---

## Versions these docs cover

| | |
|---|---|
| **Helm chart** | `v0.2.13` |
| **Coveralls Enterprise app** | `v4.1.32` |
| **Kubernetes** | `1.24+` |
| **Helm** | `3.10+` |
| **PostgreSQL** | `11.x`–`16.x` supported; `16.x` recommended (`17.x` not yet tested) |

These are living docs that track the latest release. Pages that depend on a specific version say so at the top. If you're pinned to an older chart, your account contact can point you at the matching reference.

---

## What you'll need

A short checklist before you begin — [Getting Started](Getting-Started) covers each in detail:

- A Kubernetes cluster (1.24+) with an Ingress Controller, plus `kubectl` and `helm`.
- A pull token for the private container image (issued by your Coveralls contact).
- A TLS certificate for your hostname (or cert-manager).
- A PostgreSQL database (a managed service is strongly recommended for production).
- A **database encryption key** — generated fresh for a new install, or carried over exactly from a prior install. See [Database & PostgreSQL](Database-and-PostgreSQL).
- An OAuth App for sign-in (GitHub, GitLab, or Bitbucket).

The chart itself is public — you install it by version straight from our registry, no download needed. A tarball is also available for air-gapped installs.

---

## The quick reference (in the tarball)

The chart tarball also contains:

- **`README.md`** — the condensed install guide and the full list of required values.
- **`USERS_GUIDE.md`** — the User's Guide: the most common operating tasks (install, upgrade, read-only mode, support bundles, the database encryption key) as step-by-step procedures.
- **`values.example.yaml`** — a template you copy and fill in.
- **`SUPPORT_BUNDLE.md`** — exactly what a support bundle collects and how to inspect it.

This Wiki complements those — when in doubt, the values listed in `README.md` and `values.example.yaml` are the authoritative reference for your chart version.

---

## Support

- **Email:** support@coveralls.io
- **Documentation:** https://docs.coveralls.io/enterprise
- When opening a support request, have a **[support bundle](Support-Bundles)** ready — it saves as a local file, and your Coveralls contact will arrange how to share it for your case.
