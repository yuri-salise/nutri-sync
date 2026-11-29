# NutriSync project guide

A plain-language explanation of how the whole project works, for someone who has to understand it, explain it or defend it. Every fact here comes from the code or from a command that was run; the file named in each section is where to look.

**Live app:** https://nutrisync-one.vercel.app

## 1. The project in one minute

NutriSync is a web app for people who train. It does three things:

1. **Log training:** strength workouts, and runs, walks, rides and hikes recorded with GPS.
2. **Estimate meals:** type a meal, or add a photo, and get calories, protein, carbohydrates and fat.
3. **Connect the two:** calories burned in training are added to that day's food target.

The main idea: **the app never invents a nutrition number.** It finds the food in published tables (DOST-FNRI for Filipino dishes, USDA for the rest) and does arithmetic on that row. This is the "retrieval" in the project's name.

| Fact | Value |
| :--- | :--- |
| Foods in the knowledge base | 7,894 (101 Filipino dishes and 7,793 USDA foods) |
| API operations | 43 |
| Database tables / migrations | 14 / 6 |
| Automated tests | 51 backend, 32 frontend, 16 browser |
| Backend line coverage | 79% |
| Roles | Athlete and Coach (`admin` in the code) |

## 2. The big picture

```mermaid
flowchart LR
    user["Browser<br/>phone or computer"]
    subgraph vercel["Vercel project (Singapore)"]
        web["Frontend<br/>React"]
        api["Backend<br/>FastAPI (Python)"]
    end
    db[("Supabase<br/>PostgreSQL 17")]
    vision["Gemini, then Groq<br/>(photo scans only)"]
    user -->|"pages"| web
    user -->|"/api/*"| api
    api -->|"SQL"| db
    api -.->|"photo"| vision
```

- **Frontend:** what you see. Static files; it holds no database password and no AI key.
- **Backend:** the rules. Checks who you are, does the calculations, talks to the database.
- **Database:** the memory. Users, workouts, activities, meals, foods and scan history.

The browser can only reach the backend, and only the backend can reach the database. That is why the secrets stay safe.

## 3. Technology, and why each was chosen

| Part | Technology | Why |
| :--- | :--- | :--- |
| Frontend | React 18, TypeScript, Vite | Fast single-page app; TypeScript catches mistakes before running. |
| Styling | Tailwind CSS 3, Plus Jakarta Sans | One set of colour tokens drives the light and dark themes. |
| Maps | Leaflet with OpenStreetMap | Free, no API key. |
| Backend | Python, FastAPI, Pydantic | Checks every input automatically and writes its own API documentation. |
| Database access | SQLAlchemy (async), Alembic | Safe queries, and versioned database changes. |
| Database | PostgreSQL 17 on Supabase | Relational data with real constraints. |
| Hosting | Vercel | Deploys automatically when `main` changes. |
| Tests | pytest, Vitest, Playwright | One tool for each level: backend, components, whole app. |

## 4. How a meal scan works

Example: **"chicken adobo with 1 cup rice and a boiled egg"**. Code: [`meal_parser.py`](../backend/app/services/meal_parser.py) and [`rag_service.py`](../backend/app/services/rag_service.py).

| Step | What happens | Example |
| :--- | :--- | :--- |
| 1. Split | Cut the sentence at words such as *with*, *and*, *plus*, commas | `chicken adobo`, `1 cup rice`, `a boiled egg` |
| 2. Read amounts | Find the number and unit | `1 cup` |
| 3. Find candidates | Keep only foods that share a word with the item | every food with "rice" |
| 4. Score | **0.8 × word match + 0.2 × embedding similarity** | Cooked White Rice wins |
| 5. Choose a portion | Use the household portion that fits the unit | 1 cup = 158 g |
| 6. Calculate | per-100 g values × grams ÷ 100, then add up | 505 kcal in total |
| 7. Log and confirm | Save the scan for audit; the user checks before saving the meal | |

Small corrections to the word-match part:

- **+0.10** when the first part of the food's name is fully covered ("Apples, raw" beats "Strudel, apple").
- **× 0.85** for a form you did not ask for (powder, juice, peel), and for a dry or raw staple.

What the score means: **0.60 or more** is high confidence, **0.40 to 0.59** is low, and **below 0.40 is "not found"** and adds no calories.

### What is an embedding here?

An embedding turns text into a list of numbers so that similar texts get similar numbers. NutriSync uses a **hash embedding**: a fixed formula that needs no AI model. It counts for only 20% of the score.

Two real AI models were tested and **not adopted**, because the calorie error was higher with both (section 9).

### Is it really RAG?

Say this if asked: *"It is retrieval-grounded. The system retrieves the food row and the numbers come only from that row. In a typical RAG system a language model then writes an answer. Here the 'generation' step is arithmetic, so there is nothing to hallucinate."*

### Photo scans

The browser shrinks the photo to 1024 px. The backend asks **Gemini**, then **Groq** if Gemini fails, to name the foods and guess the grams. That text then goes through the same seven steps, so the nutrition numbers still come from the tables. Photo accuracy has **not been measured**.

## 5. How training changes the food target

Code: [`activity_calories.py`](../backend/app/services/activity_calories.py) and [`activity_sync_service.py`](../backend/app/services/activity_sync_service.py).

| Activity | Calories burned (estimate) |
| :--- | :--- |
| Strength workout | 6.0 × weight (kg) × hours |
| Run | 1.036 × weight × km (× 1.15 on trails) |
| Walk | 0.53 × weight × km |
| Ride | MET by speed (6.8 to 12.0) × weight × hours |
| Hike | 6.0 × weight × hours |
| Climbing | + 0.05 kcal per metre gained (0.02 for rides) |

Then, for that day:

- **Calories:** base goal + calories burned.
- **Carbohydrates:** + 60% of the burned calories, at 4 kcal per gram.
- **Fat:** + 15% of the burned calories, at 9 kcal per gram.
- **Protein:** + 20 g if there was a strength workout.

A "day" is midnight to midnight where the user is: the browser sends its time zone. Heart rate is not used, so these are estimates.

## 6. How GPS recording works

Code: [`gps.ts`](../frontend/src/utils/gps.ts).

Phone GPS jumps around, so each point is checked before it counts:

- Points with accuracy worse than **35 m** are ignored.
- Movement under **3 m** (or within the GPS error) is ignored, so standing still adds nothing.
- Jumps faster than **12 m/s** (about 43 km/h) are ignored as GPS errors.
- Distance between points uses the **haversine** formula, which follows the Earth's curve.
- Altitude must change by a minimum amount before it counts as a climb.

**Privacy:** other people never see the first and last **200 m** of a route, so it does not reveal a home. Private activities are visible only to their owner and to coaches.

## 7. Security

| Topic | How it works |
| :--- | :--- |
| Passwords | Hashed with bcrypt. The real password is never stored. |
| Sign-in | A signed token (JWT) that lasts 60 minutes. |
| Password guessing | 5 sign-in attempts per minute per email, counted in the database. |
| Roles | Checked by the server on every request, not only hidden in the menu. New accounts are always athletes. |
| Data separation | Each endpoint checks that the record belongs to the user. |
| Supabase's public API | All access to the tables is removed (`deploy/supabase/harden.sql`). |
| Secrets | Kept in environment variables, never in the code. |

**Be honest about these limits:**

- Row-level security policies exist, but the app's own database login bypasses them, so the endpoint checks do the work.
- The demo passwords are public, **including the coach account**.
- The sign-in token is kept in the browser's `localStorage`.
- There is no password reset.

## 8. The database

The 14 tables, in five groups:

| Group | Tables |
| :--- | :--- |
| Users and sign-in | `users`, `login_attempts` |
| Workouts | `workout_sessions`, `workout_sets`, `exercises`, `workout_routines`, `workout_routine_exercises` |
| Activities | `run_activities` |
| Nutrition | `nutrition_knowledge_items`, `nutrition_logs`, `rag_scan_logs` |
| Community | `feed_posts`, `kudos`, `feed_comments` |

`rag_scan_logs` is the audit trail: every scan keeps its input, the foods found, the score, the time taken and the matcher version. The full diagram and every column are in [generated/erd.md](01-system-documentation/generated/erd.md) and [generated/data-dictionary.md](01-system-documentation/generated/data-dictionary.md).

## 9. Testing and results

The scanner was tested on 93 written meals in three sets.

| Set | Meals | Right food (any variant) | Calorie error |
| :--- | :---: | :---: | :---: |
| Tuned | 28 | 89.1% | 7.8% |
| Held-out | 32 | 87.5% | 13.8% |
| Third | 33 | 88.7% | 8.6% |

Which embedding is best? Calorie error (lower is better):

| Choice | Tuned | Held-out | Third |
| :--- | :---: | :---: | :---: |
| Words only | 10.8% | 14.9% | 8.8% |
| **Hash embedding (used)** | **7.8%** | **13.8%** | **8.6%** |
| MiniLM (neural) | 16.8% | 16.6% | 10.2% |
| Model2Vec (static) | 17.3% | 14.5% | 10.7% |

**What these numbers do not prove:** the reference calories come from the same tables and no meal was weighed. They show that the scanner reads and matches meals consistently, not that it equals what was really eaten. All three sets also influenced the design.

**Speed:** in five logged production scans, a cold server took 2.0 to 3.1 s (it builds the food index first) and a warm one 30 to 249 ms.

**Not done:** no usability study (SUS or ISO/IEC 25010), no weighed meals, no load test.

## 10. From code to the live app

1. Work on a branch and open a pull request.
2. GitHub Actions runs the linters, all the tests and a full Docker Compose stack for the browser tests.
3. Vercel builds a preview of the branch.
4. Merging to `main` deploys to production.

Database changes are applied by hand with `alembic upgrade head`; see [`deploy/VERCEL_SUPABASE.md`](../deploy/VERCEL_SUPABASE.md). The app also runs on one computer with `docker compose up -d`.

## 11. Where things are

| Looking for | Open |
| :--- | :--- |
| Meal matching | `backend/app/services/meal_parser.py` |
| Photo analysis | `backend/app/services/vision_service.py` |
| API endpoints | `backend/app/api/v1/` |
| Sign-in and roles | `backend/app/api/v1/auth.py`, `backend/app/core/security.py` |
| Database tables | `backend/app/db/` |
| Screens | `frontend/src/pages/` |
| Colours and themes | `frontend/src/index.css` |
| Scanner evaluation | `backend/app/scripts/evaluate_scanner.py` |
| Paper and slides | `docs/04-paper/`, `docs/05-presentation/` |

## 12. Questions you may be asked

**Why not just ask ChatGPT for the calories?**
A language model can give a different number each time and cannot show its source. Here every number traces to a table row.

**Why not use the neural model?**
It was measured. Calorie error was higher on all three sets, and it was about twice as slow.

**Why do you have pgvector if you do not search with it?**
The column stores an embedding per food, but matching runs in Python because word matching does most of the work. It is a possible next step.

**What happens when a food is not in the tables?**
It is marked "not found" and adds no calories. The user can add it by hand.

**How accurate is it in real life?**
Not measured yet. A weighed-meal procedure is ready in `docs/evaluation/README.md`.

**Where do the Filipino values come from?**
They were entered from FNRI values. The repository does not record the table and page for each one; this is a known limitation.

**What would you do next?**
Weigh real meals, run a usability study, document the FNRI sources, and make row-level security effective.
