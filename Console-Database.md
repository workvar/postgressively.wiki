# Console database

The console's own state lives in a Postgres database named by `PG_META_DATABASE` (default **`postggresively`**). It is created at boot by `pg.OpenMeta` if it does not exist. Schema DDL is `metaSchemaDDL` in `backend/internal/pg/metaschema.go` and is applied **idempotently** on every start.

Handlers reach it through `Server.meta`, never `Server.store`. Nothing the console needs for itself may be written into a database the operator uses.

You cannot `DROP` this database from the UI; `DELETE /api/databases/{name}` refuses the meta database name.

## Tables

### `users`

The console account(s). v1 is a single-account product: `POST /api/setup` creates the first row and then returns 409. The schema is already shaped for more than one user.

| Column | Type | Notes |
| --- | --- | --- |
| `id` | bigint identity PK | |
| `username` | text unique | 3–64 chars; letters, digits, `.`, `_`, `-` |
| `password_hash` | text | bcrypt |
| `display_name` | text | unused in v1 UI |
| `created_at` / `updated_at` / `last_login_at` | timestamptz | |

Locked out? Connect to this database and `DELETE FROM users;` — the next load of the UI redirects to `/setup`.

### `webauthn_credentials`

Passkeys for a user. Credential id is unique. `sign_count` is updated on assertion.

### `saved_queries`

Ready for named SQL snippets (`name`, `database`, `sql`, optional `user_id`). **No HTTP API and no UI in v1.** The SQL console's snippet rail is hardcoded in the frontend.

### `connections`

Saved outbound databases.

| Column | Notes |
| --- | --- |
| `name` | unique display name |
| `engine` | `postgres` \| `mysql` \| `sqlite` \| `sqlserver` |
| `dsn_encrypted` | AES-256-GCM blob from `internal/secrets` |
| `database` / `endpoint` / `redacted` | denormalised for list UI; `redacted` is what the browser sees |
| `created_by` | username |
| `last_used_at` | |

### `settings`

Key/value JSON. Used today for telemetry preferences (`enabled`, `productAnalytics`, `uiAnalytics`).

### `audit_log`

Append-only. Indexed on `created_at DESC`. `GET /api/audit?limit=` (default 100, clamp 1–500).

| Column | Notes |
| --- | --- |
| `actor` | username, or `anonymous` |
| `action` | dotted name, see below |
| `target` | e.g. database name, passkey id |
| `detail` | jsonb |

## Audit actions

| Action | When |
| --- | --- |
| `setup.complete` | First account created |
| `login` | Success (`detail.method` = `password` or `passkey`) |
| `login.failed` | Bad password |
| `account.password_changed` | Password rotate |
| `passkey.registered` / `passkey.deleted` | Passkey lifecycle |
| `stepup.confirmed` / `stepup.failed` | Elevation |
| `telemetry.updated` | Account analytics toggles |
| `bug.reported` | GitHub issue filed |
| `connection.created` / `.updated` / `.deleted` | Saved connections |
| `database.created` / `.dropped` | Local DB admin |
| `rows.changed` | Applied grid edits |
| `query.write` | SQL console ran a non-read-only statement |
| `backend.terminated` | `pg_terminate_backend` |
| `update.applied` | In-app update started |

## Secrets key

`internal/secrets` derives an AES-256-GCM key with HKDF from `PG_SECRET_KEY`, falling back to `PG_JWT_SECRET`, info string `postggresively/connections`. Without a usable key, `/api/connections` returns **503** and the rest of the console still runs.

## Files that are not in Postgres

`PG_DATA_DIR` (default `backend/data`) holds the telemetry queue SQLite file. Relative to the backend working directory on purpose — the deploy story avoids `/var/lib` and root.

Continue with [[Security]].
