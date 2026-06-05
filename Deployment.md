# Deployment

## How it works

Two delivery paths keep the VPS current after a push to `main`:

**CI** (`.github/workflows/deploy.yml`):
1. Build the Docker image on a GitHub runner (the VPS can't compile TypeScript)
2. Push `sha-<sha>` + `latest` to `ghcr.io/jason-tucker/otterbot`
3. Register slash commands to both guilds by running the built image
4. SSH into the VPS → `docker compose pull` → `docker compose up -d` → verify health
5. Send a Discord webhook notification (success/failure)

**Watchtower** independently polls GHCR (~30 s) and restarts the `otterbot` container when the `:latest` digest changes (label `com.centurylinklabs.watchtower.enable=true`). Either path alone keeps the VPS up to date.

## Required GitHub secrets

| Secret | Value |
|---|---|
| `VPS_HOST` | VPS IP or hostname |
| `VPS_USER` | `botuser` |
| `VPS_SSH_KEY` | Private SSH key content |
| `PROJECT_DIR` | `/home/botuser/projects/otterbot` |
| `DISCORD_DEPLOY_WEBHOOK` | Discord webhook URL |
| `DISCORD_BOT_TOKEN` | Bot token |
| `DISCORD_CLIENT_ID` | Application ID |

Note: `EUPHORIC_API_KEY` and `DATABASE_URL` are only needed in the VPS `.env`, not as GitHub secrets — the command-registration step passes placeholders since the API isn't called there.

## VPS management

```bash
otterbot status       # docker compose ps
otterbot logs         # live tail
otterbot tail 50      # last 50 lines
otterbot restart      # restart bot container
otterbot update       # git pull + image pull + restart
otterbot env          # edit .env and reload
otterbot db:shell     # psql into postgres (no host port is exposed)
```

> After editing `.env`, run `docker compose up -d` (not `docker compose restart`) so the container re-reads the file.

## Re-seeding after a DB wipe

The DB has no host port; run seeds against the compose network (or `docker exec`). Example using the in-container DB URL:

```bash
docker compose exec otterbot node_modules/.bin/tsx scripts/seed.ts
docker compose exec otterbot node_modules/.bin/tsx scripts/seedOcStock.ts
```

For local non-Docker dev, point `DATABASE_URL` at your local Postgres and run `pnpm db:seed`.

## Guilds

Commands deploy to two guilds (hardcoded in `src/config/guilds.config.ts`):
- `883149218942947350` — production
- `552646508529319978` — dev
