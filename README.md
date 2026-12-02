# AI SOC Analyst

AI SOC Analyst is a reproducible cybersecurity decision-support lab built with FastAPI, SQLite, and a standalone web dashboard. It demonstrates alert prioritization, graph investigation, evidence scoring, response planning, and human approval.

**This project is a simulation.** It does not connect to SIEM, EDR, identity providers, firewalls, or real networks. Every generated observation and response effect is illustrative and confined to the application.

## Features

- Hill Climbing alert-priority queue with candidate-trace output
- Breadth-First Search investigation paths and explored-node trees
- Deterministic evidence profiles and threat classification
- Minimax defensive-action comparison with explicit assumptions
- Human approval/rejection workflow
- Seeded and randomized alert streams
- Server-Sent Events with replay and resync handling
- SQLite persistence and alert history
- Live, in-memory simulated environment

## Run locally

Requirements: Python 3.12 or newer, or Docker.

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

Open `http://127.0.0.1:8000`.

Docker:

```bash
docker build -t ai-soc-analyst .
docker run --rm -p 8000:8000 -e PORT=8000 ai-soc-analyst
```

## Render deployment

The repository includes `render.yaml` and a production container.

1. Push the repository to GitHub.
2. In Render, create a **Blueprint** from the repository.
3. Confirm the `ai-soc-analyst` web service uses the **Free** plan.
4. Deploy, then open the generated Render URL.
5. Use `/healthz` for the service health check and `/readyz` for database readiness.

The free configuration uses ephemeral SQLite storage at `/tmp/ai_soc_analyst.db`. State and alert history reset when the free instance restarts or redeploys.

Set `ALLOWED_ORIGINS` to the public site origin instead of `*` for a restricted deployment. The dashboard and API are served from the same origin, so no cross-origin configuration is required for normal use.

## Workflow

1. **Prioritize:** Hill Climbing searches neighbor queues and moves higher-scoring alerts toward the front.
2. **Investigate:** BFS traverses a scenario-specific graph and records the shortest evidence paths.
3. **Assess:** Evidence nodes add or subtract points, producing confirmed, suspicious, or benign results.
4. **Recommend:** Minimax compares illustrative attacker responses for available defensive actions.
5. **Approve:** An analyst approves or rejects the recommendation. Approval changes only the simulated environment.

## Tests

```bash
cd backend
python -m unittest discover -s tests -v
```

## Scope and limitations

- Scenario observations are deterministic teaching data, not threat intelligence or live telemetry.
- Minimax costs and attacker reactions are hand-authored demonstrations, not calibrated risk models.
- SQLite is suitable for one Render instance. Scale-out or concurrent multi-instance deployments require PostgreSQL.
- There is no user authentication. The control endpoints are intended for isolated demonstrations, not public operational use.
- This prototype is not a SIEM, EDR, incident-response platform, or autonomous response agent.

## Project layout

- `backend/main.py` - FastAPI application and API routes
- `backend/algorithms/` - Hill Climbing, BFS, and Minimax implementations
- `backend/data/` - sample scenarios and investigation graphs
- `backend/engines/` - workflow orchestration and scoring
- `backend/models/` - alert and simulated environment models
- `backend/database.py` - SQLite persistence
- `backend/tests/` - workflow and engine tests
- `frontend/` - dashboard assets
