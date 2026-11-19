# VisaGuy Documentation

Canonical map and reading paths for the VisaGuy workspace.

## Quick start

- New to the project? Read [`product/overview.md`](product/overview.md) and [`architecture/system-overview.md`](architecture/system-overview.md).
- Looking for a specific repository? Read [`architecture/repository-catalog.md`](architecture/repository-catalog.md).
- Planning implementation work? Read `.agents/rules/project-rules.md`, then [`features/README.md`](../features/README.md) and [`tasks/README.md`](../tasks/README.md).
- Reviewing risks? Read [`risks-and-open-questions.md`](risks-and-open-questions.md) and [`security-and-privacy.md`](security-and-privacy.md).

## Reading paths

### Product

- [`product/overview.md`](product/overview.md) — users, surfaces, and product scope.
- [`product/capabilities.md`](product/capabilities.md) — capability map and status.

### Architecture

- [`architecture/system-overview.md`](architecture/system-overview.md) — topology, trust boundaries, verified vs unresolved joins.
- [`architecture/repository-catalog.md`](architecture/repository-catalog.md) — all 32 repositories with ownership, install status, version/HEAD, and role.
- [`architecture/frappe-apps.md`](architecture/frappe-apps.md) — maintained Frappe app responsibilities and external app roles.
- [`architecture/frontends.md`](architecture/frontends.md) — frontend architecture, auth models, and API contracts.
- [`architecture/customizations.md`](architecture/customizations.md) — customization precedence, hooks, overrides, fixtures, schedulers, patches, and upgrade gates.
- [`architecture/frappe-crm-frontend-overrides.md`](architecture/frappe-crm-frontend-overrides.md) — living `visaguy_frappe_crm/frontend` overlay log (restore after copying `crm/frontend`).
- [`architecture/integrations.md`](architecture/integrations.md) — integration matrix using the four-level verification model.

### Operations

- [`operations/environment.md`](operations/environment.md) — server and bench environment configurations.
- [`operations/local-development.md`](operations/local-development.md) — safe local setup, build, lint, and test commands.
- [`operations/bench-operations.md`](operations/bench-operations.md) — site inspection, migrate/build/restart/update/backup procedures.
- [`operations/deployment.md`](operations/deployment.md) — deployment topology, release sequence, rollback, and validation checkpoints.

### Security, risks, and decisions

- [`security-and-privacy.md`](security-and-privacy.md) — auth storage, CORS/guest access, PII/uploads, provider secrets, and recommended follow-up decisions.
- [`risks-and-open-questions.md`](risks-and-open-questions.md) — evidence-backed risk register and unresolved questions.
- [`../research/2026-11-17-fileflo-codebase-audit.md`](../research/2026-11-17-fileflo-codebase-audit.md) — full FileFlo code audit: security gaps, bugs, performance, cleanup, and remediation order.
- [`decisions/`](../decisions/) — accepted architecture decision records.
- [`../research/2026-11-17-custom-apps-legacy-code-review.md`](../research/2026-11-17-custom-apps-legacy-code-review.md) — legacy code review of 19 custom apps (excluding FileFlo): themes and remediation order; issue registers in [`../features/planned/legacy-code-remediation/`](../features/planned/legacy-code-remediation/README.md).

## Authority model

- This workspace is authoritative for intent, architecture, decisions, procedures, risks, and status.
- Application repositories are authoritative for implementation, tests, generated schemas, builds, and releases.
