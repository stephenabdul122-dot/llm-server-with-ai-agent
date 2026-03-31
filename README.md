# llm-server

A monorepo for a full-stack LLM application with a FastAPI backend and a Next.js frontend.

This repository includes:
- `backend/` — FastAPI service with chat, retrieval, storage, and tool integration.
- `frontend/` — Next.js 14 UI using React, Tailwind, PWA support, and SSE chat streaming.
- `docker-compose.yml` — local development stack with PostgreSQL, Redis, API, optional interpreter, and pgAdmin.
- `docs/` — project documentation and tool references.

---

## Features

- FastAPI backend serving REST APIs and static portal content
- Authentication middleware with protected API routes
- Chat, agent, retrieval, and storage routers
- CSV-powered chat endpoints and document retrieval support
- Multi-provider LLM support via environment configuration:
  - OpenAI
  - Azure OpenAI
  - Anthropic
  - Groq
  - Ollama
- Vector and database integrations via Postgres, Redis, Pinecone and SQLAlchemy
- Built-in support for MinIO / S3-style storage
- Frontend dashboard powered by Next.js, React, and modern web tooling

---

## Architecture

### Backend

The backend lives in `backend/` and is started by `backend/main.py`.
- Entry point: `backend/src/api.py`
- Routers: `user`, `tool`, `chat`, `retrieval`, `index`, `storage`, `status`
- Auth middleware applied to `/api/v1` routes
- Static portal served from backend if `APP_PORTAL_ENABLED=true`

### Frontend

The frontend lives in `frontend/`.
- Next.js 14 application
- Uses Tailwind CSS, React Markdown, and SSE streaming support
- Local dev command: `npm run dev`

### Services

`docker-compose.yml` defines:
- `postgres` — PostgreSQL + pgvector
- `redis` — Redis Stack
- `api` — backend service
- `interpreter` — optional code interpreter / Jupyter + uvicorn service
- `pgadmin` — optional database administration UI

---

## Quick Start

### 1. Docker Compose (recommended)

From the repository root:

```bash
cd d:/Repository/llm-server
docker compose up --build
```

The API will be available at `http://localhost:8000`.

If the frontend is built and served by the backend portal, enable it with `APP_PORTAL_ENABLED=true` in `backend/.env`.

### 2. Backend local development

```bash
cd d:/Repository/llm-server/backend
python -m venv .venv
.\.venv\Scripts\activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Copy the example env file and configure values:

```bash
copy .example.env .env
```

Start the backend:

```bash
python main.py
```

The backend listens on `http://0.0.0.0:8000`.

### 3. Frontend local development

```bash
cd d:/Repository/llm-server/frontend
npm install
npm run dev
```

Open `http://localhost:3000` in your browser.

---

## Environment Variables

The backend reads configuration from `backend/.env`. Copy the example file and set values for:

- `APP_ENV`, `APP_SECRET`, `APP_WORKERS`
- `DATABASE_URL`, `POSTGRES_URL`, `REDIS_URL`
- `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `AZURE_OPENAI_API_KEY`, `GROQ_API_KEY`, `OLLAMA_BASE_URL`
- `PINECONE_API_KEY`, `PINECONE_ENV`, `PINECONE_INDEX`
- `MINIO_HOST`, `BUCKET`, `S3_REGION`, `ACCESS_KEY_ID`, `ACCESS_SECRET_KEY`

The example environment template is at `backend/.example.env`.

---

## Local Development Notes

- Use `docker compose up --build` to start the development stack quickly.
- Use `backend/main.py` when running the backend outside Docker.
- Use `frontend/README.md` for frontend-specific instructions and Next.js details.
- API docs are available at `http://localhost:8000/docs` when the backend is running.

---

## Project Structure

- `backend/` — Python API, models, routes, services, database migrations, tests
- `frontend/` — Next.js application and UI components
- `docker-compose.yml` — local service orchestration
- `docs/` — documentation and tool references
- `examples/` — example integrations and usage patterns
- `clients/` — client examples (language/platform-specific)

---

## Notes

- The current repository includes an empty root README; this file has been generated to document the monorepo.
- If you need to customize Docker behavior, inspect `docker-compose.yml` and `backend/.example.env`.

---

## Helpful Commands

```bash
# Start stack
docker compose up --build

# Backend install & run
cd backend
python -m pip install -r requirements.txt
python main.py

# Frontend install & run
cd frontend
npm install
npm run dev
```
