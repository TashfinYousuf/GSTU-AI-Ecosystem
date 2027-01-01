# GSTU AI Ecosystem

**Academic Intelligence & Learning Assistant**

A FastAPI-based academic AI backend for GSTU-oriented study, faculty, document, knowledge and agentic learning workflows. The current API source mounts academic, account, admin, auth, billing, chat, department, documents, faculty, knowledge, logger, mentor, powerups, scholar, study and tools routers.

## Architecture & stack
- Python, FastAPI, Uvicorn, Pydantic
- SQLAlchemy 2, PostgreSQL drivers, Supabase SDK
- Gemini/Groq providers; LangChain/LangGraph
- Chroma and Pinecone vector adapters; Tavily search; PyPDF processing
- SlowAPI rate limiting; JWT utilities

## Quick start
```bash
python -m pip install -r backend/requirements.txt
cd backend
uvicorn app.main:app --reload
```

## Tests
```bash
cd backend
python -m pytest
```

## API surface
Health: `/health`, `/api/v1/health`. Router prefixes are defined in `backend/app/main.py` under `/api/v1`: academic, account, admin, auth, billing, chat, department, documents, faculty, knowledge, logger, mentor, powerups, scholar, study and tools. See the OpenAPI document at `/docs` when running locally.

## Data & migrations
SQLAlchemy models/session and Supabase integration are present. Alembic history is under `backend/alembic`. Confirm environment configuration and review migration SQL before applying to any shared database. Never run local setup against production.

## Security notes
- `/uploads` is mounted as static content in the current app; review authorization and remove private/user uploads from public exposure.
- CORS includes a broad Vercel preview regex with credentials; restrict production origins.
- Root `requirements.txt` differs from `backend/requirements.txt`; the latter is the backend runtime dependency manifest.
- Remove sample personal/licensed assets from the repository and Git history where applicable.
- Verify JWT validation, role authorization, workspace isolation and rate limits before external exposure.

## Documentation
- [Documentation index](docs/README.md)
- [Architecture, dependencies, API, database, tests and deployment notes](docs/ENGINEERING_AND_OPERATIONS.md)

## Status
This README describes the inspected source tree. It does not certify production readiness, deployment, data protection or availability of external AI providers. Record verified deployment state separately.
