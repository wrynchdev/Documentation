# DOC-011 — Infrastructure and Deployment Specification

## 1. Environment strategy

Maintain isolated development, staging, and production environments for Wrynch and VKNG. Each product owns its infrastructure configuration, deployment pipeline, secrets, and rollback procedures. Do not share production databases or credentials.

## 2. Configuration

Use environment-specific configuration managed through secure secret storage. Validate required configuration at startup. Never commit credentials, private keys, service tokens, or production connection strings. Document ownership and rotation for each secret.

## 3. CI/CD

Recommended pipeline:
1. Static analysis, formatting, type checks, and unit tests.
2. Dependency and secret scanning.
3. Build immutable artifact.
4. Integration and contract tests.
5. Deploy to staging.
6. Smoke, security, and end-to-end tests.
7. Human-approved production promotion.
8. Post-deploy health verification and rollback readiness.

Wrynch and VKNG deploy independently. A Wrynch release must not require a simultaneous VKNG deployment unless an explicitly versioned contract change requires coordinated migration.

## 4. Database and migration management

Use reviewed, versioned migrations. Test forward migration and recovery on representative data. Prefer expand-and-contract changes for APIs and schemas. Back up before high-risk changes. Never perform production migration solely because a feature branch has merged without an approved release plan.

## 5. Availability and recovery targets

Initial planning targets for discussion:
- Availability: 99.9% monthly for production APIs.
- RPO: 24 hours maximum.
- RTO: 8 hours maximum.

These are proposed objectives, not measured capabilities or contractual commitments. Set final targets based on architecture, cost, customer needs, and tested recovery performance.

## 6. Observability

Collect structured logs, metrics, traces, and audit events. Monitor availability, latency, error rate, saturation, database health, queue age, upload failures, and VKNG dependency status. Use correlation IDs across API boundaries without exposing customer-sensitive payloads.

## 7. Hosting context

Prior project discussions referenced Supabase and Vercel in VKNG's environment. Confirm actual project IDs, regions, deployed functions, access policies, environment variables, and production status during infrastructure inventory. Do not infer readiness from a successful deployment or a configured secret alone.

## 8. Rollback

Maintain a documented rollback strategy for application releases and compatible database changes. For irreversible migrations, use forward-fix or restore procedures defined before execution. Verify health after rollback and communicate impact to stakeholders.
