# GSTU AI Ecosystem — Academic Intelligence Platform — Engineering & Product Notes

## Purpose
An evolving AI-powered academic platform initially developed for GSTU International Relations, combining academic assistance, RAG, study tools, faculty workflows and multi-model orchestration.

## Codebase map
- `backend/app/api`
- `backend/app/core`
- `backend/app/services`
- `archive/legacy_streamlit`

## Technology and boundaries
Python backend; Streamlit legacy archive; FastAPI APIs; academic, knowledge, documents, faculty and study modules.

## Security and domain risks
- Academic source provenance.
- Hallucination and citation quality.
- Student privacy.
- Role/department isolation.
- Copyrighted course materials.
- AI provider costs and retention..

## Engineering principles
- Treat external input, retrieved documents, webhook payloads and model output as untrusted.
- Enforce authorization server-side at every resource boundary.
- Keep secrets in deployment secret stores; commit sanitized placeholders only.
- Apply timeouts, bounded retries, rate limits, idempotency and structured errors to external calls.
- Log security events without credentials or unnecessary personal data.
- Test persistence changes, migrations, backup/restore and authorization boundaries.
- Require human approval for consequential, destructive, financial, legal, clinical or safety-sensitive actions.

## Development and verification
1. Read agent instructions, dependency manifests, environment examples and CI workflows.
2. Use isolated local resources and disposable/synthetic data.
3. Install dependencies using the checked-in lockfile and package manager.
4. Run configured lint, type-check, unit/integration tests and build.
5. Add regression tests for bug fixes and security boundaries.
6. Never point local tests at production databases or external accounts.

Exact commands must be verified from the checked-in manifests and workflows; they are not guessed here.

## Release gates
- [ ] Scope and acceptance criteria reviewed.
- [ ] Domain threat model and data classification updated.
- [ ] Migrations reviewed and tested on disposable data.
- [ ] Tests, static checks and build pass on release commit.
- [ ] Secret/dependency scans reviewed.
- [ ] Deployment environment and rollback path confirmed.
- [ ] Post-deploy health and critical journeys verified.

## Evidence policy
This document is a source-tree baseline, not a production-readiness attestation. A module existing does not prove it is complete, enabled, secure, deployed or generally available. Date claims and attach verification evidence.
