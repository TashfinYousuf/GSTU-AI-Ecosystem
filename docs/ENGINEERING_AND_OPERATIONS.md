# GSTU AI Ecosystem — Engineering & Operations

## Source map
- `backend/app/main.py`: FastAPI composition, middleware, health routes and router prefixes.
- `backend/app/api/`: academic, account, admin, auth, billing, chat, department, documents, faculty, knowledge, logger, mentor, powerups, scholar, study and tools endpoints.
- `backend/app/core/`: database, models, security, limiter and vector-store adapters.
- `backend/app/services/`: agent, analytics and supporting service logic.
- `backend/alembic/`: database migration history.
- `backend/tests/test_security_boundaries.py`: auth, role, workspace-isolation and schema-boundary tests.

## Dependencies and commands
Backend install: `python -m pip install -r backend/requirements.txt`.
Run from backend: `uvicorn app.main:app --reload`.
Tests from backend: `python -m pytest`.
Root `requirements.txt` is a separate/legacy dependency list and must not be silently substituted for backend requirements.

## API contract
The root app mounts router prefixes under `/api/v1`: `academic`, `account`, `admin`, `auth`, `billing`, `chat`, `department`, `documents`, `faculty`, `knowledge`, `logger`, `mentor`, `powerups`, `scholar`, `study`, `tools`. Runtime OpenAPI at `/docs` is the authoritative operation-level contract. Liveness endpoints: `/health`, `/api/v1/health`.

## Database and storage
SQLAlchemy and Supabase clients are present; PostgreSQL drivers and Alembic revisions are checked in. Confirm the active database URL, Supabase project and migration state from the target environment. Do not run migrations, seed data or backup scripts against production without explicit approval and a tested restore point. Static `/uploads` serving requires a private/public file classification and authorization review.

## Security review priorities
1. Replace broad preview-domain CORS with an explicit allowlist in production.
2. Confirm authentication dependencies on every protected route and role checks at the service/data boundary.
3. Test cross-user and cross-workspace object access; do not trust client-supplied IDs.
4. Restrict uploaded documents and avatar assets; never commit real user documents or secrets.
5. Keep AI provider keys server-side; apply quotas, timeouts, retries and per-tenant cost limits.
6. Treat retrieved documents and model output as untrusted; validate citations and outputs.

## Deployment
No authoritative hosting manifest was verified in this review. Derive the production build/start command, environment variables, health-check path, persistent storage and rollback procedure from the actual hosting configuration. The application defines `/health` for liveness. Do not claim deployed status from source files alone.

## Verification checklist
- [ ] Fresh environment install from backend requirements.
- [ ] `python -m pytest` passes from backend.
- [ ] OpenAPI routes reviewed for auth and role coverage.
- [ ] Tenant/workspace isolation tests pass against disposable DB.
- [ ] Upload access and CORS reviewed.
- [ ] Migration and backup/restore rehearsed on disposable data.
- [ ] Provider secrets, quotas and retention reviewed.
- [ ] Deployment health and rollback verified on target host.

## Documentation truth policy
Distinguish planned, implemented, tested, merged, deployed and live-verified. A module or dependency existing does not prove the integration is configured or production-ready.
