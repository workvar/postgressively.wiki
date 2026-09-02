# Authentication and security

## Session JWT

- Header: `Authorization: Bearer <token>`
- Algorithm: HS256, secret `PG_JWT_SECRET`
- Claims: `sub` (username), `iat`, `exp`, optional `scope`
- TTL: **12 hours** (`TokenTTL`)
- Issued by login, setup, and password change
- Stored in the browser as `localStorage` key `pgsv_token`
- `Parse` **rejects** tokens that have `scope=elevated`, so a step-up token cannot be used as a session

JWTs are not revocable. Changing the password issues a new session token to that browser but does not invalidate other copies that still have up to 12 hours left. See [[Limitations]].

## Step-up (elevation)

Destructive routes wrap `Server.requireElevated`. The handler still requires a valid session. In addition it requires:

```
X-Elevated-Token: <elevated JWT>
```

The elevated JWT:

- TTL **5 minutes**
- `scope` must be `"elevated"`
- `sub` must match the session `sub` (one account cannot confirm for another)

Minted by:

- `POST /api/stepup/password` with `{ "password" }`
- `POST /api/stepup/passkey/begin` then `.../finish` with the WebAuthn assertion

On missing/invalid elevation the backend returns **403**:

```json
{ "error": "this action needs confirmation", "needsStepUp": true, "passkeysReady": true }
```

`web/lib/api.ts` sees `needsStepUp`, opens `StepUpGate`, retries the original request once. The elevated token lives **in memory only**, not `localStorage`.

### Actions that require step-up

| Action | Route |
| --- | --- |
| Drop a database | `DELETE /api/databases/{name}` |
| Delete a passkey | `DELETE /api/passkeys/{id}` |
| Delete a saved connection | `DELETE /api/connections/{id}` |
| Terminate a backend | `POST /api/activity/{pid}/terminate` |
| Apply an in-app update | `POST /api/updates/apply` |
| Delete rows in the grid | `POST /api/tables/.../rows` with `kind: delete` (handler-level, not the whole route) |

Inserts and updates in the grid do **not** require step-up. Dry-run deletes do not either.

## Passkeys (WebAuthn)

- `PG_WEBAUTHN_RPID` — registrable domain, no scheme or port (`localhost` in dev)
- `PG_WEBAUTHN_ORIGINS` — exact origins the browser will send (defaults to `PG_CORS_ORIGIN`)
- Needs a secure context: HTTPS or localhost
- Ceremony sessions are **in memory, 5 minutes, single-use**. Multi-process backends need sticky routing for the two-call ceremony
- A bad RP config disables passkeys and the server still boots (`503` on passkey routes: `"passkeys are not configured on this server"`)
- Login is discoverable (no username). Register is authenticated. Step-up assertion must belong to the same username as the session

## Password policy

- Username: 3–64 characters; letters, digits, `.`, `_`, `-`
- Password: ≥ 10 runes and must mix letters with a digit or symbol
- Stored as bcrypt

## Agent token

`AGENT_TOKEN` / `PG_AGENT_TOKEN` must match, ≥ 32 characters. Compared with `crypto/subtle.ConstantTimeCompare`. Wrong token → agent **401**. Backend surfaces agent failures as **502**.

## Safety rails

| Rail | Behaviour |
| --- | --- |
| `PG_READ_ONLY=true` | Exposed on `GET /api/me`. Forces read-only on every query. Blocks row writes, `pg_terminate_backend`, agent service control, update apply. Detection is a **leading-verb regex** (`sqlguard.IsReadOnly`), not `default_transaction_read_only`. Use a read-only DB role for a hard guarantee. |
| `PG_QUERY_TIMEOUT_SECONDS` | Default 30. Context deadline + Postgres `statement_timeout`. |
| `PG_MAX_ROWS` | Default 500. Previews and results set `truncated: true` when capped. |
| Identifier quoting | Postgres `"…"`, MySQL `` `…` ``, SQL Server `[…]`, SQLite `"…"`. URL `{schema}`/`{table}` is quoted, never concatenated raw. `ValidIdent`: 1–63 bytes, no NUL. |
| Row editor | Needs a primary key; otherwise **409**. Postgres only (**501** else). Dry-run wraps in a transaction and rolls back. |
| Meta DB | Cannot be dropped from the API. |
| Create-database allowlists | Encoding `UTF8` / `LATIN1` / `SQL_ASCII`. Locale `en_US.UTF-8` / `C` / `POSIX`. Extensions: `uuid-ossp`, `pgcrypto`, `pg_stat_statements`, `postgis`, `vector`, `hstore`, `citext`, `tablefunc`. |
| Agent dump names | `^[A-Za-z0-9_-]{1,63}$` before `pg_dump`. |
| Agent service actions | Only `start`, `stop`, `restart`, `reload`. |
| CORS | `Access-Control-Allow-Origin` is a **single** origin (`PG_CORS_ORIGIN`), not `*`. Allowed headers include `X-Elevated-Token`. |
| Bug reports | Title ≤ 120 runes, description ≤ 8000, **5 per actor per hour**. |
| Updates | Downloads only from `https://github.com/workvar/postgressively/releases/...`. Writes confined under install root. One apply at a time. |

## What the browser is allowed to see

Returned: redacted DSN, usernames, table/row data the operator asked for, audit entries, engine descriptors.

Never returned: raw DSN, `PG_JWT_SECRET`, agent token, password hashes, WebAuthn private material, GA4 API secret, GitHub bug token.

Continue with [[Agent]].
