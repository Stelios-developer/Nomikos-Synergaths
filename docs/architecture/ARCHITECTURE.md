# Architecture

NOMIKOS SYNERGATHS is a document-intelligence workspace. Its architecture keeps the user-facing browser, secure backend, document store and workflow orchestration separate.

## Repository layout

```text
auth-service/              Better Auth service and session API
backend/
  main.py                  FastAPI composition; every feature keeps its endpoints in its own `*routes.py`
  agents/                  Ask, research, supervisor and advisory-panel flows
  analysis/                Document cases, durable jobs and their dispatcher
  audit/                   Evidence checks on answers
  documents/               Upload, PDF safety, OCR, ingestion, storage and publication
  evaluation/              Answer evaluation and offline gates
  llm/                     Model providers and operation budgets
  observability/           Request metrics, traces and their endpoints
  retrieval/               Embeddings and hybrid search
  security/                Authentication, workspace scope, rate limits and backup encryption
  shared/                  Request contracts, problem responses and dependency guards
  workflows/               n8n client and the endpoints n8n calls
  db/                      PostgreSQL/pgvector access and checksum-verified SQL migrations
  integration_tests/       Real SQL/RLS/transaction tests in disposable databases
  tests/                   Backend unit and API tests, one folder per feature
frontend/
  src/app/                 Entry point, workspace shell and its styles
  src/agents/              Optional research and advisory interfaces
  src/analytics/           Evaluation and observability dashboards
  src/auth/                Better Auth browser client and sign-in components
  src/chat/                Ask experience
  src/documents/           Upload, library, PDF and citation components
  src/intelligence/        Case workspace and guided flow
  src/shared/api/          Typed browser-to-backend client
  src/shared/ui/           Small reusable visual primitives and text rendering
n8n/                       Versioned workflow definitions and local orchestration config
infra/vector/              Dedicated local PostgreSQL/pgvector service
docs/                      Architecture, authentication and testing guides
examples/test-documents/   Safe PDFs for local manual testing
scripts/                   Repeatable developer utilities
```

## Runtime boundaries

1. **Frontend** - React/Vite. It never holds LLM keys or n8n credentials.
2. **Auth service** - Better Auth owns account sessions and browser cookies.
3. **Backend** - FastAPI verifies the authenticated user, scopes all documents to that workspace and exposes the application API.
4. **Document storage** - PDFs are stored per workspace; chunks/embeddings use PostgreSQL/pgvector with explicit workspace access, forced RLS and an unprivileged API role. Case/metrics storage remains SQLite.
5. **n8n** - Orchestrates the persisted document-intelligence stages through secured backend endpoints.
6. **Analysis queue** - PostgreSQL persists intent, stage claims and transition metadata. An API-lifetime background dispatcher uses a separate restricted role for global claims; browser streams only observe progress. Uncertain delivery is reconciled without automatic resend. See [durable analysis](../engineering/DURABLE_ANALYSIS.md).

## Backend conventions

- Add HTTP concerns in the feature's `routes.py`; keep routes thin.
- Put business logic in one focused module inside the feature's folder.
- All document access must receive and enforce the workspace/session identifier through `security/session_scope.py`.
- Add tests beside the affected domain under `backend/tests/`.
- Keep runtime files out of Git: database volumes, recovery archives, stored PDFs, SQLite data, logs and `.env` files are local only.

Migration and isolation evidence: [secure storage](../engineering/SECURE_STORAGE.md).

## Frontend conventions

- Keep network calls in `frontend/src/shared/api/client.ts`.
- Keep authentication access in `frontend/src/auth/`.
- Build product surfaces as components; keep shared rendering helpers in `frontend/src/shared/ui/`.
- Do not place local credentials, uploaded documents or generated build output in `src/`.

## Test asset

`examples/test-documents/nexus-tax-compliance-test-case.pdf` is a deliberately safe, synthetic policy document. It contains deadlines, owners, risks, decisions and evidence references for testing every workspace tab.
