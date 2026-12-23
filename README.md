# IndustrialShield AI (Repository: `IndustrialGuard-AI`)

> **Naming note:** The GitHub repository is named **`IndustrialGuard-AI`**, while the FastAPI application, Docker service, and database defaults are named **`IndustrialShield AI`**.

IndustrialShield AI extends an industrial safety command-center demonstrator with a trained synthetic-data ML pipeline (`scikit-learn`), time-series screening forecasts, time-weighted exposure indicators, simulated wind-advection plume estimates, SQLAlchemy persistence (SQLite locally, PostgreSQL 16 in Docker/Vercel), JWT sessions, and WebSocket event streaming.

> **Synthetic data only:** All simulator data, ML training samples, worker rosters, and meteorology are synthetic. This application is an advisory demonstrator, not a certified safety system.

---

## Current Repository Layout (Flat Root vs. Expected Runtime Paths)

All 20 tracked files currently sit flat in the repository root. Note the runtime path mismatch before running locally or building the Docker image:

| Role | Actual Location in This Repo (Flat Root) | Path Expected by Code / Config |
|---|---|---|
| Frontend assets | `index.html`, `app.js`, `style.css` | `app.py` mounts `public/static` (`STATIC_DIR = PROJECT_ROOT / "public" / "static"`); `Dockerfile` copies `public/` |
| Alembic migration config | `env.py`, `0001_initial_schema.py`, `0002_simulator_state.py` | `alembic.ini` sets `script_location = migrations`; `Dockerfile` copies `migrations/` |
| Backend modules | `app.py`, `database.py`, `intelligence.py`, `exposure.py`, `community.py`, `workflows.py`, `test_app.py` | Imported directly from repo root |
| Infra & docs | `Dockerfile`, `docker-compose.yml`, `alembic.ini`, `vercel.json`, `requirements.txt`, `ARCHITECTURE.md` | Repo root |

To run `uvicorn app:app`, `alembic upgrade head`, or `docker compose up --build` cleanly, place the frontend files under `public/` (with `app.js` and `style.css` in `public/static/`) and the Alembic files under `migrations/` (`migrations/env.py` and `migrations/versions/0001_initial_schema.py`, `0002_simulator_state.py`) in your local working copy.

---

## Environment Variables

No `.env.example` file is currently committed in this repository. Configure these environment variables directly (or create a local `.env` file, keeping secrets out of git):

| Variable | Required? | Default (Local) | Purpose |
|---|---|---|---|
| `DATABASE_URL` | Required on Vercel | `sqlite:///./industrialshield.db` | SQLAlchemy connection string (`postgresql+psycopg2://...` in Docker/Vercel; SQLite is rejected on Vercel). |
| `REDIS_URL` | Required on Vercel | Unset (in-process fanout) | Redis 7 URL for WebSocket event pub/sub across instances (`redis://redis:6379/0` in Compose). |
| `INDUSTRIALSHIELD_SECRET` | Required on Vercel (`>= 32` chars) | `local-demo-secret-change-me` | HMAC-SHA256 signing secret for 30-minute JWT bearer tokens. |
| `INDUSTRIALSHIELD_DEMO_EMAIL` | Required on Vercel | `admin@industrialshield.demo` | Demo administrator login email. |
| `INDUSTRIALSHIELD_DEMO_PASSWORD` | Required on Vercel (`>= 16` chars) | `ChangeMe-For-Deployment` | Demo administrator password (hashed with PBKDF2-HMAC-SHA256). |
| `INDUSTRIALSHIELD_DEMO` | Optional | `true` | Enables demo mode (`1`, `true`, `yes`). |
| `VERCEL` | Set by Vercel | Unset | When `"1"`, enforces strict env-var validation, `NullPool`, PostgreSQL, and Redis. |
| `POSTGRES_DB` / `POSTGRES_USER` / `POSTGRES_PASSWORD` | Docker Compose only | `industrialshield` | Credentials for the `postgres:16-alpine` container in `docker-compose.yml`. |

---

## Run Locally

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app:app --reload
```

Open `http://127.0.0.1:8000` (after ensuring `public/static/` exists as noted above). Local mode persists readings, alerts, audit events, and simulator state to `industrialshield.db` (SQLite).

### Run with Docker Compose (PostgreSQL 16 + Redis 7)

Set the required environment variables (in shell or local `.env`), ensure `public/` and `migrations/` match the `Dockerfile` copy paths, then:

```bash
docker compose up --build
```

Compose starts PostgreSQL 16, Redis 7, runs `alembic upgrade head`, and launches `uvicorn app:app --host 0.0.0.0 --port 8000`.

### Deploy on Vercel

`vercel.json` configures `app.py` with `maxDuration: 300` and excludes `test_app.py`, `migrations/**`, `outputs/**`, `industrialshield.db`, and `__pycache__/**`.

1. Provision managed PostgreSQL (pooled URL) and TLS Redis.
2. Set `DATABASE_URL`, `REDIS_URL`, `INDUSTRIALSHIELD_SECRET`, `INDUSTRIALSHIELD_DEMO_EMAIL`, and `INDUSTRIALSHIELD_DEMO_PASSWORD` in Vercel.
3. Run `alembic upgrade head` against the production `DATABASE_URL` before first deploy.
4. Deploy with `vercel` (Preview) or `vercel --prod` (Production).

---

## Reproduce the Hazard Demo

1. Sign in and run **Normal operations**.
2. Run **Gas leak simulation · chemical**.
3. Verify the chemical facility triggers a deterministic **CRITICAL** assessment, Isolation Forest anomaly, model explanation, and open critical alert.
4. Query the IndustrialShield Assistant (`POST /api/assistant`) for grounded readings, model output, and recommendation workflow results.
5. Inspect **Community intelligence** (simulated wind advection / modelled dispersion polygons).
6. Acknowledge the alert, record an intervention, and export `GET /api/alerts/{id}/report` or `GET /api/reports/daily.csv`.

---

## ML, Forecasting, and Local Workflows

- **`intelligence.py`:** Generates a reproducible synthetic dataset spanning normal operations and labelled heat, particulate, gas, ventilation/oxygen, and mixed events. Isolation Forest fits on normal training samples only; Random Forest predicts rule-derived severity classes. Deterministic threshold rules remain authoritative and ML cannot suppress alerts.
- **`workflows.py`:** Defines grounded local hazard-analysis, recommendation, and incident-summary workflows using deterministic playbooks. No external AgentFoundry connector or credentials are configured (see `ARCHITECTURE.md`).
- **`exposure.py` & `community.py`:** Estimates rolling time-weighted exposure (`GET /api/exposures?window_minutes=480`, 5 minutes/sample assumption) and simple synthetic wind-advection polygons.

---

## Verification

```bash
python3 -m py_compile app.py database.py intelligence.py exposure.py community.py workflows.py test_app.py
node --check app.js
python3 -m unittest -v test_app
```

`test_app.py` contains 5 unit/integration tests covering ML training/evaluation, forecasting, exposure aggregation, plume geometry, and the leak → alert → assistant → acknowledgement/intervention → incident report flow using a temporary SQLite database.

---

## API Reference

Interactive OpenAPI docs are served at `/docs`.

- `POST /api/auth/login`, `GET /api/me`, `GET /api/overview`
- `POST /api/ingest`, `GET /api/sensors`, `POST /api/simulator/{scenario}`
- `GET /api/model/metrics`, `GET /api/workflows`, `GET /api/alerts`
- `POST /api/alerts/{id}/acknowledge`, `/interventions`, `/resolve`
- `GET /api/alerts/{id}/report`, `GET /api/exposures`
- `GET /api/community`, `POST /api/assistant`, `GET /api/reports/daily.csv`
- `WS /ws/stream`

---

## Limitations

- Users, facility metadata, and worker roster are synthetic in-memory records; readings, alerts, audit events, and simulator state are persisted.
- In-process reading history cache holds up to the latest 10,000 samples; no automated retention/archival policy exists.
- Community plume polygons and exposure estimates are illustrative only and must not be used for emergency or medical decisions.
