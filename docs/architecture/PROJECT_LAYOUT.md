# Project layout

- `frontend/`: user interface, frontend tests and web deployment configuration;
  `src/` has one folder per feature.
- `backend/`: API, database migrations and backend tests, one package per feature.
- `auth-service/`: authentication service and its tests.
- `n8n/`: workflow definitions and local n8n configuration.
- `security/pdf_worker/`: isolated PDF validation, scanning and OCR service.
- `infra/`: supporting infrastructure configuration.
- `docs/`: architecture, security, development and release documentation.
- `scripts/database/`: database setup, migration, integration and recovery tools.
- `scripts/integration/`: isolated image and PDF service checks.
- `scripts/recovery/`: local encrypted n8n backup and restore-drill tools.
- `scripts/examples/`: test-document generators.
- `scripts/quality/`, `scripts/security/`, `scripts/tests/`: repository quality,
  security audit tools and their tests. `scripts/quality/repository.mjs` is the npm
  command dispatcher.
- `scripts/dependencies/`, `scripts/n8n/`: dependency locks and n8n workflow updates.
- `.github/`: GitHub configuration and workflows.

Root-level `package.json`, Git configuration, README and license are
intentionally at the repository root: tools and hosting platforms discover them
there. The security and contribution documents live in `.github/`. Service-level configuration and entry
points likewise remain at their expected locations. Ignored `tmp/` and `output/`
contain local temporary data and sensitive evidence, not release artifacts.
Never commit environment files, database volumes or backup archives.
