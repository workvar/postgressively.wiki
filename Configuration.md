# Configuration

All runtime settings are environment variables. Dev copies live as `agent/.env`, `backend/.env`, `web/.env.local`. Production systemd uses those same files. The PM2 bundle maps `config.json` onto the same names via `ecosystem.config.js`.

## Agent (`agent/.env.example`)

| Variable | Default | Meaning |
| --- | --- | --- |
| `AGENT_ADDR` | `127.0.0.1:8081` | Bind address. Keep loopback in production unless you know better |
| `AGENT_TOKEN` | *(required, ≥32 chars)* | Shared secret with the backend |
| `AGENT_PG_SERVICE` | `postgresql` | systemd unit or brew formula name |
| `AGENT_SERVICE_MANAGER` | `auto` | `auto` \| `systemd` \| `brew` \| `pgctl` |
| `AGENT_BACKUP_DIR` | `/var/backups/postggresively` | `pg_dump` output |
| `AGENT_PG_BIN_DIR` | empty | Prefix for `pg_dump` / `pg_ctl` / `postgres`; empty = `$PATH` |
| `AGENT_PG_DATA_DIR` | empty | Required for `pgctl`; also used to find logs |
| `AGENT_PG_HOST` | `127.0.0.1` | Host passed to `pg_dump` |
| `AGENT_PG_PORT` | `5432` | Port; also marks that instance `managed` in discovery |
| `AGENT_PG_USER` | `postgres` | User passed to `pg_dump` |
| `AGENT_PG_LOG_FILE` | empty | Explicit log path; else journalctl / globs |
| `AGENT_ALLOW_SERVICE_CONTROL` | `true` | `false` in Docker Compose |
| `AGENT_INSTALL_KIND` | empty | `pm2` \| `docker` \| empty (source) |
| `AGENT_INSTALL_ROOT` | empty | Bundle dir or compose project dir |

`AGENT_TOKEN` and `PG_AGENT_TOKEN` must be the same string.

## Backend (`backend/.env.example`)

| Variable | Default | Meaning |
| --- | --- | --- |
| `PG_ADDR` | `:8080` | Bind |
| `PG_DATABASE_URL` | *(required)* | Local Postgres DSN |
| `PG_META_DATABASE` | `postggresively` | Console database name |
| `PG_JWT_SECRET` | *(required)* | HS256 secret for session + elevated JWTs |
| `PG_SECRET_KEY` | falls back to JWT secret | Encrypts saved DSNs |
| `PG_AGENT_URL` | `http://127.0.0.1:8081` | Agent base |
| `PG_AGENT_TOKEN` | — | Must match `AGENT_TOKEN` |
| `PG_CORS_ORIGIN` | `http://localhost:3000` | Single origin |
| `PG_READ_ONLY` | `false` | Safety rail |
| `PG_MAX_ROWS` | `500` | Result / preview cap |
| `PG_QUERY_TIMEOUT_SECONDS` | `30` | Statement timeout |
| `PG_WEBAUTHN_RPID` | `localhost` | Domain, no scheme/port |
| `PG_WEBAUTHN_NAME` | `Postggresively` | Authenticator display name |
| `PG_WEBAUTHN_ORIGINS` | CORS origin | Comma-separated exact origins |
| `PG_DATA_DIR` | `./data` | Telemetry queue |
| `PG_INSTALL_KIND` | empty | `pm2` \| `docker` |
| `PG_INSTALL_ROOT` | empty | See agent |

There are **no** env vars for GA4 or the bug token.

## Web (`web/.env.local.example`)

| Variable | Default | Meaning |
| --- | --- | --- |
| `NEXT_PUBLIC_API_URL` | `http://localhost:8080` | Browser → backend. Inlined at **build** time |
| `NEXT_PUBLIC_CLARITY_PROJECT_ID` | empty | If empty, Clarity is not in the bundle at all |

## Docker Compose (`docker/.env.example`)

Maps onto the above plus `POSTGRES_*`, `PUBLIC_URL`, `BACKEND_PUBLIC_URL`, `WEBAUTHN_RPID`, published ports. See `docker/README.md`.

## PM2 bundle (`config.json`)

Human-facing names (`jwtSecret`, `agentToken`, `backendUrl`, `publicUrl`, `clarityProjectId`, …) translated by `release/ecosystem.config.js` into the env vars in this page. `backendUrl` is what the **browser** must reach, not merely what the server binds.

## Production TLS

Put a reverse proxy in front of backend and web on the **same origin**, or set `PG_CORS_ORIGIN`, `PG_WEBAUTHN_ORIGINS`, and `NEXT_PUBLIC_API_URL` / `backendUrl` to each other's exact origins if they are split. Passkeys will not work across a mismatched RP ID.

Continue with [[Deployment]].
