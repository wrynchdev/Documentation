# DOC-013 — Product Roadmap

**Planning horizon:** staged; dates to be assigned after RC audit and capacity assessment.

## Stage 0 — Discovery and baseline
- Inventory Wrynch RC screens, routes, services, database schema, migrations, jobs, integrations, and tests.
- Inventory VKNG ontology, API routes, database, RPCs, ingestion, auth, deployment, and tests.
- Classify every capability as implemented, partial, broken, planned, or unverified.
- Confirm data ownership and API boundary.
- Establish measurable launch criteria.

**Exit:** signed-off capability matrix, architecture gap list, security findings, and prioritized backlog.

## Stage 1 — Wrynch launch foundation (P0)
- Reliable authentication, tenant isolation, and role permissions.
- Customer and vehicle intake.
- Configurable inspection templates and end-to-end inspection capture.
- Condition ratings, notes, media evidence, and save/resume.
- Review and customer-readable reports.
- Approval/decline/defer capture and audit history.
- Monitoring, backup/restore, support procedures, and release gates.

**Exit:** P0 acceptance tests pass; pilot shops complete real workflows without critical defects.

## Stage 2 — VKNG integration foundation
- Stable public API and OpenAPI contract.
- Vehicle and component resolution.
- Canonical IDs and version metadata stored in Wrynch.
- Bounded cache, retries, circuit breaker, and queue reconciliation.
- Contract tests and integration observability.

**Exit:** Wrynch remains operational during VKNG outage; API behavior is documented and tested.

## Stage 3 — Intelligence and workflow maturity
- Component-level inspection history.
- Declined-work follow-up and service reminders.
- Shop analytics and operational reporting.
- AI-assisted image/text/voice capture with human review.
- Improved ontology coverage and evidence/provenance quality.

**Exit:** measurable user benefit and quality metrics established; AI performance validated on representative data.

## Stage 4 — Ecosystem and scale
- Shop-management integrations (potentially including Tekmetric).
- Advanced VKNG fitment and reasoning APIs.
- Developer documentation, sandbox, quotas, and consumer onboarding.
- Predictive maintenance research, only where sufficient validated data exists.
- Mobile-native and offline enhancements based on observed demand.

## Prioritization rules

Prioritize security, data integrity, core workflow reliability, customer trust, and validated shop value ahead of speculative AI features. Avoid rebuilding verified RC functionality without a clear defect or architectural reason. Do not couple Wrynch release timing to VKNG internal releases.
