# Deployment

## How it works

Every push to `main` triggers GitHub Actions to:
1. Install deps + compile TypeScript (on runner — never on VPS)
2. Register slash commands in both guilds (production + dev)
3. Build Docker image → push to `ghcr.io/jason-tucker/otterbot:latest`
4. SSH into VPS → pull new image → `docker compose up -d`
5. Verify container is running
6. Send Discord webhook notification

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

Note: `EUPHORIC_API_KEY` and `DATABASE_URL` are only needed on the VPS `.env`, not as GitHub secrets.

## VPS management

```bash
otterbot status       # docker compose ps
otterbot logs         # live tail
otterbot tail 50      # last 50 lines
otterbot restart      # restart bot container
otterbot update       # git pull + image pull + restart
otterbot env          # edit .env and reload
otterbot db:shell     # psql into postgres
```

## Re-seeding after DB wipe

```bash
DATABASE_URL=postgresql://otterbot:pass@localhost:5433/otterbot pnpm db:seed
DATABASE_URL=postgresql://otterbot:pass@localhost:5433/otterbot \
  node_modules/.bin/tsx scripts/seedOcStock.ts
```

## Guilds

Commands deploy to two guilds (hardcoded in `src/config/guilds.config.ts`):
- `883149218942947350` — production
- `552646508529319978` — dev
