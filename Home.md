# Postggresively wiki

This wiki is the end-to-end knowledge base for **Postggresively**: a self-hosted web console for the Postgres instance on your server, plus saved connections to other relational databases.

Read the pages **in the numbered order** in the sidebar (or the list below). Each page assumes you have read the ones before it. By the last page you should know what the product is, why it is split the way it is, how every component talks to every other, how each feature works, which HTTP endpoints exist, and which external services are called.

## Reading path

| # | Page | What you will know after it |
| --- | --- | --- |
| 1 | [[Home]] | How this wiki is organised |
| 2 | [[Overview]] | What the product is, who it is for, the three runtime pieces |
| 3 | [[Design-Decisions]] | Why those pieces exist and the security / data-isolation choices |
| 4 | [[Architecture]] | How a request travels from browser to Postgres (or the host OS) |
| 5 | [[Console-Database]] | The `postggresively` meta database and every table in it |
| 6 | [[Security]] | JWT sessions, passkeys, step-up, read-only mode, quoting, secrets |
| 7 | [[Agent]] | The localhost process that owns systemd, logs, dumps, and updates |
| 8 | [[Backend]] | The public Go API: packages, boot sequence, routing |
| 9 | [[Web-Console]] | The Next.js UI: pages, shell, client libraries |
| 10 | [[Features]] | Every operator-facing feature and how it is implemented |
| 11 | [[Connections]] | Engines, `?conn=` / `?db=`, encryption, capability matrix |
| 12 | [[API-Directory]] | Every backend HTTP endpoint, bodies, statuses, auth |
| 13 | [[Agent-API]] | Every agent `/v1` endpoint the backend proxies |
| 14 | [[External-Services]] | GitHub, GA4, Clarity, GHCR — who calls what |
| 15 | [[Configuration]] | Environment variables for agent, backend, and web |
| 16 | [[Deployment]] | systemd, PM2 bundle, Docker, release pipeline |
| 17 | [[Marketing]] | The public site (not shipped in the product) |
| 18 | [[Development]] | Local run, layout conventions, how to add an engine |
| 19 | [[Limitations]] | Known gaps, schema that is unused, v2 notes |

## Source of truth

The wiki describes the code as it lives in [`workvar/postgressively`](https://github.com/workvar/postgressively). When code and wiki disagree, trust the code — especially `backend/internal/api/router.go` and `agent/internal/httpapi/routes.go` for the request directory.

Product homepage: [postgressively.vercel.app](https://postgressively.vercel.app)
