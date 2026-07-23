# Research Library — Gen AI Platform

An AI research platform for **geopolymer chemistry**, cement alternatives, fire-resistant coatings, and inorganic polymer binders.

The core product is **Sherlock**, an AI research assistant that answers natural-language questions over a curated corpus (papers, patents, books, conference materials) using RAG. Answers are grounded with citations and personalised to each user’s familiarity, goals, and interests.

## Architecture

npm workspaces monorepo with three services:

| Service | Stack | Port | Role |
|---|---|---|---|
| `frontend` | React 19 · Vite 7 · TypeScript · Tailwind | 5173 | Landing, twin-screen dashboard, admin UI |
| `backend` | Node.js · Express 4 · TypeScript · Sequelize | 3000 | Auth, chat, notes, library, admin API |
| `rag-backend` | Node.js · Express 5 · Voyage AI · Pinecone | 9100 | Embeddings, search, PDF ingest, WebSocket streaming |

**Data stores:** PostgreSQL · Pinecone · AWS S3 · Redis (rate limiting)

```
┌──────────────────────────────────────────────────────────────┐
│            React Frontend  (Vite :5173)                       │
│  Landing · Twin Screen · Source Selector · Writing Pane      │
└──────────────┬───────────────────────────┬───────────────────┘
               │ REST /api/v1/*            │ WebSocket /chat/ws
               ▼                           ▼
┌──────────────────────────┐    ┌──────────────────────────────┐
│  Main Backend  :3000     │───▶│  RAG Backend  :9100          │
│  Auth · Chat · Notes     │    │  Voyage embeddings           │
│  Library · Admin · CMS   │    │  Pinecone search · Claude    │
└────────────┬─────────────┘    └──────────────┬───────────────┘
             ▼                                 ▼
      PostgreSQL (RDS)                  Pinecone + S3
      users, sessions, notes,           vectors + PDFs
      documents, access control
```

> **Critical:** `JWT_SECRET` (and `JWT_ADMIN_SECRET`) must be **identical** in `backend/.env` and `rag-backend/.env`. The main backend issues tokens; the RAG backend verifies them on every search and WebSocket connection.

## Features

- **Sherlock RAG chat** — Claude completions over Voyage AI embeddings + Pinecone retrieval, with live WebSocket streaming
- **Twin-screen workspace** — chat history sidebar, centre composer, modular right panel (Notes / Outline / Library)
- **Source selector** — Library tree, external databases (OpenAlex, JARVIS, Semantic Scholar, DOAJ, …), and web search
- **Copyright-aware retrieval** — open-access full text vs restricted abstract-only, with purchase badges and footnotes
- **Writing Pane** — Tiptap editor with Claude assist and Markdown / plain-text export
- **Onboarding & auth** — role/calibration flow, JWT + refresh cookies, email OTP, reCAPTCHA, password reset
- **Admin console** — users, CMS, audit logs, analytics, helpdesk

## Prerequisites

- Node.js **20+** (see `.nvmrc`)
- Docker & Docker Compose *(recommended)* **or** local PostgreSQL 15+ and Redis 7+
- API keys: Anthropic, Voyage AI, Pinecone, AWS (S3/SES), Google reCAPTCHA

## Quick Start

### 1. Clone and install

```bash
git clone https://github.com/<your-org>/Geopolymer-Research-Library.git
cd Geopolymer-Research-Library
npm install
```

### 2. Configure environment

```bash
cp backend/.env.example backend/.env
cp rag-backend/.env.example rag-backend/.env
cp frontend/.env.example frontend/.env
```

Fill in credentials in each file. Minimum required:

| File | Key variables |
|---|---|
| `backend/.env` | `DB_*`, `JWT_SECRET`, `JWT_REFRESH_SECRET`, `JWT_ADMIN_SECRET`, `RAG_BACKEND_URL`, email/SES |
| `rag-backend/.env` | `ANTHROPIC_API_KEY`, `VOYAGE_API_KEY`, `PINECONE_*`, `JWT_SECRET` *(same as backend)*, `AWS_S3_BUCKET` |
| `frontend/.env` | `VITE_API_URL`, `VITE_WS_URL`, `VITE_RECAPTCHA_SITE_KEY` |

### 3. Run with Docker Compose

```bash
docker compose up
docker compose exec backend npm run db:migrate   # first time only
```

| URL | Service |
|---|---|
| http://localhost:5173 | Frontend |
| http://localhost:3000/api/v1 | Backend API |
| http://localhost:3000/api-docs | Swagger |
| http://localhost:9100 | RAG backend |

### 4. Or run locally (without Docker for apps)

```bash
# Start Postgres + Redis (via compose) or use your own instances
docker compose up postgres redis -d

# Terminals / workspaces
npm run dev --workspace=backend
npm run dev --workspace=rag-backend
npm run dev --workspace=frontend
```

From the backend workspace, run migrations once:

```bash
npm run db:migrate --workspace=backend
```

## Repository layout

```
├── frontend/          # React SPA
├── backend/           # Main API (TypeScript)
├── rag-backend/       # RAG / embeddings / WebSocket
├── scripts/           # Deploy & ops helpers
├── docker-compose.yml
└── package.json       # npm workspaces root
```

Per-service docs:

- [`frontend/README.md`](frontend/README.md)
- [`backend/README.md`](backend/README.md)
- [`scripts/README.md`](scripts/README.md)

## Common scripts

```bash
npm run dev          # start all three apps (workspaces)
npm run build        # frontend + backend production builds
npm test             # frontend + backend + rag-backend
npm run lint
npm run typecheck
npm run format
```

## Tech stack

| Layer | Choices |
|---|---|
| Frontend | React 19, Redux Toolkit / RTK Query, Tailwind CSS v4, Tiptap, GSAP |
| Backend | Express 4, Sequelize, Zod, Winston, Swagger |
| RAG | Anthropic Claude, Voyage AI (`voyage-4`, 2048-d), Pinecone |
| Infra | Docker Compose, AWS RDS / S3 / SES, Redis, Nginx (prod) |

## Production deploy

Incremental deploy to AWS EC2:

```bash
./backend/deploy.sh              # auto-detect changed services
./backend/deploy.sh --frontend
./backend/deploy.sh --backend
./backend/deploy.sh --rag
./backend/deploy.sh --all
```

## Known gotchas

1. **Shared JWT secrets** — `backend` and `rag-backend` must use the same `JWT_SECRET` / `JWT_ADMIN_SECRET`.
2. **Embedding ↔ Pinecone dimensions** — Voyage `voyage-4` expects a **2048-d** index. Index name and `EMBEDDING_DIMENSION` must match the provider.
3. **Admin OTP is always required** — no local bypass for admin login.
4. **Chat persistence** — RAG streams over WebSocket; the frontend then persists messages via the main backend. A failed persist call leaves the reply visible but unsaved.
5. **Calibration fields drive tone** — `geopolymerFamiliarity`, `mainGoal`, `areaOfInterest`, and `location` change Sherlock’s system prompt for every reply.

## Security notes

- Never commit `.env` files (gitignored). Use `.env.example` as the template only.
- Keep API keys and JWT secrets out of PRs and screenshots.
- RAG search and WebSocket endpoints require a valid Sherlock JWT.
