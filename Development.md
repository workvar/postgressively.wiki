# Development

## Layout

```
agent/          Go, stdlib-only host agent
backend/        Go public API
web/            Next.js operator console
marketing/      Public site (not in product bundles)
docker/         Compose stack + Dockerfiles
deploy/         user-systemd unit templates
release/        PM2 bundle files that ship inside GitHub Release archives
scripts/        dev.sh, deploy.sh, build-web.mjs
docs/           design notes (e.g. in-app updates)
```

Keep files small. Page logic → `web/components/<feature>/`. Fetching → `web/lib/`. Handlers thin; SQL in `backend/internal/pg` or `internal/engine`.

## Running locally

See [[Deployment]] (Local development). Open http://localhost:3000. Empty `users` table → `/setup`.

## Adding an engine

1. Descriptor in `backend/internal/engine/kind.go` (`Kind`, `Label`, `Example`, `Remote`, `Editable`, `Schemas`, `Manageable`)
2. `dialect_<name>.go` — quoting + introspection SQL
3. Driver import in `engine/conn.go`
4. Return the same `internal/model` types. Do not invent a parallel JSON shape
5. If it should have a row editor, it almost certainly belongs in `internal/pg` instead (that is why saved Postgres stays on pgx)

## Adding a meta table

Edit `metaSchemaDDL` in `backend/internal/pg/metaschema.go`. It runs idempotently (`CREATE TABLE IF NOT EXISTS`, `CREATE INDEX IF NOT EXISTS`) on every boot. Reach it through `Server.meta` only.

## Adding an HTTP route

Register in `backend/internal/api/router.go` in the right group. Use `requireAuth` or `requireElevated`. Data routes should go through `sourceFor` so saved connections work; Postgres-only features use `storeFor`. Audit after success. Never log a DSN; never return anything but `engine.Redact`.

## UI additions

- `Combobox` for any single-choice picker
- Tokens from `web/tailwind.config.ts`
- Destructive actions: just call the API. `lib/api.ts` + `StepUpGate` handle confirmation
- Sidebar entries go in `web/components/layout/nav.ts` plus `crumbMap`

## Tests

Go tests sit next to the code (`identifier_test.go`, `dsn_test.go`, engine sqlite tests, update/semver, bugs client, …). There is no single `make test` target in the root Makefile; run `go test ./...` in `backend/` and `agent/`.

## Design notes in-repo

`docs/superpowers/specs/2026-08-24-in-app-updates-design.md` is the approved spec for Help → Updates (PM2 + Docker). Status: approved. Out of scope for that v1: git/`deploy.sh` installs, rollback UI, beta channel, Windows beyond the existing PM2 zip.

Continue with [[Limitations]].
