# Marketing site

`marketing/` is a **separate Next.js app** for the public landing page and download/setup guides. It is **not** copied into release archives, Docker images, or the systemd/PM2 product. Operators never need it.

Live: [postgressively.vercel.app](https://postgressively.vercel.app)

## Pages

| Route | Role |
| --- | --- |
| `/` | Landing: hero, stats, marquee, features, engines, quotes, deploy options |
| `/download` | Platform picker, setup guide (Docker / PM2 / systemd), release assets |

Dev port **3001** so it does not collide with the console on 3000.

## How downloads work

1. `GET https://api.github.com/repos/workvar/postgressively/releases` (revalidate 60s; no-store retry if the latest tag has no assets yet)
2. Map tag → asset URL `https://github.com/workvar/postgressively/releases/download/{tag}/postggresively-{tag}-{platform}.{tar.gz|zip}`
3. Platforms: `darwin-amd64`, `darwin-arm64`, `linux-amd64`, `linux-arm64`, `linux-armv7`, `windows-amd64`, plus a docker-compose archive
4. Setup methods in `marketing/lib/setup-guides.ts`: Docker Compose, PM2, systemd (Linux/Pi). Headless wget helpers. systemd can clone git or fetch `…/archive/refs/heads/main.tar.gz`

Fallback tag if GitHub is empty: `v1.1.2` (keep this in sync when changing the code).

## Analytics on marketing only

- `@vercel/analytics` always
- Optional `NEXT_PUBLIC_GA_MEASUREMENT_ID`
- Optional `NEXT_PUBLIC_CLARITY_PROJECT_ID`

Theme: `localStorage` `pg-theme` (not the console's toggle).

Continue with [[Development]].
