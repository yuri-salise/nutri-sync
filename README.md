# NutriSync-RAG

<div align="center">

![NutriSync-RAG Banner](https://img.shields.io/badge/NutriSync--RAG-Activity--Synchronized%20Nutrition%20%26%20GPS%20Tracker-10B981?style=for-the-badge&logo=fastapi&logoColor=white)

**An activity-synchronized nutritional retrieval-augmented generation and geolocation workout tracking platform.**

[![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![React](https://img.shields.io/badge/React-18.3+-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.6+-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![PostgreSQL 17](https://img.shields.io/badge/PostgreSQL-17%20%2B%20pgvector-336791?style=flat-square&logo=postgresql&logoColor=white)](https://github.com/pgvector/pgvector)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4+-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white)](https://tailwindcss.com)
[![Docker](https://img.shields.io/badge/Docker-Compose%20Ready-2496ED?style=flat-square&logo=docker&logoColor=white)](https://www.docker.com)
[![Coverage](https://img.shields.io/badge/Pytest_Coverage-%E2%89%A560%25-brightgreen?style=flat-square&logo=pytest&logoColor=white)](https://pytest.org)
[![Code Style: Ruff](https://img.shields.io/badge/Code_Style-Ruff-black?style=flat-square&logo=ruff&logoColor=white)](https://github.com/astral-sh/ruff)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)](#-license--acknowledgments)

**Live:** [nutrisync-one.vercel.app](https://nutrisync-one.vercel.app) &nbsp;•&nbsp;
[📖 System Manual (D1)](docs/01-system-documentation/README.md) &nbsp;•&nbsp;
[🧭 Project Guide](docs/PROJECT_GUIDE.md) &nbsp;•&nbsp;
[👤 User Manual (D2)](docs/02-user-manual/README.md) &nbsp;•&nbsp;
[🔬 Research Paper (D4)](docs/04-paper/README.md)

</div>

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
  - [Athlete & Member](#athlete--member-athlete)
  - [Coach & Administrator](#coach--administrator-admin)
- [System Architecture](#-system-architecture)
- [RAG Nutrition Pipeline](#-rag-nutrition-pipeline)
- [Technology Stack](#-technology-stack)
- [Project Directory Structure](#-project-directory-structure)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Method 1: Docker Compose (Recommended)](#method-1-docker-compose-recommended)
  - [Method 2: Bare-Metal Local Development](#method-2-bare-metal-local-development)
- [Database Seeding](#-database-seeding)
- [Demo Credentials](#-demo-credentials)
- [Environment Variables](#-environment-variables)
- [API Reference](#-api-reference)
- [Testing & Quality Assurance](#-testing--quality-assurance)
- [CI/CD & Deployment](#-cicd--deployment)
- [Research & Evaluation](#-research--evaluation)
- [Academic Context](#-academic-context)
- [License & Acknowledgments](#-license--acknowledgments)

---

## 💡 Overview

Standard fitness applications suffer from two fundamental disconnects:
1. **Static Macro Targets:** Prescribing rigid, fixed daily caloric and macronutrient allowances regardless of daily fluctuations in actual athletic energy expenditure.
2. **LLM Nutritional Hallucination:** Relying on ungrounded generative AI models for meal logging that hallucinate macro values, especially for regional cuisines (such as Filipino dishes).

**NutriSync-RAG** addresses both problems with a grounded architecture:
- **Retrieval-Augmented Generation (RAG):** Splits a meal description into items and quantities, retrieves the closest food from the **DOST-FNRI** (Philippine Food and Nutrition Research Institute) and **USDA FoodData Central (SR Legacy)** tables with a hybrid score (word overlap plus 384-dimensional embedding similarity), and scales that food's per-100 g macros by the estimated grams. Embeddings use `all-MiniLM-L6-v2` when `sentence-transformers` is installed; otherwise a built-in deterministic hash embedding is used, which is the case on Vercel and in the default Docker image. Matching runs in Python over the knowledge-base rows; the stored `pgvector` column is not used for search.
- **Dynamic Activity Synchronization:** Estimates energy expenditure from workout duration (MET-based) and GPS activities (distance, time, and elevation gain), then adds it to the day's calorie, carbohydrate and fat targets, plus 20 g of protein on strength days. These are estimates; heart rate is not used.

---

## ✨ Key Features

### Athlete & Member (`athlete`)

- **📊 Dynamic Activity-Synced Dashboard**
  - A calorie progress ring, and progress bars for protein, carbohydrates, and fat.
  - Daily allowance scaling derived from logged training expenditure.
  - Light and dark themes that follow the device setting, with a switch in the top bar.
- **🥑 Grounded RAG Food Macro Scanner**
  - Natural language meal decomposition from text, or from a photo when a free Gemini or Groq key is set on the server. A vision model only names the foods and guesses grams; the macros still come from the FNRI/USDA tables. Without a key the API answers "Photo analysis is not configured on this server". Keys are set on the production server, but photo analysis has not been evaluated.
  - Hybrid retrieval (word matching plus embedding similarity) over DOST-FNRI and USDA composition tables.
  - A match score and a per-item serving breakdown that the user can edit.
  - Items that match poorly are reported as not found and add no calories.
- **🏋️ Workout & Routine Logger**
  - Reusable **Workout Routines (Templates)** that pre-populate a split.
  - Exercise, set, rep, and weight logging with a **Rest Timer**.
  - Automatic **Personal Record (PR)** detection.
- **🗺️ Geolocation Road & Trail Tracker**
  - Browser GPS tracking for **Run**, **Walk**, **Ride**, and **Hike**.
  - Road vs. trail surface type, with elevation gain.
  - Route rendering on **Leaflet / OpenStreetMap**.
  - Estimated energy expenditure and calories burned.
- **👥 Social & Community Training Feed**
  - Publish posts, workouts, and GPS routes to a shared feed.
  - **Kudos** and **comments**.
  - A "Coach" tag on coaches, and a note when a coach gives kudos.
  - Other people's routes lose their first and last 200 m; private activities stay private.

### Coach & Administrator (`admin`)

- **🛡️ Exercise Library**
  - Add and remove the built-in exercises every athlete sees.
  - Athletes' own exercises stay private to them and need no approval.
- **🏆 PR Verification**
  - Available through the API (`PATCH /api/v1/workout-sets/{id}/verify`); there is no screen for it yet.
- **🔍 RAG Traceability Log**
  - Per-inference record: query, retrieved item IDs, top similarity score, predicted macros, latency, and whether the fallback was used (Requirement T4).
- **📚 Nutrition Knowledge Base**
  - List the indexed DOST-FNRI and USDA items.

---

## 🏗️ System Architecture

Production runs on Vercel and Supabase:

```
                      [ User Browser (Mobile / Desktop) ]
                                      |
                                      | HTTPS
                                      v
                          [ Vercel (one project) ]
                       /                         \
         / (static frontend)                      \ /api/* (REST API)
                     v                             v
        [ React 18 + Vite build ]        [ FastAPI as a Python function ]
        - TypeScript, Tailwind CSS       - SQLAlchemy 2.0 (async)
        - Leaflet.js                     - Pydantic v2 & JWT auth
                                         - In-memory food matcher
                                                   |
                                                   | SQL (transaction pooler)
                                                   v
                              [ Supabase: PostgreSQL 17 + pgvector ]
                              - 14 tables, 7,894 foods
```

The same code also runs self-hosted with Docker Compose: Caddy in front of Nginx (frontend), FastAPI and PostgreSQL, published through Tailscale Funnel.

---

## 🧠 RAG Nutrition Pipeline

```mermaid
flowchart TD
    A["User input (text meal description)"] --> B["Split into items; read amounts and units"]
    B --> C["Find candidate foods that share a word (FNRI + USDA tables)"]
    C --> D["Score: 0.8 x word match + 0.2 x embedding similarity"]
    D --> E{"Best score"}
    E -- ">= 0.60 or 0.40-0.59" --> F["Use the matched food and the portion that fits the unit"]
    E -- "< 0.40" --> G["Report as not found (no calories added)"]
    F --> H["Compute macros: per-100 g values x grams"]
    G --> H
    H --> I["Write audit record to rag_scan_logs (latency, score, model version, fallback flag)"]
    I --> J["Return estimate flagged machine-generated; the user confirms before saving"]
```

---

## 💻 Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend Client** | **React 18.3**, **TypeScript 5.6**, **Vite 5.4**, **Tailwind CSS 3.4** (soft-UI design tokens), **Plus Jakarta Sans** (self-hosted), **Leaflet.js 1.9**, **Lucide React**, **Vitest** |
| **Backend API** | **Python 3.10+**, **FastAPI 0.115**, **Pydantic v2.9**, **SQLAlchemy 2.0 (Async)**, **Alembic 1.13**, **HTTPX**, **Pytest** |
| **Database** | **PostgreSQL 17** with **pgvector** (stores a 384-dim embedding per food; matching itself runs in Python), SQLite for bare-metal dev |
| **Retrieval / NLP** | Python word matching plus a built-in 384-dim hash embedding; `sentence-transformers/all-MiniLM-L6-v2` is optional and was measured to give no accuracy gain (see D1 chapter 6) |
| **DevOps & Ingress** | **Vercel** (frontend + FastAPI functions) with **Supabase** Postgres; or self-hosted with **Docker Compose**, **Caddy 2** (reverse proxy), **Tailscale Funnel** (public HTTPS) |
| **Quality & Linting** | **Ruff**, **ESLint 9**, **pytest-cov** (60% minimum enforced in CI) |

---

## 📁 Project Directory Structure

```text
nutri-sync/
├── backend/
│   ├── alembic/                      # Database migrations (schema source of truth on PostgreSQL)
│   ├── app/
│   │   ├── api/                      # Health & v1 REST endpoints
│   │   │   └── v1/                   # Auth, Workouts, Runs, RAG, Community, Sync
│   │   ├── core/                     # Configuration, JWT security, logging
│   │   ├── db/                       # SQLAlchemy models and sessions
│   │   ├── schemas/                  # Pydantic validation schemas
│   │   ├── scripts/                  # Data ingestion & seeder utilities
│   │   │   ├── data/                 # DOST-FNRI (101 items) & USDA SR Legacy (7,793 items) CSVs
│   │   │   ├── evaluate_scanner.py   # RAG benchmark script
│   │   │   ├── seed_demo_data.py     # Demo accounts, splits, runs, and PRs
│   │   │   └── seed_nutrition.py     # Vector indexing seeder
│   │   └── services/                 # RAG, embeddings, MET calculations, GPS routing
│   ├── tests/                        # Pytest suite
│   ├── Dockerfile                    # Backend container definition
│   ├── requirements.txt              # Runtime Python dependencies
│   └── requirements-dev.txt          # Plus SQLite, tests and lint (local dev, CI)
├── frontend/
│   ├── src/
│   │   ├── components/               # UI components (rings, feed, modals, rest timer, maps)
│   │   ├── context/                  # React auth context
│   │   ├── pages/                    # Route views (dashboard, scanner, logger, feed, admin)
│   │   ├── services/                 # API client
│   │   └── types/                    # Shared TypeScript types
│   ├── Dockerfile                    # Vite build + Nginx static server
│   └── package.json                  # Dependencies and npm scripts
├── deploy/
│   ├── Caddyfile                     # Reverse proxy routing & security headers
│   ├── backup.sh, restore.sh         # Self-hosted database backup and restore test
│   ├── supabase/harden.sql           # Locks Supabase's Data API out of the public schema
│   └── VERCEL_SUPABASE.md            # Vercel + Supabase setup guide
├── docs/                             # Academic & engineering deliverables
│   ├── 01-system-documentation/      # D1 technical chapters (draft)
│   ├── 02-user-manual/               # D2 draft with screenshots
│   ├── 03-api/                       # D3: openapi.yaml (generated)
│   ├── 04-paper/                     # D4: IEEE paper (Word, PDF, source text)
│   ├── 05-presentation/              # Slides and presentation script
│   ├── PROJECT_GUIDE.md              # The whole project explained in plain language
│   ├── diagrams/                     # Mermaid diagram sources
│   └── evaluation/                   # Scanner results and weighed-meal procedure
├── e2e/                              # Playwright end-to-end tests
├── vercel.json                       # Vercel services: frontend + backend, /api routing
├── compose.yaml                      # Docker Compose services
├── .env.example                      # Environment variable template
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (Docker Engine $\ge 24.0$, Docker Compose v2)
- *Or for local bare-metal execution:* **Python 3.10+** and **Node.js 20+**

---

### Method 1: Docker Compose (Recommended)

1. **Clone the repository:**
   ```bash
   git clone https://github.com/yuri-salise/nutri-sync.git
   cd nutri-sync
   ```

2. **Configure environment variables:**
   ```bash
   cp .env.example .env
   ```
   *(Set `DB_PASSWORD` and `SECRET_KEY` in `.env`)*

3. **Build and launch containers:**
   ```bash
   docker compose up -d --build
   ```

4. **Apply migrations and seed data:**
   ```bash
   docker compose exec api alembic upgrade head
   docker compose exec api python -m app.scripts.seed_nutrition
   docker compose exec api python -m app.scripts.seed_demo_data
   ```

5. **Access the platform:**
   - **Web Application:** [http://localhost:8080](http://localhost:8080)
   - **Interactive API Docs (Swagger UI):** [http://localhost:8080/api/docs](http://localhost:8080/api/docs)
   - **Alternative ReDoc Docs:** [http://localhost:8080/api/redoc](http://localhost:8080/api/redoc)
   - **API Health Check:** [http://localhost:8080/api/health](http://localhost:8080/api/health)

---

### Method 2: Bare-Metal Local Development

<details>
<summary>Click to view local development setup (without Docker)</summary>

#### 1. Backend Setup
```bash
cd backend
python -m venv .venv

# Windows PowerShell:
.\.venv\Scripts\Activate.ps1
# macOS/Linux:
source .venv/bin/activate

pip install --upgrade pip
pip install -r requirements-dev.txt

# Create backend/.env first. For SQLite:
#   SECRET_KEY=<any long random text>
#   DATABASE_URL=sqlite+aiosqlite:///./nutrisync.db
#   DATABASE_URL_SYNC=sqlite:///./nutrisync.db
# (or PostgreSQL URLs). Then start the FastAPI server:
uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
```

#### 2. Seed Nutritional Knowledge Base
```bash
python -m app.scripts.seed_nutrition
python -m app.scripts.seed_demo_data
```

#### 3. Frontend Setup
```bash
cd ../frontend
npm install
npm run dev
```

The frontend runs on [http://localhost:5173](http://localhost:5173). Set `FRONTEND_ORIGIN=http://localhost:5173` in `.env` so the backend accepts its requests.

</details>

---

## 🥑 Database Seeding

The application includes two nutrition datasets:

- `backend/app/scripts/data/fnri_food_composition.csv`: **101 Filipino food entries** (e.g., *Adobong Manok*, *Sinigang na Baboy*, *Tinolang Manok*, *Inihaw na Bangus*, *Sinangag*, *Taho*).
- `backend/app/scripts/data/usda_food_composition.csv`: **7,793 USDA entries** converted from the USDA FoodData Central **SR Legacy** CSV download (public domain), with every USDA household portion kept in a `portions` column so the scanner can pick the one that matches what you typed ("1 cup", "a medium apple"). Regenerate it with `python -m app.scripts.convert_usda_sr_legacy --src <folder with the unzipped SR Legacy CSVs>`.

The seeder computes an embedding for each row and writes it to the `nutrition_knowledge_items` table. A full run should produce **7,894 rows** (101 + 7,793). Record the actual count from your run in the D1 Testing chapter rather than relying on a sample report.

```bash
docker compose exec api python -m app.scripts.seed_nutrition
```

---

## 🔑 Demo Credentials

Demo accounts created by `seed_demo_data.py`. They hold sample data only.

| Role | Name | Email | Password | Scope & Privileges |
| :--- | :--- | :--- | :--- | :--- |
| **Athlete** | Yuri Salise | `athlete@nutrisync.com` | `Password123!` | Dashboard, workouts, run tracker, RAG food scanner, community feed. |
| **Coach / Admin** | Coach Rinante Buntod | `admin@nutrisync.com` | `Password123!` | Exercise library, scan history (audit log), food database, feed moderation. |

---

## ⚙️ Environment Variables

A full template is in [`.env.example`](.env.example). Main variables:

| Variable | Default Value | Description |
| :--- | :--- | :--- |
| `SECRET_KEY` | *(Required)* | Secret key for signing HS256 JWT access and refresh tokens |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | `60` | Lifespan of JWT access tokens |
| `LOGIN_RATE_LIMIT` | `5/minute` | Login attempts allowed per email (`<count>/<second\|minute\|hour>`) |
| `FRONTEND_ORIGIN` | `http://localhost:5173` | The only browser origin allowed by CORS (comma-separated for more than one) |
| `PUBLIC_APP_URL` | `http://localhost:8080` | Public address users open; Docker Compose sets `FRONTEND_ORIGIN` from it |
| `DB_USER` | `nutrisync_user` | Database user (Docker Compose and the backup scripts) |
| `DB_PASSWORD` | *(Required for Compose)* | Database password (Docker Compose and the backup scripts) |
| `DB_NAME` | `nutrisync_db` | Database name (Docker Compose and the backup scripts) |
| `DATABASE_URL` | *(Required)* | Asynchronous connection string (`postgresql+asyncpg://...` or `sqlite+aiosqlite://...`) |
| `DATABASE_URL_SYNC` | *(Required)* | Synchronous connection string used by Alembic migrations |
| `DB_SERVERLESS` | `false` | `true` on Vercel: no app-side pool, for Supabase's transaction pooler |
| `GEMINI_API_KEY`, `GROQ_API_KEY` | *(empty)* | Meal photo analysis; an empty key skips that provider |
| `EMBEDDING_MODEL_NAME` | `all-MiniLM-L6-v2` | SentenceTransformers model for 384-dim vectors |

---

## 📡 API Reference

Routes live under `/api/v1` unless noted. Error responses use one JSON shape: `{"error": {"code", "message", "details"}}`. The full, current contract is the live OpenAPI document at `/api/docs` and the exported [`docs/03-api/openapi.yaml`](docs/03-api/openapi.yaml).

```
GET    /api/health                               -> Health, version, database status
POST   /api/v1/auth/register                     -> Register athlete account
POST   /api/v1/auth/login                        -> Obtain JWT tokens (rate-limited)
GET    /api/v1/auth/me                           -> Current profile
PATCH  /api/v1/auth/me                           -> Update goals or weight
GET    /api/v1/exercises                         -> List exercises
POST   /api/v1/exercises                         -> Submit custom exercise
GET    /api/v1/workout-routines                  -> List routine templates
POST   /api/v1/workout-routines                  -> Create routine template
GET    /api/v1/run-activities                    -> List run/walk/ride/hike activities
POST   /api/v1/run-activities                    -> Record activity with route
POST   /api/v1/rag-nutrition-scans               -> RAG macro scan of a meal description
GET    /api/v1/rag-nutrition-scans               -> RAG inference audit log (admin)
GET    /api/v1/nutrition-logs                    -> List nutrition logs
GET    /api/v1/activity-synced-summary           -> Macro targets adjusted by activity
GET    /api/v1/community-feed                    -> Community feed (paginated)
POST   /api/v1/community-feed/posts              -> Publish post
PUT    /api/v1/community-feed/{type}/{id}/kudos  -> Give kudos (DELETE takes it back)
POST   /api/v1/community-feed/{type}/{id}/comments -> Add comment
```

---

## 🧪 Testing & Quality Assurance

```bash
# 1. Backend tests with coverage (CI requires >= 60%)
docker compose exec api pytest --cov=app --cov-report=term-missing --cov-fail-under=60

# 2. Backend lint (Ruff)
docker compose exec api ruff check .

# 3. Frontend unit tests (Vitest)
cd frontend && npm run test:run

# 4. Frontend lint and type check
cd frontend && npm run lint && npm run build
```

```bash
# 5. End-to-end tests (Playwright) against a running stack with demo accounts
cd e2e && npm ci && npx playwright install chromium
E2E_BASE_URL=http://localhost:8080 npx playwright test

# 6. Scanner evaluation (tuned, held-out and third meal sets)
cd backend && python -m app.scripts.evaluate_scanner
python -m app.scripts.evaluate_scanner --eval-set app/scripts/data/scanner_holdout_set.csv
python -m app.scripts.evaluate_scanner --eval-set app/scripts/data/scanner_third_set.csv
```

**Backup and restore** (requirement D4, self-hosted database): `deploy/backup.sh` and `deploy/restore.sh`; the procedure and a recorded restore test are in `docs/01-system-documentation/07-deployment-and-operations.md`.

---

## 🔄 CI/CD & Deployment

**Production (Vercel + Supabase):** every push to `main` deploys to [nutrisync-one.vercel.app](https://nutrisync-one.vercel.app); other branches get preview deployments. Setup, migrations and secrets are in [`deploy/VERCEL_SUPABASE.md`](deploy/VERCEL_SUPABASE.md).

**Self-hosted (optional):** the GitHub Actions workflow ([`.github/workflows/ci-cd.yml`](.github/workflows/ci-cd.yml)) runs on pull requests and pushes to `main`:

```mermaid
flowchart LR
    A[Push / PR] --> B[Backend CI: Ruff + Pytest on in-memory SQLite]
    A --> C[Frontend CI: ESLint + Vitest + Vite build]
    A --> T[E2E: Docker Compose + Playwright]
    B --> D{Push to main?}
    C --> D
    D -- "Yes, and SELF_HOSTED_DEPLOY=true" --> E[Deploy via self-hosted runner]
    E --> F[Apply Alembic migrations]
    E --> G[Seed nutrition vectors]
    E --> H[Health check for the new commit ID]
```

- **Public address:** Tailscale Funnel on the deployment machine, which gives a stable `https://<machine>.<tailnet>.ts.net` URL. Setup, once per machine:
  1. Install Tailscale and sign in. In the admin console, enable **HTTPS certificates** and **Funnel** for the tailnet.
  2. Forward the public HTTPS port to the local proxy: `tailscale funnel --bg 8080` (check `tailscale funnel --help` for your version's syntax).
  3. Set `PUBLIC_APP_URL` in the server's `.env` to the URL that `tailscale funnel status` prints.
  
  Funnel runs as a background service, so it survives reboots. The URL is stable as long as the machine keeps its Tailscale name.
- **Deployment prerequisite:** the deploy job is off by default. It needs a self-hosted runner with the `[self-hosted, linux, deploy]` labels online and the repository variable `SELF_HOSTED_DEPLOY` set to `true`.

---

## 📊 Research & Evaluation

The RAG scanner benchmark is in [`docs/evaluation/`](docs/evaluation/):

- **`scanner_eval_results.csv`:** 28 meals (`scanner_eval_set.csv`). The matcher was developed while looking at this set, so its scores are optimistic.
- **`scanner_holdout_results.csv`:** 32 meals (`scanner_holdout_set.csv`) with expected foods written from the tables before the scanner was run on them. Its failures were inspected afterwards, so it is no longer untouched.
- **`scanner_third_results.csv`:** 33 meals (`scanner_third_set.csv`), written before the latest matcher fixes; some of its errors were inspected to find bugs.
- **How scores are measured:** "family" precision/recall counts a hit when the scanner finds the right food in any variant (for example raw vs. cooked broccoli); "exact entry" requires the specific table row. Calorie error is computed against reference values taken from the same tables, so it measures parsing, matching and portion estimates, not errors in the tables themselves. **No meal was weighed on a kitchen scale**; see `docs/evaluation/README.md` for the procedure.
- **Latest scores** (`python -m app.scripts.evaluate_scanner [--eval-set <csv>]`):

  | Set | Family precision / recall | Exact entry | Calorie error |
  | :--- | :---: | :---: | :---: |
  | Tuned (28) | 89.1% / 89.1% | 76.4% / 76.4% | 7.8% |
  | Held-out (32) | 87.5% / 87.5% | 65.6% / 65.6% | 13.8% |
  | Third (33) | 88.7% / 88.7% | 74.2% / 74.2% | 8.6% |

  Matching takes about 55 to 70 ms per meal in the evaluation on the author's PC. On Vercel, five logged scans took 2.0 to 3.1 s on a cold instance (which builds the food index) and 30 to 249 ms on a warm one. Most remaining error comes from picking a wrong food or from the amount assumed when none is typed.
- **No-embedding baseline:** scoring on words alone (`--semantic-weight 0`) gives family recall 85.5% / 89.1% / 88.7% and calorie error 10.8% / 14.9% / 8.8% on the three sets; the real `all-MiniLM-L6-v2` model gave 87.3% / 87.5% / 91.9% with worse calorie error (16.8% / 16.6% / 10.2%), so it is not used. A smaller static model was also tried and not adopted (D1 chapter 6).
- There is no comparison against a baseline that does not use the food tables.

Not yet done:
- **Weighed-meal accuracy check:** no meals have been weighed on a kitchen scale yet; follow `docs/evaluation/README.md` to add them.
- **System Usability Scale (SUS)** and **ISO/IEC 25010** user evaluations: no responses are collected yet.
- **User acceptance testing** with target users.

---

## 🎓 Academic Context

- **Institution:** Bachelor of Science in Information Technology (BSIT)
- **Course:** ITSD 85 · Special Topics in Software Development
- **Lead Developer:** Yuri D. Salise (full-stack, RAG pipeline, geolocation, DevOps, testing, documentation)
- **Class Section:** BSIT 4A
- **Adviser / Instructor:** Rinante M. Buntod

---

## 📄 License & Acknowledgments

This project is released under the [MIT License](LICENSE). Third-party data and libraries keep their own licenses, listed below.

### Acknowledgments & Data Sources
- **DOST-FNRI:** Philippine food composition values (101 entries) from the Department of Science and Technology – Food and Nutrition Research Institute. The repository does not yet record which published table each value came from; verify before citing them as official FNRI data.
- **USDA FoodData Central:** Public domain nutrient values.
- **Sentence-Transformers:** `all-MiniLM-L6-v2` embedding weights (Apache-2.0), used only when the optional `sentence-transformers` package is installed.
- **OpenStreetMap & Leaflet.js:** Map tiles and mapping library (ODbL / BSD-2-Clause).
