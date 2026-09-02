# Deployment

Three supported ways to run agent + backend + web. Marketing is a separate Vercel site and is never in these bundles.

## 1. Linux server you control (user systemd)

```bash
cp agent/.env.example agent/.env      # fill in
cp backend/.env.example backend/.env
./scripts/deploy.sh
```

`scripts/deploy.sh`:

- Refuses to run if the env files are missing (no placeholder secrets)
- Builds agent and backend binaries
- Builds `web` with `output: "standalone"` (`scripts/build-web.mjs`), baking `POSTGGRESSIVELY_BACKEND_URL` (default `http://127.0.0.1:{PG_ADDR port}`) and optional `POSTGGRESSIVELY_CLARITY_PROJECT_ID`
- Installs **user** units: `~/.config/systemd/user/postggresively-{agent,backend,web}.service` from `deploy/*.service`
- Starts in order: agent → backend → web
- Re-running after `git pull` rebuilds and restarts all three

No root, no dedicated system user, nothing installed outside the checkout. `loginctl enable-linger $USER` keeps units alive after logout.

The account that runs `deploy.sh` needs whatever privileges `systemctl` on the Postgres unit and writes to `AGENT_BACKUP_DIR` already require (polkit, sudoers, or being the Postgres user).

In-app auto-update does **not** cover this install kind.

## 2. Downloadable bundle (PM2)

Every `v*` tag publishes per-platform `.tar.gz` / `.zip` on [GitHub Releases](https://github.com/workvar/postgressively/releases): prebuilt `agent`/`backend`, `web` source, `ecosystem.config.js`, `config.example.json`.

```bash
cp config.example.json config.json   # jwtSecret, agentToken, Postgres URL, backendUrl
npm install
npm run setup                        # builds web standalone
npm start                            # pm2 start
```

Node 18+ is the only toolchain you need. `backendUrl` must be the address **browsers** can hit; changing it requires `npm run setup` then `npm run restart`.

Day to day: `npm run status|logs|restart|stop`. `pm2 save` already ran; `pm2 startup` / `pm2 resurrect` for reboot.

Official builds can apply updates from **Help → Updates** (step-up). Preserves `config.json`, `data/`, `backups/`.

## 3. Docker Compose

```bash
cd docker
cp .env.example .env
docker compose up -d --build
```

Runs Postgres 16 Alpine + agent + backend + web. Open `PUBLIC_URL` (default `http://localhost:3000`). First load → `/setup`.

`AGENT_ALLOW_SERVICE_CONTROL=false` — a container cannot drive host systemd. Browsing, SQL, and row editing still work.

Images also published to GHCR as `ghcr.io/workvar/postgressively-{agent,backend,web}`. Compose in this repo **builds locally** by default; published images only matter if you pin and pull them.

Auto-update needs Docker CLI inside the agent container **and** a `docker.sock` mount (commented out by default). Without it, Updates shows `docker compose pull && up -d` to run on the host. Pin with `POSTGGRESSIVELY_VERSION=vX.Y.Z`.

A compose archive ships on each release as `postggresively-{tag}-docker-compose.tar.gz`.

## Local development

```bash
cp agent/.env.example agent/.env
cp backend/.env.example backend/.env
make agent          # :8081
make backend        # :8080   (other shell)
cd web && npm i && cp .env.local.example .env.local && npm run dev  # :3000
```

Or `scripts/dev.sh`, which creates missing env files from examples and starts all three, waiting on ports. Ctrl+C kills the process groups.

`Makefile` also has `tidy`, `build` (writes `bin/`), `hashpw`.

## Release pipeline

`.github/workflows/release.yml` on tag `v*`:

1. Cross-compile agent/backend: linux amd64/arm64/armv7, darwin amd64/arm64, windows amd64
2. Bake `internal/version.Version` and `internal/bugs.Token`
3. Bundle bins + `web/` source + PM2 files
4. Multi-arch Docker push to GHCR (Clarity from `vars.CLARITY_PROJECT_ID`)
5. Package `docker/` as its own archive
6. `softprops/action-gh-release` attaches artifacts + generated notes

## Reverse proxy

TLS in front of backend and web. Same origin is the simple path. Split origins need matching CORS, WebAuthn origins, and a rebuilt UI (`NEXT_PUBLIC_API_URL`).

Continue with [[Marketing]].
