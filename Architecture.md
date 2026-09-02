# Architecture

A signed-in click in the browser never talks to Postgres and never talks to the agent. It always goes: **browser → web (or straight to backend) → backend → (Postgres | agent | GitHub | GA4)**.

```
                    ┌─────────────────────────────────────────┐
                    │  Browser                                │
                    │  Next.js pages on :3000                 │
                    │  Authorization: Bearer <session JWT>    │
                    │  X-Elevated-Token: <5 min JWT>          │
                    └────────────────┬────────────────────────┘
                                     │  HTTP JSON
                                     │  NEXT_PUBLIC_API_URL (:8080)
                    ┌────────────────▼────────────────────────┐
                    │  Backend  (backend/internal/api)        │
                    │  CORS + logging                         │
                    │  requireAuth / requireElevated          │
                    │                                         │
                    │  sourceFor(?conn, ?db) ──┬── pg.Manager │
                    │                          └── conns.Reg. │
                    └─┬─────────────┬─────────────┬───────────┘
          SQL         │             │ localhost   │ HTTPS
                      │             │ Bearer      │
         ┌────────────▼──┐   ┌──────▼────────┐   │
         │ Local Postgres│   │ Agent :8081   │   │
         │ + meta DB     │   │ systemd/brew  │   │
         │ saved DSNs    │   │ pg_dump/logs  │   │
         │ (encrypted)   │   │ updates       │   │
         └───────────────┘   └───────────────┘   │
                                                 │
                    ┌────────────────────────────▼────────────┐
                    │  GitHub Releases API, GitHub Issues,    │
                    │  GA4 Measurement Protocol               │
                    └─────────────────────────────────────────┘
```

Clarity, when enabled, is loaded **in the browser** from `https://www.clarity.ms/tag/{id}`. The backend never calls Clarity.

## Request scoping

Data routes honour two query parameters, resolved by `Server.sourceFor`:

| Param | Meaning |
| --- | --- |
| `?conn=` | Saved connection id, or omitted / `local` for the installed Postgres |
| `?db=` | Database name on that connection. Empty → the DSN's default database |

`Server.storeFor` is the same lookup, then a type assert to `*pg.Store`. Anything else is **501** `"this feature is only available on PostgreSQL connections"`.

The web client adds `?conn=` automatically for `/api/databases`, `/api/tables`, `/api/query`, and `/api/completions` from `localStorage` key `postggresively.connection`. Account, agent, and connection-list routes are left unscoped.

**Exceptions that ignore `?conn=`** (always the local install):

- `POST /api/databases` and `DELETE /api/databases/{name}`
- `GET /api/activity` and `POST /api/activity/{pid}/terminate`

## Package map (backend)

| Package | Responsibility |
| --- | --- |
| `internal/api` | HTTP handlers. Thin. |
| `internal/pg` | Postgres: pools, introspection, query, row editor, meta schema, audit |
| `internal/engine` | MySQL / SQLite / SQL Server via `database/sql` + per-engine dialect |
| `internal/model` | Shared JSON value types |
| `internal/conns` | CRUD of saved connections + in-memory pool registry |
| `internal/secrets` | AES-256-GCM box for DSNs |
| `internal/auth` | JWT issue/parse, password policy, bcrypt |
| `internal/passkey` | WebAuthn ceremonies (in-memory, 5 minutes) |
| `internal/agentclient` | HTTP client to the agent (`/v1/...`) |
| `internal/sqlguard` | Leading-verb read-only detector |
| `internal/updates` | GitHub Releases check (1h cache) |
| `internal/bugs` | GitHub Issues client + per-actor rate limit |
| `internal/telemetry` | Local queue + GA4 Measurement Protocol |
| `internal/config` | Env |

## Package map (agent)

| Package | Responsibility |
| --- | --- |
| `internal/httpapi` | Routes + bearer token |
| `internal/pgctl` | systemd / brew / pg_ctl, backups, logs |
| `internal/sysstat` | Host CPU/mem/disk/uptime (Linux + Darwin) |
| `internal/discover` | Scan loopback ports + binaries |
| `internal/update` | Download GitHub release, swap files, restart PM2/Docker |
| `internal/config` | Env |

## Boot sequence (backend)

From `backend/cmd/server/main.go`:

1. `config.Load()` — fails without `PG_DATABASE_URL` and `PG_JWT_SECRET`.
2. `pg.NewManager` opens the operator DB and creates/opens the meta DB.
3. `MigrateLegacyUsers` copies old in-schema accounts if present.
4. If a secret key can be derived, open `conns.Store` + `Registry`; otherwise saved connections report unavailable (503).
5. WebAuthn service — on config error, passkeys are disabled and the server still boots.
6. Telemetry client (inert unless baked IDs exist) + `TrackInstallation`.
7. Bugs client (inert unless baked token) + updates checker.
8. Listen. On SIGINT/SIGTERM, 10s graceful shutdown.

## Boot sequence (agent)

1. `config.Load()` — fails if `AGENT_TOKEN` is missing or shorter than 32 characters.
2. Wire service manager, backups, update manager.
3. Listen on `AGENT_ADDR`. Same 10s shutdown.

## Trust boundaries

| Boundary | What crosses it | What must not |
| --- | --- | --- |
| Browser ↔ backend | JSON, JWTs | DSNs, agent token, bcrypt hashes, private keys |
| Backend ↔ Postgres | SQL over pgx / database/sql | Browser origin, JWT secret |
| Backend ↔ agent | JSON + `PG_AGENT_TOKEN` on loopback | Operator passwords, session JWTs |
| Backend ↔ GitHub | Release JSON, issue create | Operator DSNs |
| Agent ↔ OS | `systemctl` / `brew` / `pg_ctl` / `pg_dump` | Anything from the public internet |

Continue with [[Console-Database]].
