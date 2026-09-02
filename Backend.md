# Backend

The backend is the public JSON API. It is the only process the browser is allowed to call. Code lives under `backend/`. Entry point: `cmd/server/main.go`. HTTP wiring: `internal/api/router.go`.

## Server struct

```
cfg, store, meta, dbs, conns, registry, agent, passkeys, telemetry, bugs, updates
```

- `store` — operator's default Postgres (`PG_DATABASE_URL`)
- `meta` — console database
- `dbs` — `pg.Manager`, one pool per database name on the local server
- `conns` / `registry` — saved connections (nil if no encryption key)
- `agent` — HTTP client to the host agent
- `passkeys` — nil if WebAuthn config failed

## Routing groups

`Handler()` registers four groups, then wraps the mux with CORS + request logging.

| Group | Function | Contents |
| --- | --- | --- |
| Public | `routePublic` | health, setup, login, passkey login, telemetry **GET** |
| Account | `routeAccount` | me, password, passkeys, step-up, audit, telemetry POST, bugs, updates |
| Connections | `routeConnections` | engines + saved DSN CRUD |
| Data | `routeData` | databases, tables, rows, completions, query, activity |
| Agent | `routeAgent` | status, stats, discover, service, backups, logs |

Telemetry **GET** is public on purpose: Microsoft Clarity on `/login` and `/setup` needs `uiAnalytics` before a session exists.

## How a data request is resolved

1. CORS / OPTIONS 204
2. `requireAuth` parses the session JWT, optionally marks the request elevated if `X-Elevated-Token` is valid for the same subject
3. Handler calls `sourceFor(r)` or `storeFor(r)`
4. Work runs in `internal/pg` or `internal/engine` with `statement_timeout` and `PG_MAX_ROWS`
5. Writes that succeed call `Server.audit`
6. JSON out. Failures are `{ "error": "…" }`. Agent transport errors are **502**.

## Postgres vs other engines

| Concern | Local / saved Postgres | MySQL, SQLite, SQL Server |
| --- | --- | --- |
| Implementation | `internal/pg` (pgx) | `internal/engine` (`database/sql` + dialect) |
| Row editor | yes | **501** |
| Database create/drop, activity, extensions, details | local Postgres only | 501 or unused |
| SQL console, tables, preview, completions | yes | yes |

Adding an engine: descriptor in `engine/kind.go`, `dialect_*.go`, driver import in `engine/conn.go`. Shared scan/run lives in `query.go` / `introspect.go` / `rows.go`.

## Agent client

`internal/agentclient` prefixes `PG_AGENT_URL` (default `http://127.0.0.1:8081`), sends `Authorization: Bearer PG_AGENT_TOKEN`, 60s timeout. Maps:

| Backend | Agent |
| --- | --- |
| `GET /api/agent/status` | `GET /v1/status` merged with `pg_settings` / server info |
| `GET /api/agent/stats` | `GET /v1/stats` |
| `GET /api/agent/discover` | `GET /v1/discover` |
| `POST /api/agent/service/{action}` | `POST /v1/service/{action}` |
| `GET/POST /api/agent/backups` | `GET/POST /v1/backups` |
| `GET /api/agent/logs` | `GET /v1/logs` |
| updates apply/status/caps | `/v1/update/*` |

## CLI helper

`backend` binary also accepts `hashpw <password>` and prints a bcrypt hash, used by `make hashpw`.

The complete HTTP catalog is [[API-Directory]]. Continue with [[Web-Console]].
