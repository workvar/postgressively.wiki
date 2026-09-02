# External services

What talks to the network besides Postgres and the loopback agent.

## Called by the backend

| Service | URL | When | Credentials | If missing |
| --- | --- | --- | --- | --- |
| **Host agent** | `PG_AGENT_URL` (default `http://127.0.0.1:8081`) `/v1/...` | Status, stats, discover, service, backups, logs, updates | `PG_AGENT_TOKEN` | Agent pages 502; rest of console works |
| **GitHub Releases** | `GET https://api.github.com/repos/workvar/postgressively/releases/latest` | `GET /api/updates`, cache **1 hour**, Accept `application/vnd.github+json` | none (public) | `checkError` on the updates payload |
| **GitHub Issues** | `POST https://api.github.com/repos/workvar/postgressively/issues` | `POST /api/bugs`, label `bug` | baked `bugs.Token` (`GH_BUG_TOKEN` at release build) | **503** `configured: false` |
| **GA4 Measurement Protocol** | `https://www.google-analytics.com/mp/collect?measurement_id=…&api_secret=…` | Anonymous product events when enabled | baked `MeasurementID` + `APISecret` | Client is inert; queue stays local |

There is **no Linear**. Bug reports are GitHub Issues only.

Analytics and bug credentials are **not environment variables** on the operator machine. Official release CI bakes them via `-ldflags`. A `go build` on your laptop ships both features inert.

## Called by the agent

| Service | URL | When |
| --- | --- | --- |
| **GitHub Releases (files)** | `https://github.com/workvar/postgressively/releases/download/{tag}/{asset}` | PM2 auto-update download |
| **Docker Engine** | local Docker socket / CLI | Docker auto-update (`compose pull` + `up -d`) |

Asset names: `postggresively-{tag}-{darwin\|linux}-{amd64\|arm64\|armv7}.tar.gz`, Windows `…-windows-amd64.zip`.

## Called by the web console (browser)

| Service | URL | When |
| --- | --- | --- |
| **Backend** | `NEXT_PUBLIC_API_URL` | Every API call |
| **Microsoft Clarity** | `https://www.clarity.ms/tag/{NEXT_PUBLIC_CLARITY_PROJECT_ID}` | Only if the id is baked **and** `uiAnalytics` is on |

The backend never calls Clarity. Clarity never sees DSNs (they are not in the page). Row grids set `data-clarity-mask`.

## Called by the marketing site

| Service | URL | When |
| --- | --- | --- |
| **GitHub Releases list** | `GET https://api.github.com/repos/workvar/postgressively/releases` | Download page, revalidate 60s |
| **Release assets** | `https://github.com/workvar/postgressively/releases/download/{tag}/…` | Download buttons |
| **Vercel Analytics** | Vercel | Always on the marketing deploy |
| **GA4 / Clarity** | if `NEXT_PUBLIC_GA_MEASUREMENT_ID` / `NEXT_PUBLIC_CLARITY_PROJECT_ID` set | Marketing only |

## Called by CI (`.github/workflows/release.yml`)

On tag `v*`:

- Cross-compile agent + backend, bake `version` + `bugs.Token`
- Build `web` standalone / bundle into platform archives
- Push images to **GHCR**: `ghcr.io/workvar/postgressively-{agent,backend,web}:{tag|latest}` (`linux/amd64,arm64`)
- Attach `.tar.gz` / `.zip` plus a `docker-compose` archive to the GitHub Release

**Actions secrets / variables used by that workflow:**

| Name | Kind | Purpose |
| --- | --- | --- |
| `GH_BUG_TOKEN` | secret | `issues: write` on this repo; baked into backend |
| `GA_MEASUREMENT_ID` | variable | baked into backend |
| `GA_API_SECRET` | secret | baked into backend |
| `CLARITY_PROJECT_ID` | variable | baked into web as `NEXT_PUBLIC_CLARITY_PROJECT_ID` |

A local `docker compose up --build` does **not** pass those args; images you build yourself are inert.

## What is never called

- No Sentry / Datadog
- No license server
- No phone-home besides the optional GA4 events above
- No third-party auth provider (no Google/GitHub login for the console)

Continue with [[Configuration]].
