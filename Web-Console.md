# Web console

Next.js 14 App Router app in `web/`. Production builds use `output: "standalone"` so systemd/PM2/Docker can run the UI without a full `node_modules` tree.

The browser talks to the backend at `NEXT_PUBLIC_API_URL` (default `http://localhost:8080`). That value is **inlined at build time**. Changing it means rebuilding `web`.

## Pages

| Route | File | What it is |
| --- | --- | --- |
| `/` | `app/page.tsx` | Overview: status cards, activity (10s poll), database list, connection panel, backup teaser |
| `/login` | `app/login/page.tsx` | Password + optional passkey. Redirects to `/setup` when `needsSetup` |
| `/setup` | `app/setup/page.tsx` | First-run account (username + password). Once only |
| `/connections` | `app/connections/page.tsx` | Local + saved connections; add, test, delete, switch |
| `/databases` | `app/databases/page.tsx` | Detailed database list + drawer |
| `/databases/new` | `app/databases/new/page.tsx` | 4-step create wizard |
| `/instances` | `app/instances/page.tsx` | Per-database connection cards + host discovery panel |
| `/tables` | `app/tables/page.tsx` | Database picker → table list → detail + data grid |
| `/query` | `app/query/page.tsx` | SQL editor, completions, snippet rail, results |
| `/server` | `app/server/page.tsx` | Service control, host stats, backups, last 100 log lines |
| `/updates` | `app/updates/page.tsx` | Current vs latest GitHub Release, apply / copy commands |
| `/bugs` | `app/bugs/page.tsx` | File a GitHub Issue (official builds) |
| `/account` | `app/account/page.tsx` | Passkeys, password, telemetry toggles |

Live `pg_stat_activity` is on **Overview**, not `/server`. `/server` is OS/service/backup/logs.

Sidebar groups come from `web/components/layout/nav.ts`: Overview; Connect (Connections, Databases, Instances, Tables, SQL console); Operate (Server); Help (Updates, Report a bug).

## Shell stack

Every authenticated page is wrapped as:

**AuthGate → Shell (Sidebar + UpdateBanner + Topbar) → page → StepUpGate**

- **AuthGate** — `GET /api/setup/status`. If `needsSetup`, go to `/setup`. Else require `pgsv_token` or go to `/login`.
- **ServerSwitcher** — local agent Postgres + saved connections. Writes `postggresively.connection` and **full-page reloads** so every in-flight request picks up `?conn=`.
- **StepUpGate** — modal for passkey or password when an API call returns `needsStepUp`.
- **ClarityScript** — in root layout. Loads Clarity only if `NEXT_PUBLIC_CLARITY_PROJECT_ID` is baked **and** `GET /api/telemetry` says `enabled && uiAnalytics`.
- **UpdateBanner** — shown when `latest > current` on official builds (`dev` does not claim an update). Dismissed in `sessionStorage` `pg:update-dismissed`.

## Client libraries (`web/lib`)

| Module | Role |
| --- | --- |
| `api.ts` | `fetch` wrapper: Bearer, elevated header, `?conn=` injection, 401 → `/login`, 403 `needsStepUp` → dialog + retry |
| `auth.ts` | `pgsv_token` get/set/clear |
| `elevate.ts` | in-memory elevated token |
| `activeConnection.ts` | `localStorage` `postggresively.connection`; scopes databases/tables/query/completions |
| `passkeys.ts` | WebAuthn create/get + register/login/step-up ceremonies |
| `sql/complete.ts` | Ranked autocomplete from `/api/completions` + static keywords |
| `grid/pending.ts` | Local dirty state for the row editor |
| `clarity.ts` | Project id helper |

## UI rules (enforced in this repo)

- Searchable `Combobox`, never a native `<select>`
- Primitives from `web/components/ui/` (`Button`, `Field`, `Panel`, `Tabs`, `Table`, `Badge`, `Modal`, `Stepper`, …)
- Tailwind tokens from `web/tailwind.config.ts` — no hardcoded hex
- Feature UI lives in `web/components/<feature>/`, data fetching in `web/lib/`
- Sensitive grids set `data-clarity-mask` so session replay does not capture row data

Continue with [[Features]] for how each screen actually works.
