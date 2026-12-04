# ApplicationOS

An approval-gated agentic workflow platform that converts application documents into traceable requirements, supporting evidence, and durable action plans. The reference use case is an apartment application.

## What you can explore

- PDF and text ingestion with bounded parsing, content hashes and source provenance.
- Requirement extraction, evidence evaluation and dependency-aware planning.
- Workflow inspection, persisted checkpoints, retry budgets and recovery.
- Authenticated reviewer approvals and rejections, idempotent dispatch and synthetic execution receipts.
- A Next.js dashboard backed by FastAPI and PostgreSQL.

Execution is deliberately synthetic: no real submissions, payments or emails are sent. Uploaded instructions are untrusted input, not evidence of fulfillment or authorization.

## Architecture

```mermaid
flowchart TD
    UI[Next.js dashboard] --> API[FastAPI]
    API --> DOC[Document parsing and requirement extraction]
    API --> PLAN[LangGraph planning]
    DOC --> DB[(PostgreSQL + pgvector)]
    PLAN --> DB
    API --> DB
    DB --> WORKER[Synthetic worker and outbox]
    WORKER --> DB
```

**Stack:** Python, FastAPI, SQLAlchemy, PostgreSQL, pgvector, LangGraph, Next.js 15.5.12, React, TypeScript, Docker Compose, GitHub Actions, PyTest and Playwright.

## Run locally

Prerequisites: Git, Docker Engine/Desktop with Compose v2, Python 3.12 and Node.js 22 for standalone development checks. Use a disposable local environment and synthetic documents only.

```sh
git clone https://github.com/anshsaluja/ApplicationOS.git
cd ApplicationOS
git checkout main
docker compose config --quiet
docker compose up -d --wait --wait-timeout 300
docker compose exec -T postgres psql -U applicationos -d applicationos -v ON_ERROR_STOP=1 -c 'CREATE EXTENSION IF NOT EXISTS vector'
docker compose exec -T api python -c 'from app.persistence import Base, build_engine; engine = build_engine(); Base.metadata.create_all(bind=engine); engine.dispose()'
curl -fsS http://127.0.0.1:8000/ready
```

Open http://localhost:3000 for the dashboard and http://localhost:8000/docs for the API documentation. For authenticated approval testing, follow the disposable reviewer configuration in [local verification](docs/LOCAL_VERIFICATION.md) and [CI](.github/workflows/ci.yml). Never use real credentials.

Stop the stack with `docker compose down`. Do not remove volumes unless their contents are disposable.

## Verification

For an isolated clean-start smoke check, run `bash scripts/verify_local_stack.sh` from a clean checkout **before** starting any Compose services. The script refuses existing services and volumes and does not substitute for the authenticated approval and browser acceptance checks.

| CI job | Coverage |
| --- | --- |
| API | Ruff, PyTest, PostgreSQL and pgvector integration |
| Web | TypeScript checks and Next.js production build |
| Browser | Playwright with mocked API responses |
| Compose E2E | Real backend, synthetic approval journey, browser integration and persistence recovery |

For frontend-only checks, run `npm install`, `npx tsc --noEmit`, `npm run build`, and `npm run test:e2e` in `apps/web`. For API checks, install `pip install -e '.[dev]'` in `apps/api`, configure a disposable pgvector test database and run `ruff check .` and `pytest -q`.

## Current status — December 3, 2026

The development checkpoint [f6a54d3](https://github.com/anshsaluja/ApplicationOS/commit/f6a54d3fdaf73c0153775f28a278900ffd27b07c) passed [remote CI](https://github.com/anshsaluja/ApplicationOS/actions/runs/46731854692) and was merged into main for owner review in [PR #3](https://github.com/anshsaluja/ApplicationOS/pull/3). That CI result applies to the development checkpoint, not automatically to subsequent commits.

**Remaining release gates:** independent local clean-start E2E, frontend lockfile integration and reproducible installs, dependency security audit and final review. Public deployment is intentionally deferred. This is a review checkpoint, not a production-ready release. No paid infrastructure is required or authorized.

## Repository guide

- [Architecture](docs/ARCHITECTURE.md)
- [Local verification](docs/LOCAL_VERIFICATION.md)
- [Security release gates](docs/LOCAL_RELEASE_SECURITY_GATES.md)
- [Outbox and recovery](docs/OUTBOX_RECOVERY.md)
- [Roadmap](ROADMAP.md)
- [GitHub Actions](https://github.com/anshsaluja/ApplicationOS/actions)

Development continues on `dev`; `main` contains reviewable checkpoints. Do not deploy until the full local release gates pass.
