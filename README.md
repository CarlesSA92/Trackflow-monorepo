# Trackflow - AI Engineering Company Project 

## Purpose

This repository is a real company scenario (TrackFlow), building deliverables that map to course milestones (Web, Programming, Backend, Telemetry, RAG, Agents, Workflows, Real-time).

---

## Current status

The repository currently provides the following implementations so far:

| Deliverable | Location | Status |
|---|---|---|
| **Shared domain logic** (types, collections, search, transformations, validations, auth) | `src/` (`@trackflow/core`) | ✅ Complete |
| **Backoffice** (Next.js 16 + React 19 + Tailwind v4) | `uis/backoffice/` | ✅ Complete |
| **Corporate website** (Next.js 16 + React 19 + Tailwind v4) | `uis/website/` | ✅ Complete |
| **Talent Pipeline Tracker** (Next.js 16 + React 19 + Tailwind v4) | `uis/talent-pipeline-tracker/` | ✅ Complete |
| **Skills** — Carrier Selection Optimizer, Returns Triage Assistant | `skills/` | ✅ Complete |
| **Architecture proposal** (Hexagonal + FastAPI) | `docs/ARCHITECTURE_PROPOSAL.md` | ✅ Complete |
| **Incident Analyzer API** — FastAPI backend for CSV incident analysis | `services/api/` | ✅ Complete |

---
## Photos of the project
Website:
<p align="center">
<img width="450" alt="image of the website" src="https://github.com/user-attachments/assets/3d888849-1ea8-49b5-aaf9-52e146b4afbf" />
</p>
Backoffice:
<p align="center">
<img width="450" alt="image of the backoffice dashboard" src="https://github.com/user-attachments/assets/d84e93e3-b640-47e8-ae46-559b353eb058" />
</p>
Talent Pipeline Tracker:
<p align="center">
<img width="450" alt="image of the talent pipeland tracker" src="https://github.com/user-attachments/assets/60cdfa9d-8632-410a-a045-4ec590c6f191" />
</p>
---

## Repository structure

```text
ai-engineering-company-project-monorepo/
├── README.md
├── README.es.md
├── CONTEXT.md
├── AGENTS.md
├── company-choice.md
├── package.json              # npm workspaces root (monorepo)
├── docker-compose.yml        # Full local development environment
├── agents/                   # Agent patterns/templates and tools docs
├── audit/                    # Lighthouse and performance reports
├── data/                     # Raw data, pipelines, eval, databases and storage
├── docs/                     # Project and architecture documentation
├── infra/                    # Docker, Terraform, deployment configs
├── internal/                 # CLIs, packaged migration scripts, internal utilities
├── mcps/                     # Model Context Protocol (MCP) Servers
├── media/                    # Images and shared visual assets
├── packages/
│   ├── shared/               # Shared package (@repo/shared-types)
│   └── shared-py/            # Shared Python enums and validators
├── scripts/                  # Script conventions/documentation
├── services/
│   ├── api/                  # FastAPI backend and business routes
│   └── support_agent/        # LangGraph RAG support agent
├── shared/                   # Shared assets/conventions at repo level
├── skills/                   # Reusable agent skills
├── src/                      # @trackflow/core — shared TS logic used by all UIs
├── tests/                    # Cross-service and pipeline tests
├── uis/
│   ├── backoffice/           # Next.js 16 app (port 3001)
│   ├── website/              # Next.js 16 app (port 3000)
│   └── talent-pipeline-tracker/  # Next.js 16 app (port 3002)
└── workflows/                # Automation/orchestration documentation
```

### npm workspaces monorepo

The root `package.json` defines workspaces:

```
["src", "packages/shared", "uis/website", "uis/backoffice", "uis/talent-pipeline-tracker"]
```

All UIs share logic from `src/` via the `@trackflow/core` package (barrel exports from `src/index.ts`), using path aliases (`@trackflow/core` → `../../src`) and Next.js `transpilePackages`. No code duplication.

---

## Running the project (monorepo)

This monorepo uses **npm workspaces**. All Next.js UIs share domain logic from `src/` (`@trackflow/core`).  
Each service runs on a different port so they can coexist locally or in Codespaces.

### Prerequisites

- Node.js 20+ and npm
- Python 3.10+ and `uv`
- Docker and Docker Compose for the full environment

```bash
# From the repository root, install all workspace dependencies once
npm install
```

### 🐳 Full environment with Docker Compose

The Compose file starts the website, backoffice, Talent Pipeline, FastAPI, Redis, Celery worker, Flower, and Qdrant.
Create `.env` if it does not exist, then run:

```bash
cp .env.example .env   # if you don't already have a .env file
docker compose up --build
```

Press `Ctrl+C` to stop it; add `-d` to run it in the background.

| Service | URL |
|---|---|
| Website | `http://localhost:3000` |
| Backoffice | `http://localhost:3001` |
| Talent Pipeline | `http://localhost:3002` |
| FastAPI | `http://localhost:8000` |
| Flower | `http://localhost:5555` |
| Qdrant | `http://localhost:6333/dashboard` |

Stop containers with `docker compose down`.

### 🖥️ FastAPI Backend (port 8000)

```bash
cd services/api
uv sync                    # install Python deps
uv run seed                # optional: populate sample suppliers
uv run uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

### Asynchronous tasks (Celery + Redis)

Docker Compose starts Redis, the worker, and Flower together with the API:

```bash
docker compose up --build api redis worker flower
```

The worker is separate from FastAPI and publishes events to Flower. Start it manually with:

```bash
celery -A services.celery_app worker --loglevel=INFO -E
```

Stop it with `Ctrl+C`, or run `docker compose stop worker`. Flower is available at `http://localhost:5555`.

Flower persists its history in `data/flower/flower.db`.

`POST /reporting/pipeline-runs` returns a `task_id` immediately. Query its status with `GET /tasks/{task_id}`.

API endpoints:

| Endpoint | Auth | Description |
|---|---|---|
| `GET  /api/health` | No | Health check |
| `POST /auth/login` | No | Login (email + password → JWT) |
| `POST /users` | No | Register new user |
| `GET  /auth/me` | JWT | Current user info |
| `GET  /profiles/me` | JWT | Current user profile |
| `PUT  /profiles/me` | JWT | Update profile |
| `POST /api/incidents/analyze` | JWT | Upload CSV for analysis |
| `GET  /api/incidents/results/export` | JWT | Export last analysis as CSV |
| `GET  /suppliers` | JWT | List suppliers |
| `POST /suppliers` | JWT | Create supplier |
| `POST /reporting/pipeline-runs` | No | Start the weekly reporting pipeline asynchronously |
| `GET  /tasks/{task_id}` | No | Query an asynchronous task result |
| `GET  /reporting/weekly-warehouse-client-performance` | JWT | Weekly warehouse/client KPIs |
| `GET  /reporting/weekly-warehouse-client-performance/summary` | JWT | Reporting summary |
| `GET  /reporting/weekly-warehouse-client-performance/export` | JWT | Export reporting data |

### 🌐 Corporate Website (Next.js — port 3000)

```bash
cd uis/website
npm run dev
```

| Route | Description |
|---|---|
| `/` | Main landing page |
| `/application` | Request form |

### 📊 Backoffice (Next.js — port 3001)

```bash
cd uis/backoffice
npm run dev
```

The backoffice uses **Next.js rewrites** (`next.config.ts`) to proxy API calls to the FastAPI backend so all requests stay same-origin from the browser:

```
/api/*       → http://localhost:8000/* (strips /api prefix)
/auth/*      → http://localhost:8000/auth/*
/users/*     → http://localhost:8000/users/*
/profiles/*  → http://localhost:8000/profiles/*
```

> 💡 The frontend uses `API_BASE = "/api"` in `lib/constants.ts`, so all fetch calls (e.g. `fetch("/api/suppliers")`) are proxied to the backend without the `/api` prefix.

| Route | Auth | Description |
|---|---|---|
| `/login` | No | Login form |
| `/register` | No | Registration form |
| `/` | JWT | Dashboard with inventory, shipments & carriers |
| `/suppliers` | JWT | Supplier directory CRUD |
| `/incidents` | JWT | CSV incident analyzer |
| `/account/profile` | JWT | User profile settings |

### 🎯 Talent Pipeline Tracker (Next.js — port 3002)

```bash
cd uis/talent-pipeline-tracker
npm run dev
```

Uses a built-in Next.js Route Handler proxy (`/api/auth-proxy/*`) to avoid CORS between ports.

| Route | Auth | Description |
|---|---|---|
| `/login` | No | Login form |
| `/register` | No | Registration form |
| `/` | JWT | Candidate list |
| `/candidates/[id]` | JWT | Candidate detail |
| `/account/profile` | JWT | User profile |

---

## Key conventions

- **Zero duplication**: All shared logic lives in `src/` (`@trackflow/core`). UIs import from there, never copy code.
- **npm workspaces**: Root `npm install` installs deps for all workspaces at once.
- **Path aliases**: Each UI has `@trackflow/core` → `../../src` in `tsconfig.json`.
- **transpilePackages**: Each `next.config.ts` includes `transpilePackages: ["@trackflow/core"]` for server-side bundling.

---


