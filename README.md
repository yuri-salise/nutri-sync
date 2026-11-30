# NutriSync-RAG

<p align="center">
  <a href="https://nutrisync-one.vercel.app"><img src="docs/assets/readme-banner.png" alt="NutriSync: the dashboard, a meal scan result and a GPS recording on three phones" width="100%"></a>
</p>

<p align="center">
  <b>A web app that estimates typed meals from published food tables and adjusts the daily target to recorded training.</b>
</p>

<p align="center">
  <a href="https://nutrisync-one.vercel.app"><b>Live URL</b></a> &nbsp;·&nbsp;
  <a href="https://nutrisync-one.vercel.app/api/docs"><b>API docs</b></a> &nbsp;·&nbsp;
  <a href="docs/05-presentation/NutriSync-Demo-720p.mp4"><b>30-second demo</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/yuri-salise/nutri-sync/releases/tag/v1.0"><b>Release v1.0</b></a> &nbsp;·&nbsp;
  <a href="docs/PROJECT_GUIDE.md"><b>Project guide</b></a>
</p>

<p align="center">
  <a href="https://github.com/yuri-salise/nutri-sync/actions/workflows/ci-cd.yml"><img src="https://github.com/yuri-salise/nutri-sync/actions/workflows/ci-cd.yml/badge.svg?branch=main" alt="CI/CD status"></a>
  <img src="https://img.shields.io/badge/React-18-1D4ED8?logo=react&logoColor=white" alt="React 18">
  <img src="https://img.shields.io/badge/FastAPI-Python-047857?logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/PostgreSQL-17-336791?logo=postgresql&logoColor=white" alt="PostgreSQL 17">
  <img src="https://img.shields.io/badge/tests-99-1D4ED8" alt="99 tests">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-475569" alt="MIT license"></a>
</p>

| | |
| :--- | :--- |
| **Live URL** | https://nutrisync-one.vercel.app |
| **API docs** | https://nutrisync-one.vercel.app/api/docs |
| **Team** | Yuri D. Salise: design, development, testing, deployment and documentation |
| **Section** | BSIT 4A, ITSD 85 (Special Topics in Software Development), Central Mindanao University |
| **Adviser / Instructor** | Rinante M. Buntod |

## Why it exists

Food logging is slow, general databases hold few Filipino dishes, and a chatbot's calorie number has no source. NutriSync **looks the food up instead of guessing**: a typed meal is split into items, each item is matched to a row of a food table, and the calories are plain arithmetic on that row. No language model supplies a nutrient value.

<p align="center">
  <img src="docs/assets/scan.png" width="23%" alt="Meal scan result with three matched foods">
  <img src="docs/assets/work.png" width="23%" alt="Finished workout summary">
  <img src="docs/assets/gps.png" width="23%" alt="GPS recording in dark mode">
  <img src="docs/assets/dash-light.png" width="23%" alt="Dashboard with the adjusted target">
</p>
<p align="center"><sub>Real screens with sample data. The run uses the app's demo mode.</sub></p>

## Features

**Athlete**

- **Meal scanner:** type a meal in English with Filipino food words such as *kanin* and *itlog*; edit the amounts and confirm before saving. A photo can be used when a vision service is available (not yet evaluated).
- **7,894 foods:** 101 Filipino dishes and 7,793 USDA foods. An item that matches poorly is reported as not found and adds no calories.
- **Training:** workouts, reusable routines, a rest timer and personal records; GPS runs, walks, rides and hikes.
- **Synced targets:** estimated calories burned are added to the day's calorie, carbohydrate and fat targets, plus 20 g of protein on strength days. Heart rate is not used.
- **Community feed** with kudos and comments. Other people's routes never include their first and last 200 m.
- **Light and dark themes**, designed for phones first.

**Coach (admin)**

- Manage the shared exercise library.
- Review every meal scan: input, score, matcher version, time taken and embedding used.
- Browse the food database and moderate posts.

## Architecture

<p align="center"><img src="docs/04-paper/figures/fig1-architecture.png" width="70%" alt="Browser, Vercel frontend and API, Supabase PostgreSQL, optional vision model"></p>

The browser talks only to the REST API: **43 operations** (42 under `/api/v1`, plus `/api/health`). The API alone reaches the **14-table** PostgreSQL database and the optional vision service, so credentials stay on the server.

```mermaid
flowchart LR
    A["Typed meal"] --> B["Split into items"]
    B --> C["Match each item<br/>0.8 words + 0.2 embedding"]
    C --> D{"Score"}
    D -- "0.40 or more" --> E["Pick portion, scale the table row"]
    D -- "below 0.40" --> F["Not found, no calories"]
    E --> G["Log the scan"]
    F --> G
    G --> H["User confirms, then saves"]
```

Details: [system design](docs/01-system-documentation/04-system-design.md), [ERD](docs/01-system-documentation/generated/erd.md), [endpoints](docs/01-system-documentation/generated/endpoints.md).

### Measured results

| Test set | Right food, any variant | Exact table row | Calorie error |
| :--- | :---: | :---: | :---: |
| Tuned (28 meals) | 89.1% | 76.4% | 7.8% |
| Held-out (32 meals) | 87.5% | 65.6% | 13.8% |
| Third (33 meals) | 88.7% | 74.2% | 8.6% |

**72 of 93 meals** were within 10% of the reference. The reference comes from the same food tables, all three sets influenced the design, and **no meal was weighed**, so this measures matching and portions, not real-world accuracy. No usability study (SUS, ISO/IEC 25010) or user acceptance test has been done. See [evaluation](docs/evaluation/README.md).

## Tech stack

| Layer | Technology |
| :--- | :--- |
| Client | React 18, TypeScript, Vite, Tailwind CSS, Leaflet |
| API | Python, FastAPI, Pydantic, SQLAlchemy (async), Alembic |
| Database | PostgreSQL 17 with the pgvector extension (Supabase in production) |
| Security | bcrypt, JWT, role checks on the server, login limit of 5 tries a minute per e-mail |
| Tests | pytest, Vitest, Playwright |
| Delivery | GitHub Actions, Vercel; Docker Compose, Nginx and Caddy for self-hosting |

## Run locally

Needs Docker with Compose v2.

```bash
git clone https://github.com/yuri-salise/nutri-sync.git
cd nutri-sync
cp .env.example .env          # then set DB_PASSWORD and SECRET_KEY
docker compose up -d --build
docker compose exec api alembic upgrade head
docker compose exec api python -m app.scripts.seed_nutrition
docker compose exec api python -m app.scripts.seed_demo_data
```

Open http://localhost:8080 (API docs at `/api/docs`, health at `/api/health`). Every variable is listed in [`.env.example`](.env.example); seeding details are in the [seeding guide](backend/SEEDING_GUIDE.md).

<details>
<summary><b>Without Docker</b> (Python 3.10+ and Node.js 20+)</summary>

Create `backend/.env` first:

```ini
SECRET_KEY=<any long random text>
DATABASE_URL=sqlite+aiosqlite:///./nutrisync.db
DATABASE_URL_SYNC=sqlite:///./nutrisync.db
FRONTEND_ORIGIN=http://localhost:5173
```

```bash
cd backend
python -m venv .venv
source .venv/bin/activate      # Windows PowerShell: .\.venv\Scripts\Activate.ps1
pip install -r requirements-dev.txt
python -m app.scripts.seed_nutrition
python -m app.scripts.seed_demo_data
uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
```

```bash
cd frontend
npm install
npm run dev                    # http://localhost:5173
```

</details>

## Test

**99 automated tests:** 51 backend (79% line coverage; CI requires 60%), 32 frontend and 16 browser tests.

```bash
# Backend
cd backend && ruff check . && pytest --cov=app --cov-fail-under=60

# Frontend
cd frontend && npm run lint && npm run test:run && npm run build

# End to end, against a running stack with the demo accounts
cd e2e && npm ci && npx playwright install chromium
E2E_BASE_URL=http://localhost:8080 npx playwright test

# Scanner evaluation
cd backend && python -m app.scripts.evaluate_scanner
```

## Deployment

```mermaid
flowchart LR
    PR["Pull request"] --> T["GitHub Actions<br/>lint, unit, browser tests"]
    T --> M["Merge to main"]
    M --> V["Vercel deploys"]
    V --> H["/api/health must show<br/>the new commit ID"]
```

Production runs on **Vercel** (frontend and API) and **Supabase** (database). Every push to `main` is deployed; the `verify-production` job then fails if the public site does not report that commit. Vercel does not wait for the tests. Setup: [deploy/VERCEL_SUPABASE.md](deploy/VERCEL_SUPABASE.md). Backup, restore and rollback: [operations](docs/01-system-documentation/07-deployment-and-operations.md).

<details>
<summary><b>Self-hosting</b> (optional)</summary>

`docker compose up -d` starts the database, API, frontend and a Caddy proxy; only the proxy publishes a port. The workflow's deploy job is off by default. It needs a self-hosted runner with the labels `self-hosted, linux, deploy` and the repository variable `SELF_HOSTED_DEPLOY` set to `true`.

For a public HTTPS address with Tailscale Funnel:

1. Install Tailscale, sign in, and enable **HTTPS certificates** and **Funnel** for the tailnet.
2. Run `tailscale funnel --bg 8080`.
3. Set `PUBLIC_APP_URL` in the server's `.env` to the URL that `tailscale funnel status` prints.

</details>

## Demo accounts

Sample data only. The sign-in page also has one-tap **Quick Demo Login** buttons.

| Role | E-mail | Password |
| :--- | :--- | :--- |
| Athlete | `athlete@nutrisync.com` | `Password123!` |
| Coach (admin) | `admin@nutrisync.com` | `Password123!` |

## Documentation

| | Document | Status |
| :--- | :--- | :--- |
| D1 | [System documentation](docs/01-system-documentation/README.md) | In progress: chapters 3 to 7 drafted |
| D2 | [User manual](docs/02-user-manual/README.md) | Draft with screenshots |
| D3 | [OpenAPI description](docs/03-api/openapi.yaml) and [live docs](https://nutrisync-one.vercel.app/api/docs) | Complete |
| D4 | [Research paper (PDF)](docs/04-paper/NutriSync-RAG-IEEE.pdf) | Complete, IEEE format |
| | [Slides (PDF)](docs/05-presentation/NutriSync-Slides.pdf), [project guide](docs/PROJECT_GUIDE.md), [evaluation data](docs/evaluation/README.md) | |

## License and credits

Code: [MIT License](LICENSE), © 2026 Yuri D. Salise. Third-party data and libraries keep their own licenses.

- **USDA FoodData Central, SR Legacy:** public domain.
- **DOST-FNRI:** values of 101 Filipino dishes. The source page of each value is not yet recorded; verify before citing them as official FNRI data.
- **OpenStreetMap** contributors (ODbL) and **Leaflet** (BSD-2-Clause) for maps.
- **all-MiniLM-L6-v2** (Apache-2.0) and Model2Vec, tested in the evaluation but not used in production.
- **AI tools:** Claude and Gemini models helped to write code, tests and documents; see the paper's acknowledgment.
