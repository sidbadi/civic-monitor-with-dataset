# Social Media Civic Monitoring Platform

Enterprise-grade platform for authorized analysts to monitor publicly available social media discussions related to Cyberabad Police, traffic management, road safety, accidents, waterlogging, and other civic issues.

## Architecture Overview

```
civic-monitor/
├── frontend/          # React + TypeScript + Vite
├── backend/           # FastAPI + Python
├── database/          # PostgreSQL migrations & seeds
├── docker/            # Docker configs (Nginx, Postgres)
├── docs/              # Documentation
├── scripts/           # Utility scripts
└── tests/             # E2E tests
```

## Quick Start

### Prerequisites
- Docker & Docker Compose v2+ (Option A)
- PostgreSQL 16, Redis, Python 3.11+, Node.js 20+ (Option B — local dev)

### Option A — Docker (recommended)

```bash
cp .env.example .env
docker compose -f docker/docker-compose.dev.yml up --build
```

- Frontend: http://localhost:5173
- Backend API: http://localhost:8000
- API Docs: http://localhost:8000/docs
- PgAdmin: http://localhost:5050

### Option B — Local Dev (no Docker)

⚠️ **Use `.env.local.example`, not `.env.example`.** The default `.env.example`
points the database and Redis to Docker service names (`postgres`, `redis`)
which do not resolve outside Docker — this is the #1 cause of
"frontend can't reach backend" errors when running without Docker.

```bash
cp .env.local.example .env
# Edit .env: set POSTGRES_PASSWORD to match your local PostgreSQL install

cd frontend && cp .env.example .env.local && cd ..
```

Then in three separate terminals:

```bash
# Terminal 1 — Backend
cd backend
python -m venv .venv
.venv\Scripts\activate          # Windows — use: source .venv/bin/activate on Mac/Linux
pip install torch==2.3.0 --index-url https://download.pytorch.org/whl/cpu
pip install -r requirements.txt
python -m spacy download en_core_web_sm
alembic upgrade head
python scripts/seed.py
uvicorn app.main:app --reload --port 8000
```

```bash
# Terminal 2 — Celery worker
cd backend && .venv\Scripts\activate
celery -A app.core.celery_app worker --loglevel=info --pool=solo
```

```bash
# Terminal 3 — Frontend
cd frontend
npm install
npm run dev
```

### Production

```bash
cp .env.example .env.prod
# Edit .env.prod with production values
docker compose -f docker/docker-compose.prod.yml up --build -d
```

## Default Credentials (Development)

| Role    | Email                  | Password     |
|---------|------------------------|--------------|
| Admin   | admin@civic.gov.in     | Admin@1234   |
| Analyst | analyst@civic.gov.in   | Analyst@1234 |
| Viewer  | viewer@civic.gov.in    | Viewer@1234  |

## Tech Stack

| Layer          | Technology                              |
|----------------|-----------------------------------------|
| Frontend       | React 18, TypeScript, Vite, Material UI |
| State          | React Query, Zustand                    |
| Maps           | Leaflet                                 |
| Charts         | Recharts, Chart.js                      |
| Backend        | FastAPI, Python 3.11                    |
| ORM            | SQLAlchemy 2, Alembic                   |
| Database       | PostgreSQL 16                           |
| Cache/Queue    | Redis, Celery                           |
| AI             | HuggingFace, spaCy, Sentence Transformers|
| Auth           | JWT, bcrypt, RBAC                       |
| Deployment     | Docker, Nginx                           |

## Roles & Permissions

| Feature              | Admin | Analyst | Viewer |
|----------------------|-------|---------|--------|
| User Management      | ✓     | ✗       | ✗      |
| System Logs          | ✓     | ✗       | ✗      |
| Settings             | ✓     | ✗       | ✗      |
| Search               | ✓     | ✓       | ✗      |
| Analytics            | ✓     | ✓       | ✓      |
| Reports Export       | ✓     | ✓       | ✗      |
| Alert Management     | ✓     | ✓       | ✗      |

## API Documentation

Interactive Swagger UI available at `/docs` when the backend is running.

## Development Guide

See [docs/DEVELOPER.md](docs/DEVELOPER.md) for detailed setup instructions.
