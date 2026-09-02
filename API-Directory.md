# API directory (backend)

Base URL: `PG_ADDR` (default `http://127.0.0.1:8080`). JSON in and out. Error envelope: `{ "error": "<msg>" }`.

**Global middleware:** CORS (`PG_CORS_ORIGIN`; headers `Authorization, Content-Type, X-Elevated-Token`; methods `GET, POST, PATCH, DELETE, OPTIONS`) and request logging. `OPTIONS` → **204**.

**Auth:** `Authorization: Bearer <session JWT>` unless marked *public*.  
**Step-up:** also `X-Elevated-Token: <elevated JWT>` where marked *elevated*. Missing elevation → **403** `{ error, needsStepUp, passkeysReady }`.

**Scoping:** `?conn=` and `?db=` apply to data routes as noted. See [[Architecture]].

---

## Public

| Method | Path | Body / query | Success | Notes |
| --- | --- | --- | --- | --- |
| `GET` | `/healthz` | — | `{ "status": "ok" }` | Liveness |
| `GET` | `/api/setup/status` | — | `{ "needsSetup": bool }` | 500 if meta is down |
| `POST` | `/api/setup` | `{ username, password }` | session **201** | First user only; 409 after |
| `POST` | `/api/login` | `{ username, password }` | session **200** | 409 if no users; 401 bad password |
| `POST` | `/api/login/passkey/begin` | — | `{ sessionId, options }` | 503 if passkeys off |
| `POST` | `/api/login/passkey/finish` | `{ sessionId, credential }` | session **200** | |
| `GET` | `/api/telemetry` | — | telemetry settings | Public so Clarity can load on `/login` |

**Session shape:** `{ "token", "expiresAt", "username" }`  
**Telemetry shape:** `{ "enabled", "productAnalytics", "uiAnalytics", "configured" }`

---

## Account and identity

| Method | Path | Auth | Body / query | Success | Notes |
| --- | --- | --- | --- | --- | --- |
| `GET` | `/api/me` | auth | — | `{ username, readOnly, maxRows, metaDatabase, passkeys }` | |
| `POST` | `/api/account/password` | auth | `{ currentPassword, newPassword }` | new session | 401 if current is wrong |
| `GET` | `/api/passkeys` | auth | — | `Credential[]` | |
| `POST` | `/api/passkeys/register/begin` | auth | — | `{ sessionId, options }` | |
| `POST` | `/api/passkeys/register/finish` | auth | `{ sessionId, label, credential }` | `Credential` **201** | |
| `PATCH` | `/api/passkeys/{id}` | auth | `{ label }` | `{ id, label }` | |
| `DELETE` | `/api/passkeys/{id}` | **elevated** | — | `{ deleted: id }` | |
| `POST` | `/api/stepup/password` | auth | `{ password }` | `{ elevatedToken, expiresAt, method }` | `method=password` |
| `POST` | `/api/stepup/passkey/begin` | auth | — | `{ sessionId, options }` | |
| `POST` | `/api/stepup/passkey/finish` | auth | `{ sessionId, credential }` | elevated token | subject must match session |
| `GET` | `/api/audit` | auth | `?limit=` default 100, clamp 1–500 | `AuditEntry[]` | |
| `POST` | `/api/telemetry` | auth | `{ enabled, productAnalytics, uiAnalytics }` | telemetry settings | |
| `GET` | `/api/bugs` | auth | — | `{ configured }` | |
| `POST` | `/api/bugs` | auth | `{ title, description, path, userAgent }` | `{ url, number, title }` **201** | 429 rate limit; 503 if no token |
| `GET` | `/api/updates` | auth | — | update status | GitHub + agent caps |
| `POST` | `/api/updates/apply` | **elevated** | `{ tag? }` | agent job **202** | default tag = latest |
| `GET` | `/api/updates/status` | auth | — | agent job snapshot | |

**Credential (API-visible):** `id, label, transports, backupEligible, backedUp, createdAt, lastUsedAt`  
**AuditEntry:** `id, actor, action, target, detail, createdAt`  
**Update status:** `current, latest?, available, kind, canAutoUpdate, reason?, notes?, htmlUrl?, commands?, checkError?`

---

## Connections

| Method | Path | Auth | Body | Success | Notes |
| --- | --- | --- | --- | --- | --- |
| `GET` | `/api/engines` | auth | — | `Descriptor[]` | |
| `GET` | `/api/connections` | auth | — | `Connection[]` | **503** if encryption unavailable |
| `POST` | `/api/connections/test` | auth | `Spec` | `TestResult` **200** | 200 even when `ok: false` |
| `POST` | `/api/connections` | auth | `Spec` | `Connection` **201** | tests, then encrypts |
| `PATCH` | `/api/connections/{id}` | auth | `Spec` | `Connection` | empty `dsn` = rename |
| `DELETE` | `/api/connections/{id}` | **elevated** | — | `{ deleted: name }` | |

**Spec:** `{ name, engine, dsn }`  
**Descriptor:** `{ kind, label, example, remote, editable, schemas, manageable }`  
**Connection:** `{ id, name, engine, database, endpoint, redacted, createdBy, createdAt, updatedAt, lastUsedAt, editable, schemas }`  
**TestResult:** `{ ok, engine, version, database, endpoint, tables, databases, elapsedMs, error? }`

---

## Data, schema, query

Honour `?conn=` and `?db=` unless noted. Postgres-only → **501**.

| Method | Path | Auth | Query / body | Success | Notes |
| --- | --- | --- | --- | --- | --- |
| `GET` | `/api/databases` | auth | `?conn=&db=` | `Database[]` | |
| `GET` | `/api/databases/details` | auth | `?conn=&db=` | `DatabaseDetail[]` | Postgres |
| `POST` | `/api/databases` | auth | `CreateDatabaseSpec` | `CreateDatabaseResult` | **Local `store` only** |
| `DELETE` | `/api/databases/{name}` | **elevated** | — | `{ dropped: name }` | Local; refuses meta DB |
| `GET` | `/api/databases/{name}/extensions` | auth | — | `Extension[]` | Postgres; `{name}` is the DB |
| `GET` | `/api/tables` | auth | `?conn=&db=` | `Table[]` | |
| `GET` | `/api/tables/{schema}/{table}` | auth | `?conn=&db=` | `{ schema, table, columns, indexes, engine, editable }` | |
| `GET` | `/api/tables/{schema}/{table}/rows` | auth | `?conn=&db=&limit=` | `QueryResult` | Always read-only options |
| `POST` | `/api/tables/{schema}/{table}/rows` | auth; deletes **elevated** | `ChangeSet` + `?conn=&db=` | `ChangeResult` | Postgres; blocked if read-only |
| `GET` | `/api/completions` | auth | `?conn=&db=` | `CompletionSource` | |
| `POST` | `/api/query` | auth | `{ sql, db? }` + `?conn=&db=` | `{ results, database, engine }` | Multi-statement |
| `GET` | `/api/activity` | auth | — | `Activity[]` | **Local store only** |
| `POST` | `/api/activity/{pid}/terminate` | **elevated** | — | `{ terminated: pid }` | Local; blocked if read-only |

**CreateDatabaseSpec:** `{ name, owner, createOwner, encoding, locale, connectionLimit, extensions }`  
**CreateDatabaseResult:** `{ name, owner, ownerCreated, generatedPassword?, extensions }`  
**ChangeSet:** `{ schema, table, changes: [{ kind, values?, key? }], dryRun }` — `kind` is `insert` \| `update` \| `delete`. Path overwrites schema/table.  
**ChangeResult:** `{ script, applied, rowsAffected, inserts, updates, deletes }`  
**Activity:** `{ pid, user, database, state, query, secondsActive }`  
**QueryResult:** `{ columns, rows, rowCount, truncated, command, durationMs }`

Partial query failure: **400** `{ error, statement, results, database }`. Grid without PK: **409**.

---

## Agent proxy

Agent down or non-2xx → **502**. Service control blocked when `PG_READ_ONLY`.

| Method | Path | Auth | Body / query | Agent |
| --- | --- | --- | --- | --- |
| `GET` | `/api/agent/status` | auth | — | `GET /v1/status` + Postgres server info |
| `GET` | `/api/agent/stats` | auth | — | `GET /v1/stats` |
| `GET` | `/api/agent/discover` | auth | — | `GET /v1/discover` |
| `POST` | `/api/agent/service/{action}` | auth | `action` ∈ `start\|stop\|restart\|reload` | `POST /v1/service/{action}` |
| `GET` | `/api/agent/backups` | auth | — | `GET /v1/backups` |
| `POST` | `/api/agent/backups` | auth | `{ database }` | `POST /v1/backups` |
| `GET` | `/api/agent/logs` | auth | `?lines=` 1–2000, default 200 | `GET /v1/logs?lines=` |

Status merge fields include `version, host, port, active, service, versionNum, startedAt, uptimeSeconds, dataDir, agentError?`.

---

## Status code cheat sheet

| Code | Meaning |
| --- | --- |
| 200 / 201 / 202 | OK / created / update accepted |
| 204 | CORS preflight |
| 400 | Bad body, invalid ident, failed statement |
| 401 | Missing/invalid session or agent token (on the agent) |
| 403 | Needs step-up, or read-only blocked |
| 404 | Unknown passkey / connection |
| 409 | Setup already done, or grid has no PK |
| 429 | Bug-report rate limit |
| 500 | Unexpected / meta failure |
| 501 | Feature is Postgres-only |
| 502 | Agent or GitHub call failed |
| 503 | Connections encryption off, passkeys off, or bugs not configured |

Continue with [[Agent-API]].
