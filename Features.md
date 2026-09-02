# Features

Every operator-facing feature, what it does, and the path through the stack. Auth is a session JWT unless noted.

## First-run setup

**UI:** `/setup`  
**API:** `GET /api/setup/status` (public), `POST /api/setup` (public, once)

If `meta.CountUsers == 0`, AuthGate sends the browser here. The operator picks a username and password. Backend validates policy, creates the first `users` row, audits `setup.complete`, returns a session JWT. A second call is **409**.

## Password login

**UI:** `/login`  
**API:** `POST /api/login`

Body `{ username, password }`. 409 if there are no users (go set up). 401 on mismatch (`login.failed`). Success updates `last_login_at`, audits `login` with `method=password`, returns `{ token, expiresAt, username }`.

## Passkey login

**UI:** `/login` (button, if the browser supports WebAuthn)  
**API:** `POST /api/login/passkey/begin` then `/finish` (public)

Discoverable assertion. No username. Finish returns a session JWT (`method=passkey`). Needs HTTPS or localhost and a matching `PG_WEBAUTHN_RPID`.

## Passkey register / rename / delete

**UI:** `/account`  
**API:** `GET /api/passkeys`, `POST .../register/{begin,finish}`, `PATCH /api/passkeys/{id}`, `DELETE` (elevated)

Register is an authenticated ceremony with an optional `label`. Delete requires step-up. List returns id, label, transports, backup flags, timestamps — never the public key.

## Password change

**UI:** `/account`  
**API:** `POST /api/account/password`

Requires `currentPassword` + `newPassword`. Issues a **new** session token so the current tab stays signed in. Other tabs keep the old JWT until it expires.

## Step-up confirmation

**UI:** `StepUpGate` modal (automatic)  
**API:** `POST /api/stepup/password` or passkey begin/finish

The operator never has to think about this on a happy path: a destructive click, a 403 with `needsStepUp`, a modal, a retry with `X-Elevated-Token`.

## Overview dashboard

**UI:** `/`  
**API:** `GET /api/agent/status`, `GET /api/agent/stats`, `GET /api/activity`, `GET /api/databases`

Status cards merge agent service state with Postgres server info (`version`, `dataDir`, `uptimeSeconds`, …). Activity table polls every 10s. Terminate is elevated and calls `pg_terminate_backend`. Backup teaser links to `/server`.

## Saved connections

**UI:** `/connections` + sidebar switcher  
**API:** `GET /api/engines`, `GET/POST /api/connections`, `POST /api/connections/test`, `PATCH`, `DELETE` (elevated)

Flow: pick an engine → paste DSN → **test** (dial without saving, always HTTP 200 with `ok`/`error`) → save (encrypt) → list shows redacted DSN. Switching writes `postggresively.connection` and reloads. Full engine matrix: [[Connections]].

## Database list and drawer

**UI:** `/databases`  
**API:** `GET /api/databases` (any engine), `GET /api/databases/details` (Postgres), `GET /api/databases/{name}/extensions` (Postgres), `DELETE` (elevated, local only)

Details include encoding, collate, connection limit, active connections. Dropping the meta database is refused.

## Create database wizard

**UI:** `/databases/new`  
**API:** `POST /api/databases` (local Postgres only)

Four steps: Basics → Configuration → Access → Review.

- Name: `^[a-z_][a-z0-9_-]{0,62}$`
- Templates: general (`uuid-ossp`, `pgcrypto`), analytics, vector (`vector`), empty
- Optional `createOwner` — backend can create a role and return `generatedPassword` once
- Encoding / locale / extensions are allowlisted (see [[Security]])
- Success screen (`CreatedPanel`) shows connection details to copy

## Instances and discovery

**UI:** `/instances`  
**API:** agent status + `/api/databases` + `GET /api/agent/discover`

Connection cards for each database on the local instance. `DiscoveredPanel` lists what the agent found on loopback (Postgres, MySQL, Redis, MongoDB, SQL Server). Discovery does not auto-add connections.

## Schema browser and row editor

**UI:** `/tables`  
**API:** `GET /api/tables`, `GET /api/tables/{schema}/{table}`, `GET .../rows`, `POST .../rows`

Picker is a Combobox of databases. Table list shows kind, estimated rows, size. Detail shows columns and indexes.

The grid (`DataGrid`):

- Loads a preview (`?limit=` capped by `PG_MAX_ROWS`)
- Edits stay local until Review / Apply
- Review is a **dry-run** (`dryRun: true`) that returns the SQL script without committing
- Apply sends the same `ChangeSet`; deletes trigger step-up
- Tables without a primary key, and all non-Postgres engines, stay read-only
- Clipboard copy is TSV; cells are Clarity-masked

`ChangeSet.changes[].kind` is `insert` | `update` | `delete`. Response includes `script`, `applied`, `rowsAffected`, and per-kind counts.

## SQL console

**UI:** `/query`  
**API:** `GET /api/completions?db=`, `POST /api/query` `{ sql, db }`

- Multi-statement. Prior statements' results are returned even if a later one fails (`400` with `results` + `statement`)
- Completions cached per database; invalidated after DDL-ish keywords
- Ranking: prefix then contains, limit 12; `schema.` and `table.` qualify the next token
- Keys: type-ahead, Ctrl+Space, Tab/Enter accept, Esc dismiss, ⌘/Ctrl+Enter run
- Snippet rail is **hardcoded** (version, DB sizes, biggest tables, long-running queries, unused indexes) — not `saved_queries`
- Write SQL is audited as `query.write` and counted as telemetry `feature_used` / `query_console`

## Server operations

**UI:** `/server`  
**API:** `GET /api/agent/status|stats|logs`, `POST /api/agent/service/{action}`, `GET/POST /api/agent/backups`

- Buttons: start, stop, restart, reload — blocked when `PG_READ_ONLY` or `AGENT_ALLOW_SERVICE_CONTROL=false`
- Host stats (load, memory, disk, uptime)
- Backup list + “dump this database”
- Log tail (`?lines=`, UI uses 100)

## In-app updates

**UI:** `/updates` + banner  
**API:** `GET /api/updates`, `POST /api/updates/apply` (elevated), `GET /api/updates/status`

Backend checks `https://api.github.com/repos/workvar/postgressively/releases/latest` (1 hour cache). Compare against `internal/version.Version` (ldflags). `dev` never claims an update.

`canAutoUpdate` is true only for official PM2/Docker packaging with a usable apply path. Otherwise the page shows copy-paste commands. Apply proxies to the agent; a brief disconnect during restart is expected. Audited as `update.applied`.

## Bug reports

**UI:** `/bugs`  
**API:** `GET /api/bugs` `{ configured }`, `POST /api/bugs` `{ title, description, path, userAgent }`

Official release binaries have a baked GitHub token with `issues: write` on `workvar/postgressively`. Self-built binaries return **503**. Rate limit 5/actor/hour → **429**. Success returns `{ url, number, title }` and audits `bug.reported`. The form attaches `sessionStorage` `pg:last-path` and the user agent.

## Telemetry and Clarity

**UI:** `/account`  
**API:** `GET /api/telemetry` (public), `POST /api/telemetry` (auth)

Settings: `enabled`, `productAnalytics`, `uiAnalytics`. Product events go to GA4 Measurement Protocol from the backend (queued under `PG_DATA_DIR`) and are inert unless IDs were baked at build. UI analytics loads Clarity in the browser.

Events the backend emits when product analytics is on:

| Event | Where |
| --- | --- |
| `installation` | once per install |
| `service_started` | boot |
| `connection_success` / `connection_failed` | DSN test |
| `connection_created` | save |
| `feature_used` | `query_console`, `row_editor`, `service_control` |
| `backup_created` | dump |
| `error` | agent failures |

## Audit log

**API:** `GET /api/audit?limit=`  
No dedicated page in v1; the table is the source of truth. Action names are listed on [[Console-Database]].

## Theme

Light/dark toggle in the top bar (`ThemeToggle`). Marketing uses a separate `localStorage` key `pg-theme`.

Continue with [[Connections]].
