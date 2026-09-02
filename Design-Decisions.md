# Design decisions

These are the choices that shape every later page. They are not incidental implementation details.

## 1. The agent is the only process that touches the OS

The agent holds no database password of its own beyond whatever the local socket user already has. It never accepts traffic from outside the host (`AGENT_ADDR` defaults to `127.0.0.1:8081`). Its token is a 32+ character shared secret compared in constant time.

The backend is the only component that speaks SQL and the only one the browser can reach. You can therefore:

- lock the agent to loopback
- put TLS and a reverse proxy in front of backend + web
- still start, stop, dump, and tail Postgres, because the backend proxies those calls over localhost

If the agent and backend were one process, a SQL injection or a leaked JWT would also be a `systemctl stop` primitive. They are not one process on purpose.

## 2. The console never writes into the operator's databases

Accounts, passkeys, saved connections, settings, and the audit log live in a **separate database**, `PG_META_DATABASE` (default `postggresively`), created at boot. See [[Console-Database]].

Older installs kept a `postggresively` schema inside whatever `PG_DATABASE_URL` pointed at. On the next start those users are copied into the new database; the old table is left in place so an operator can verify before dropping it.

## 3. Destructive work needs a second proof (step-up)

A 12-hour session JWT is enough to browse and query. It is **not** enough to drop a database, delete rows, kill a backend, remove a passkey, delete a saved connection, or apply an in-app update.

Those routes require `X-Elevated-Token`: a second JWT, 5-minute TTL, same subject as the session, minted after a fresh password or passkey check. The web client (`lib/api.ts` + `StepUpGate`) does this automatically when the backend returns `{ needsStepUp: true }`.

The session token alone must never be enough, including if it is stolen from `localStorage`.

## 4. Connection strings are encrypted, never hashed, never returned

A saved DSN has to be replayable, so it is stored as AES-256-GCM ciphertext under a key derived from `PG_SECRET_KEY` (falling back to `PG_JWT_SECRET`). The API returns only the redacted form. Rotating the key makes existing saved connections undecryptable; they have to be added again.

## 5. One JSON shape for every engine

`internal/model` is the value types every engine returns (`Database`, `Table`, `Column`, `QueryResult`, …). Postgres uses `internal/pg`. MySQL, SQLite, and SQL Server use `internal/engine` with a small `dialect_*.go` per engine. The UI does not special-case engines except where a capability flag says so (`editable`, `schemas`, `manageable`).

A **saved Postgres** connection still goes through `internal/pg`, not `internal/engine`, so the row editor keeps working on remote Postgres.

## 6. Privilege stays on the host that already had it

Creating a database, terminating a backend, and controlling the service always target the **local** Postgres the console was installed next to — not a remote saved connection. `?conn=` scopes browsing and SQL. It does not let you `DROP DATABASE` on someone else's cloud from this box.

## 7. Credentials for analytics and bug reports are baked, not configured

GA4 Measurement Protocol IDs and the GitHub Issues token are compiled into official release binaries (`-ldflags`). A binary you build yourself ships inert. There is no env var an operator can accidentally leak, and no way for a self-built binary to phone home unless you rebuild it with those values. Operators can still turn telemetry off from the Account page.

## 8. UI conventions that are treated as product rules

- No native `<select>`. Searchable `Combobox` only.
- Reuse `web/components/ui/` primitives; colors come from Tailwind tokens (`fg`, `surface`, `line`, `accent`, `ease-apple`), never hardcoded hex.
- Backend handlers stay thin. SQL lives in `internal/pg` or `internal/engine`.

Continue with [[Architecture]].
