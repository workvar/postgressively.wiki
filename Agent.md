# Agent

The agent is a small Go process that runs **on the database host**. Stdlib only — no module dependencies. It is the only Postggresively process allowed to talk to the operating system.

Default bind: `127.0.0.1:8081`. The backend calls it with `PG_AGENT_URL` + `PG_AGENT_TOKEN`. Nothing in the browser calls it.

## What it owns

- Postgres service status and control (systemd, Homebrew services, or `pg_ctl`)
- Host load / memory / disk / uptime
- Discovery of other database processes on loopback
- Custom-format `pg_dump` into `AGENT_BACKUP_DIR`
- Postgres log tail
- In-app updates for PM2 and Docker installs

## Service managers

`AGENT_SERVICE_MANAGER` is `auto` (default), `systemd`, `brew`, or `pgctl`.

**auto** probes, in order: `systemctl` on PATH → `brew` on PATH → `pg_ctl` resolvable → error asking you to set the manager and `AGENT_PG_BIN_DIR`.

| Manager | How control works | Notes |
| --- | --- | --- |
| systemd | `systemctl <action> <AGENT_PG_SERVICE>` (60s) | Default service name `postgresql` |
| brew | `brew services <action> <formula>` (90s) | Matches `AGENT_PG_SERVICE` or `postgresql@N`. Reload prefers `pg_ctl reload` when bin + data dir are set |
| pg_ctl | `pg_ctl -D AGENT_PG_DATA_DIR …` | Data dir is required. Start uses `-w -t 60` |

`AGENT_ALLOW_SERVICE_CONTROL=false` reports status but refuses start/stop/restart/reload. Docker Compose sets this to false: a container cannot drive the host's init system.

Allowed actions are exactly `start`, `stop`, `restart`, `reload`. Anything else is 400.

## Discovery

`GET /v1/discover` scans the host for database-ish things:

1. TCP probe of well-known loopback ports (Postgres 5432–5435, MySQL 3306–3307, MongoDB 27017–19, Redis 6379–80, SQL Server 1433) with a 300ms timeout
2. Process map via `lsof`, then `ss`
3. Process name beats port for engine id
4. Installed-but-not-listening binaries from PATH and well-known prefixes (Homebrew, Postgres.app, `/usr/lib/postgresql/*/bin`, …)
5. Sort: listening first, then engine, then port
6. `managed: true` when the port equals `AGENT_PG_PORT`

This is **informational**. It does not create saved connections.

## Backups

`POST /v1/backups` with `{ "database": "…" }`:

- Name must match `^[A-Za-z0-9_-]{1,63}$`
- Directory `AGENT_BACKUP_DIR` (created `0750` if needed)
- Filename `{database}-{UTC 20060102T150405Z}.dump`
- `pg_dump -h -p -U -Fc -f path database` (30 minute timeout)
- Partial files are deleted on failure

List returns `*.dump` only, newest first. There is **no restore, no retention, no schedule** in v1.

## Logs

`GET /v1/logs?lines=N` (default 200, clamp 1–2000). Search order:

1. `AGENT_PG_LOG_FILE` if set
2. `journalctl -u AGENT_PG_SERVICE -n N`
3. Newest glob among `{PGDATA}/log/*.log`, `{PGDATA}/pg_log/*.log`, `/var/log/postgresql/*.log`, `/var/lib/pgsql/data/log/*.log`, Homebrew `postgres*.log` paths

Response: `{ source, lines[] }`.

## Host stats

`sysstat.Snapshot` reads `/proc` on Linux and `sysctl` / `vm_stat` on Darwin. Disk is `Statfs` on the backup dir, else `/`.

## In-app updates (agent half)

Only when `AGENT_INSTALL_KIND` is `pm2` or `docker` and `AGENT_INSTALL_ROOT` is set (packaging sets these; source installs leave them empty).

- **PM2:** download the platform archive from GitHub Releases, extract to a staging dir under install root, replace `bin/` and `web/` (preserve `config.json`, `data/`, `backups/`), `npm run setup`, `pm2 restart`.
- **Docker:** if Docker CLI + socket work, `POSTGGRESSIVELY_VERSION={tag}` then `docker compose pull && up -d`. Otherwise return copy-paste commands.

Security constraints: hardcoded owner/repo, path jail (`safeJoin`), one job at a time, 15m download / 30m command timeouts. Phases: `idle` → `starting` → `downloading` / `applying` / `restarting` → `done` | `error`.

Git/`scripts/deploy.sh` installs are **out of scope** for auto-update; they get notify + notes only.

The full `/v1` request directory is [[Agent-API]]. Continue with [[Backend]].
