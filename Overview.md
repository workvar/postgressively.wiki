# What Postggresively is

Postggresively is a **self-hosted web console** that sits next to a Postgres instance and lets an operator browse schemas, run SQL, edit rows, create and drop databases, watch activity, take dumps, and control the Postgres service — from a browser, without giving that browser a database password.

It is not a hosted DBaaS and not a cloud proxy. You install it on a machine that can already reach Postgres. The console then becomes the operator UI for that instance, and optionally for other relational databases you paste a connection string for.

## Who it is for

Someone who already runs Postgres (or MySQL, SQLite, SQL Server) on a server they control and wants a tighter, safer UI than `psql` plus `systemctl` in two terminals. Typical install: a Linux box, a Mac with Homebrew Postgres, a Raspberry Pi, or a Docker Compose stack.

## The three runtime pieces

| Component | Directory | Stack | Binds | Role |
| --- | --- | --- | --- | --- |
| **Agent** | `agent/` | Go, stdlib only | `127.0.0.1:8081` by default | Owns the operating system: systemd / Homebrew / `pg_ctl`, host stats, log tails, `pg_dump`, in-app updates |
| **Backend** | `backend/` | Go, pgx, JWT | `:8080` by default | Public API. Auth, introspection, queries, row edits, proxies privileged calls to the agent |
| **Web** | `web/` | Next.js 14 App Router + Tailwind | `:3000` | The console UI |

There is a fourth tree, `marketing/`, which is the public landing and download site. It is **not** part of the product you run. See [[Marketing]].

## What an operator can do

Once the first account is created at `/setup`:

- Sign in with password or a passkey
- Switch among the local Postgres and any saved connections
- List databases, inspect tables/columns/indexes, preview rows
- Edit rows in a grid (Postgres with a primary key)
- Run multi-statement SQL with autocomplete
- Create a database through a wizard (encoding, locale, extensions)
- Drop a database (step-up confirmation)
- Watch `pg_stat_activity` and terminate a backend (step-up)
- Start / stop / restart / reload the Postgres service
- Take a custom-format `pg_dump` and list existing dumps
- Read recent Postgres logs
- Discover other database processes listening on the host
- Check GitHub Releases and, on PM2/Docker installs, apply an update
- Report a bug (official builds open a GitHub Issue)
- Opt in or out of anonymous product analytics and UI session replay

## What it deliberately does not do

It does not put credentials in the browser. The browser talks only to the backend. The backend talks SQL. The agent talks to the OS. That split is the whole product; the next page explains why.

Continue with [[Design-Decisions]].
