# Connections and engines

The console always has one built-in target: the Postgres instance in `PG_DATABASE_URL`. Everything else is a **saved connection** the operator pastes from **Connections**.

## How a connection is stored

1. UI posts `{ name, engine, dsn }` to `POST /api/connections/test`
2. Backend dials immediately (`conns.Test`) and returns `{ ok, engine, version, database, endpoint, tables, databases, elapsedMs, error? }` — HTTP 200 even on failure, so the form can show the error
3. On save, the same test runs again; then the DSN is encrypted (`internal/secrets`) and inserted into `connections`
4. List/get return `Connection` **without** the DSN: `id, name, engine, database, endpoint, redacted, createdBy, timestamps, editable, schemas`

`PATCH` with an empty `dsn` is rename-only. Changing the DSN re-tests and `registry.Forget`s the old pool. Delete is elevated.

## How a request picks a connection

The sidebar switcher stores the id in `localStorage` (`postggresively.connection`). `web/lib/api.ts` appends `?conn=<id>` to browsing paths. `"local"` (or omitted) is the built-in instance.

`Server.sourceFor`:

- empty / `local` → `pg.Manager.Store(ctx, db)` (one pool per database name, cached)
- integer id → `conns.Registry.Source(ctx, id, database)` (cache key `"{id}|{database}"`)

A **saved Postgres** connection is still a `*pg.Store`, so the row editor works. Other engines are `*engine.Conn`.

## Engine capability matrix

From `backend/internal/engine/kind.go`:

| Kind | Label | Example DSN | Remote | Row editor | Schemas | Agent-manageable |
| --- | --- | --- | --- | --- | --- | --- |
| `postgres` | PostgreSQL | `postgres://user:password@host:5432/dbname?sslmode=require` | yes | yes | yes | yes (local install only) |
| `mysql` | MySQL / MariaDB | `mysql://user:password@host:3306/dbname?tls=true` | yes | no | yes | no |
| `sqlite` | SQLite | `/var/lib/app/data.db` | no (local file) | no | no | no |
| `sqlserver` | SQL Server | `sqlserver://user:password@host:1433?database=dbname&encrypt=true` | yes | no | yes | no |

**Manageable** means service control, backups, activity, and database creation — those always hit the **local** agent/Postgres, not a remote saved Postgres.

Non-Postgres browsing: databases, tables, columns, indexes, row previews, autocomplete, SQL console. Postgres-only endpoints answer **501**.

## Shared model

Every engine returns the same JSON types (`internal/model`):

- `Database` — `name, owner, sizeBytes, isDefault`
- `Table` — `schema, name, kind, estimatedRows, sizeBytes`
- `Column` — `name, type, nullable, default, isPrimaryKey`
- `Index` — `name, definition`
- `QueryResult` — `columns, rows, rowCount, truncated, command, durationMs`
- `CompletionSource` — `database, schemas, relations, functions, columns`

Dialect files supply quoting and the SQL text for introspection. Scan/run is shared.

## Encryption

HKDF + AES-256-GCM. Key material: `PG_SECRET_KEY` or, if empty, `PG_JWT_SECRET`. Info: `postggresively/connections`.

Rotating the key does not migrate ciphertext. Saved connections must be added again.

Without a derivable key (should not happen if `PG_JWT_SECRET` is set), `/api/connections` is **503** and the rest of the console still works.

## Permissions (v1)

Saved connections are **shared by every account**. There is no per-connection ACL. There is also only one account.

Continue with [[API-Directory]].
