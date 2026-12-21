# DOC-010 — Testing and Quality Assurance Plan

## 1. Objectives

Verify functional correctness, tenant isolation, data integrity, usability, performance, resilience, and API compatibility. Testing must be based on requirements and actual implementation, not documentation alone.

## 2. Test levels

- Unit tests: domain rules, validation, calculations, state transitions.
- Integration tests: database, storage, authentication, job queues, external adapters.
- API contract tests: request/response schemas, error codes, version compatibility.
- End-to-end tests: intake through inspection, report, decision, and follow-up.
- Security tests: authorization, tenant isolation, injection, upload controls, rate limits.
- Performance tests: representative concurrent shops, media uploads, report generation, API latency.
- Resilience tests: VKNG timeout, provider outage, retries, duplicate delivery, queue backlog.
- Accessibility tests: keyboard, screen reader, contrast, focus, responsive layouts.
- User acceptance tests: technicians, advisors, shop administrators, and customers.

## 3. Critical scenarios

1. User from Shop A cannot read, modify, export, or access Shop B data.
2. Inspection can be saved and completed while VKNG is unavailable.
3. Failed media upload is visible and recoverable.
4. Duplicate API submission does not create duplicate findings or observations.
5. Ambiguous VIN/component resolution is not silently accepted.
6. Customer cannot access an unshared report or internal notes.
7. Customer decisions are attributable and historically preserved.
8. AI suggestions cannot become verified customer-facing findings without human review.
9. Ontology version changes do not break previously stored canonical references.
10. Backup restoration produces a usable, consistent environment.

## 4. Test data

Use synthetic or approved de-identified data. Cover multiple vehicle makes, model years, trims, engines, and ambiguous configurations. Include missing VIN, malformed VIN, duplicate aliases, conflicting sources, and unsupported vehicle variants.

## 5. Release gates

- All P0 acceptance tests pass.
- No open critical defect; high defects have documented disposition and mitigation.
- Migrations tested on representative data and have rollback/recovery plan.
- Security and tenant-isolation suites pass.
- Monitoring, alerting, backup, and restore procedures verified.
- Customer report and decision workflow accepted by users.
- VKNG API contract tests pass; failure isolation verified.
- Release notes and support runbooks updated.

## 6. Defect severity

Critical: data exposure, tenant boundary failure, data loss, or service-wide outage.  
High: major workflow blocked or materially incorrect customer-facing result.  
Medium: limited workflow impairment with workaround.  
Low: cosmetic or minor usability issue.

## 7. Evidence

Store test run, environment, build/commit, tester, result, and defect links. Every requirement in DOC-014 should link to at least one test or explicitly state why it is not testable yet.
