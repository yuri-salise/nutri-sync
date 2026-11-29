# Chapter 4 (draft): System design

Everything here was checked against the code on 2026-11-29. Diagram sources are in [`docs/diagrams/`](../diagrams/).

## 4.1 Architecture

```mermaid
flowchart LR
    user["Browser (phone or desktop)"]
    subgraph vercel["Vercel project (Singapore)"]
        web["frontend service<br/>React SPA (static)"]
        api["backend service<br/>FastAPI as a Python function"]
    end
    db[("Supabase<br/>PostgreSQL 17 + pgvector")]
    vision["Gemini, then Groq<br/>(photo scans only)"]
    user -->|"HTTPS /"| web
    user -->|"HTTPS /api/*"| api
    api -->|"SQL, transaction pooler"| db
    api -.->|"meal photo"| vision
```

*Figure 4.1. Production architecture and deployment.* Vercel builds one project with two services from `vercel.json`: the static frontend, and the FastAPI backend as a Python function that receives every `/api/*` request. Supabase hosts the database. The same code also runs self-hosted: `docker compose up -d` starts Caddy, Nginx (frontend), FastAPI and PostgreSQL, and Tailscale Funnel gives public HTTPS.

The browser talks only to the REST API; it never reaches the database and never holds model files or service keys (requirements F1, T2).

## 4.2 Database design

- PostgreSQL 17 with the `pgvector` extension; 14 tables, created by Alembic migrations `001` to `006` in `backend/alembic/versions/`.
- The ER diagram is generated from the models: [generated/erd.md](generated/erd.md). The full data dictionary (every column, type, key and constraint) is [generated/data-dictionary.md](generated/data-dictionary.md).
- Main groups: users; workouts (`workout_sessions`, `workout_sets`, `exercises`, `workout_routines`, `workout_routine_exercises`); GPS activities (`run_activities`); nutrition (`nutrition_knowledge_items`, `nutrition_logs`, `rag_scan_logs`); social (`feed_posts`, `kudos`, `feed_comments`); login rate limit (`login_attempts`).
- `nutrition_knowledge_items` holds the food tables (101 FNRI and 7,793 USDA rows) with per-100 g macros, a default serving, all household portions in `portions`, and a 384-dimension `embedding` column.
- Data persists in Supabase, or in the Docker volume `db-data` when self-hosted (requirement DP6).

## 4.3 API design summary

- Base path `/api/v1`; JSON only; resources are plural nouns; standard methods and status codes (201 for create, 204 for delete, 400 for invalid input, 401, 403, 404, 409, 422, 429, 503).
- Lists return `{ "data": [...], "meta": { "page", "limit", "total", "total_pages" } }`.
- Errors always use `{ "error": { "code", "message", "details": [...] } }`.
- Live interactive documentation at `/api/docs`; machine-readable [openapi.yaml](../03-api/openapi.yaml) (43 operations); list in [generated/endpoints.md](generated/endpoints.md).

## 4.4 Security design

```mermaid
sequenceDiagram
    actor U as User
    participant S as React SPA
    participant A as API (FastAPI)
    participant D as PostgreSQL

    U->>S: Enter email and password
    S->>A: POST /api/v1/auth/login
    A->>D: Count attempts in login_attempts (5 per minute per email)
    alt too many attempts
        A-->>S: 429 + Retry-After
        S-->>U: Show error message
    else allowed
        A->>D: SELECT user by email
        D-->>A: user row (bcrypt hash)
        A->>A: bcrypt.checkpw(password, hash)
        alt wrong email or password
            A-->>S: 401 INVALID_CREDENTIALS
            S-->>U: Show error message
        else correct
            A-->>S: 200 access_token and refresh_token (JWT, role claim)
            S->>S: Keep token, send "Authorization: Bearer ..." on later calls
            S->>A: GET /api/v1/auth/me
            A-->>S: profile and role
            S-->>U: Dashboard (menu depends on role)
        end
    end
    Note over A,D: Every protected route checks the JWT and the role on the server<br/>and filters data by the signed-in user in its own queries.
```

*Figure 4.2. Login sequence.* Source: [auth_login_sequence.mmd](../diagrams/auth_login_sequence.mmd).

| Topic | Design |
| :--- | :--- |
| Passwords | bcrypt with a per-password salt; never logged or returned. |
| Tokens | JWT (HS256) signed with `SECRET_KEY`; access token valid 60 minutes, refresh token 7 days, each with a `role` claim. There is no refresh endpoint yet, so users sign in again after 60 minutes. |
| Roles | `athlete` and `admin` (shown as "Coach" in the UI). Registration ignores a requested `admin` role (test `test_register_cannot_self_assign_admin`). |
| Authorization | Each protected endpoint checks the token and the role on the server and filters data by the signed-in user. The coach can review scan logs and, through the API only, verify PRs; athletes cannot. An activity is visible to its owner, to coaches, and to others only when it is public; other people's routes lose their first and last 200 m. |
| Login rate limit | 5 attempts per minute per email; the 6th gets `429` with `Retry-After`. Attempts are stored in the `login_attempts` table, so every API instance shares one count. **Limit:** not per IP. |
| CORS | Only the origin in `FRONTEND_ORIGIN` (set from the public URL). |
| Secrets | `.env` is git-ignored; the server keeps one secrets file outside the repository, copied at deploy time. |
| Row-level security | Policies were written in migrations `002` and `003`, and `deploy/supabase/harden.sql` enables RLS on every table and removes all table access from Supabase's public API roles, so the tables cannot be read through its Data API. The policies **do not filter the application's own queries**: it connects as a role that bypasses them. Protection there comes from the per-endpoint checks above. Making the policies effective needs a separate application role, and several single-item endpoints would also have to set the user context (`set_rls_context`); this is a known gap. |
| Logging | One line per request (method, path, status, duration, client IP). No request bodies, passwords or tokens. |

## 4.5 Design of the technology integration (meal scanner)

The full flow, including the fallback branch, is in [rag_pipeline_dataflow.mmd](../diagrams/rag_pipeline_dataflow.mmd).

```mermaid
flowchart TD
    A["User types a meal"] --> B["POST /api/v1/rag-nutrition-scans"]
    B --> C["Split into items; read amount and unit"]
    C --> E["Find candidate foods that share a word"]
    E --> F["Score: 0.8 x word match + 0.2 x embedding similarity,<br/>plus head-noun bonus and off-form / dry-staple penalties"]
    F --> H["Pick the matching portion; scale per-100 g macros"]
    H --> K["Log the scan in rag_scan_logs"]
    K --> L["Return estimate flagged machine-generated"]
    L --> M["User confirms, then POST /api/v1/nutrition-logs"]
```

*Figure 4.3. Data flow of the scanner.*

- **What "retrieval-augmented" means here:** the system retrieves the closest rows from the FNRI and USDA tables and computes macros from those rows. No language model writes numbers, so every number traces to a food-table row.
- **Fallback (T3):** if the neural embedding library is not installed (the case on Vercel and in the default Docker image), a deterministic 384-dimension hash embedding is used and `used_fallback` is recorded. Matching itself runs in Python over the knowledge-base rows; the stored `pgvector` column is not used for the search.
- **Confidence:** scores of at least 0.60 are "high", 0.40 to 0.59 "low"; below 0.40 the item is reported as not found, contributes no calories and is listed so the user can add it manually.
- **Traceability (T4):** each scan writes a row to `rag_scan_logs` (user, input, retrieved food IDs, top score, predicted macros, matcher version, latency, fallback flag, timestamp). Coaches can browse these rows.
- **Human confirmation (T6):** the response carries `is_machine_generated` and `requires_human_confirmation`; the UI lets the user edit grams and remove items before saving.
- **Photo input:** `image_base64` in the same request. `vision_service.py` asks Gemini and then Groq (free tiers, keys only on the server) to name each food and estimate grams; that text goes through the same matcher, so all macros still come from the tables. With no key configured the API returns `503` with a clear message, and the screen asks the user to type the meal. Keys are set on the production server; photo analysis has not been evaluated.

## 4.6 UI design

Ten screens, listed in the [traceability chapter](03-requirements-traceability.md). Screenshots of the deployed version are in the [user manual](../02-user-manual/README.md). The wireframes-versus-final comparison is **[PEOPLE]**: no wireframes are stored in the repository.
