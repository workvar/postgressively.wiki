# Agent API

The agent is not a public API. Bind it to loopback. The backend is the only caller (`PG_AGENT_URL` + `PG_AGENT_TOKEN`).

Default: `http://127.0.0.1:8081`. Auth on every `/v1` route: `Authorization: Bearer <AGENT_TOKEN>`. Mismatch → **401** `{ "error": "invalid agent token" }`. Errors: `{ "error": "…" }`.

| Method | Path | Body / query | Success | Behaviour |
| --- | --- | --- | --- | --- |
| `GET` | `/healthz` | — | `{ status: "ok" }` | No auth |
| `GET` | `/v1/status` | — | service map | `service, manager, active, enabled, version, host, port, canControl, managerError?` |
| `GET` | `/v1/stats` | — | host snapshot | load, memory, disk, uptime |
| `GET` | `/v1/discover` | — | `{ instances: [...] }` | See [[Agent]] |
| `POST` | `/v1/service/{action}` | `start\|stop\|restart\|reload` | control result | 400 if unknown action or control disabled |
| `GET` | `/v1/backups` | — | `{ backups, dir }` | `*.dump`, newest first |
| `POST` | `/v1/backups` | `{ database }` | backup record | `pg_dump -Fc`; 30m timeout |
| `GET` | `/v1/logs` | `?lines=` default 200, max 2000 | `{ source, lines }` | file / journalctl / glob |
| `GET` | `/v1/update/capabilities` | — | `{ canAutoUpdate, kind, reason?, commands? }` | |
| `GET` | `/v1/update/status` | — | job snapshot | phases listed on [[Agent]] |
| `POST` | `/v1/update/apply` | `{ tag, kind }` | snapshot **202** | async; tag required (auto-prefix `v`) |

**Discover instance:** `{ engine, label, host, port, listening, process, version, binary, managed, source }` where `source` is `port` | `binary` | `both`.

The backend's `/api/agent/*` and `/api/updates/*` are the supported way to reach these. Do not expose `:8081` beyond the host.

Continue with [[External-Services]].
