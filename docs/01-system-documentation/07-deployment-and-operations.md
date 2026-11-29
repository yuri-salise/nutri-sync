# Chapter 7 (draft): Deployment and operations

## 7.1 Infrastructure

**Production (current).**

| Part | What it is |
| :--- | :--- |
| Frontend and API | One Vercel project, `nutrisync`, with two services from `vercel.json`: the static React build, and FastAPI as a Python function in Singapore (`sin1`). |
| Database | Supabase project `nutrisync`, PostgreSQL 17 with pgvector, Singapore. The API connects through the transaction pooler with `DB_SERVERLESS=true`. |
| Public address | https://nutrisync-one.vercel.app |
| Deploy trigger | Vercel deploys each push to `main`; other branches get preview deployments. |

Preview and production deployments share one database. Setup steps are in [`deploy/VERCEL_SUPABASE.md`](../../deploy/VERCEL_SUPABASE.md).

**Self-hosted (optional, used before the move to Vercel).**

| Part | What it is |
| :--- | :--- |
| Host | A Windows PC running WSL2 (Ubuntu) and Docker Desktop. |
| Containers | Compose project `finalproject`: `db` (PostgreSQL 17 + pgvector, volume `db-data`), `api` (FastAPI), `web` (Nginx with the built React app), `proxy` (Caddy, published on port 8080). |
| Public HTTPS | Tailscale Funnel forwards a public HTTPS address to `localhost:8080`. |
| CI/CD runner | A GitHub Actions self-hosted runner in WSL with labels `self-hosted`, `linux`, `deploy`. The deploy job is off unless the repository variable `SELF_HOSTED_DEPLOY` is `true`. |

The self-hosted site is only reachable while that PC, WSL, Docker Desktop and Tailscale are running.

## 7.2 CI/CD pipeline

```mermaid
flowchart LR
    PR["Pull request or push"] --> B["backend: ruff + pytest (PostgreSQL service) + coverage >= 60%"]
    PR --> F["frontend: ESLint + Vitest + production build"]
    PR --> E["e2e: Docker Compose stack + Playwright (not a deploy gate)"]
    B --> D
    F --> D
    PR --> V["Vercel: preview for a branch, production for main"]
    D["push to main and SELF_HOSTED_DEPLOY=true:<br/>deploy on the self-hosted runner"] --> D1["copy secrets file to .env"]
    D1 --> D2["docker compose up -d --build"]
    D2 --> D3["alembic upgrade head"]
    D3 --> D4["seed_nutrition --truncate"]
    D4 --> D5["health check: /api/health shows the new commit ID"]
```

*Figure 7.1. Pipeline.* Workflow file: `.github/workflows/ci-cd.yml`. A screenshot of a green run must be added to the submitted document **[PEOPLE]**.

## 7.3 Environment variables (names only)

Defined in `.env.example`: `APP_NAME`, `APP_VERSION`, `API_V1_PREFIX`, `SECRET_KEY`, `ACCESS_TOKEN_EXPIRE_MINUTES`, `REFRESH_TOKEN_EXPIRE_DAYS`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`, `DATABASE_URL`, `DATABASE_URL_SYNC`, `FRONTEND_ORIGIN`, `PUBLIC_APP_URL`, `EMBEDDING_MODEL_NAME`, `LOGIN_RATE_LIMIT`, `GEMINI_API_KEY`, `GEMINI_VISION_MODEL`, `GROQ_API_KEY`, `GROQ_VISION_MODEL`. On Vercel, also `DB_SERVERLESS` (see `deploy/VERCEL_SUPABASE.md`).

On Vercel, secrets are stored as sensitive environment variables. On a self-hosted server they live in one file outside the repository (`/home/deploy/secrets/finalproject.env`, owner-only permissions), which the deploy copies to `.env`. Neither is ever committed.

## 7.4 Deploy procedure

**Production:** merge or push to `main`; Vercel builds and deploys both services. Migrations are **not** applied automatically: run `alembic upgrade head` against the Supabase session pooler first, then run `deploy/supabase/harden.sql` again. After the deploy, check that `/api/health` reports `"database": "connected"`.

**Self-hosted, automatic (opt-in):** the deploy job builds the images, starts the containers, applies migrations, reloads the food tables (`seed_nutrition --truncate`, so they never duplicate) and waits until `/api/health` reports the new commit ID.

**Self-hosted, manual:** on the server, from the workspace folder, run `docker compose -p finalproject up -d --build`, then `docker compose -p finalproject exec -T api alembic upgrade head`.

## 7.5 Rollback procedure

**Production:** promote the last good deployment in the Vercel dashboard, or use the steps below; Vercel redeploys on the push.

1. Find the last good commit (green run on `main`).
2. Revert the bad change with `git revert <sha>` and push; the pipeline redeploys the previous behaviour. (Re-running the workflow of the old commit also works.)
3. If the bad release added a migration that must be undone, run `alembic downgrade -1` (self-hosted: `docker compose -p finalproject exec -T api alembic downgrade -1`) **before** deploying the older code, after taking a backup.
4. Confirm `/api/health` is healthy (self-hosted: it also shows the expected commit ID).

## 7.6 Backup and restore (requirement D4)

Scripts: `deploy/backup.sh` and `deploy/restore.sh`. They cover the self-hosted database. **No backup of the Supabase database has been set up or tested yet.**

```bash
# Back up (writes ~/backups/db_<date>.sql and keeps the newest 14)
COMPOSE_DIR=<folder with compose.yaml and .env> bash deploy/backup.sh ~/backups

# Daily at 02:00 with cron (add with `crontab -e`)
0 2 * * * COMPOSE_DIR=<folder> bash <repo>/deploy/backup.sh ~/backups

# Restore test: loads into a scratch database "<DB_NAME>_restore_test", prints row counts
# next to the live ones, then drops the scratch database
COMPOSE_DIR=<folder> bash deploy/restore.sh ~/backups/db_<date>.sql --drop-after

# Real restore after a disaster: stop the api container, restore into an empty database
# with the real name, then start the api again
COMPOSE_DIR=<folder> bash deploy/restore.sh ~/backups/db_<date>.sql <empty_database_name>
```

Dumps contain user data. They stay on the server (`*.sql` is git-ignored) and files are created readable by the owner only. **Limits:** backups are on the same machine as the database, so a disk failure loses both; copy them elsewhere regularly. The cron entry above is a recommendation and has **not** been installed.

### Restore test record

| Item | Value |
| :--- | :--- |
| Date | 2026-11-17, about 23:35 (server local time) |
| Backup file | `db_2026-11-17_233536.sql`, 10,733,203 bytes, made from the live database |
| Restored into | scratch database `nutrisync_db_restore_test` (dropped afterwards) |
| Rows checked (restored / live) | users 2 / 2; nutrition_knowledge_items 7,894 / 7,894; workout_sessions 1 / 1; run_activities 1 / 1; rag_scan_logs 12 / 12 |
| Schema version in the restored copy | `005_food_portions` |
| Result | Passed: every checked count matched; no errors. |

## 7.7 Monitoring

`GET /api/health` returns status, version (the commit ID when self-hosted) and database connectivity, and returns 503 when the database is down. Production logs are in the Vercel and Supabase dashboards. Self-hosted container logs: `docker compose -p finalproject logs --tail 100 api`. There is no external monitoring or alerting.

## 7.8 Known issues

- Row-level security policies do not filter the application's own queries (see chapter 4); access control relies on the checks in each endpoint.
- The first scan on a cold Vercel instance takes 2 to 3 seconds because the instance builds the food index. The warm-up at start-up failed with a database error on one observed cold start; scans still worked.
- Preview and production deployments share one database.
- Migrations on Supabase are applied by hand.
- No branch ruleset on `main` (requirement DP5).
- The Supabase database has no tested backup; self-hosted backups are not copied off the machine or scheduled.
- Demo account passwords, including the coach account's, are public in the README and on the sign-in page, and the same accounts exist in production. Anyone can sign in as the coach, so no real personal data should be stored until that password is changed.
