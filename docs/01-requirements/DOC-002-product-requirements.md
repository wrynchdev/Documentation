# DOC-002 — Product Requirements Document

**Status:** Proposed product baseline; RC verification required

## 1. Product scope

Wrynch is a multi-tenant SaaS application for automotive repair facilities. Its core journey is vehicle intake → inspection → findings and evidence → review → customer presentation → decision capture → history and follow-up.

VKNG is a separate automotive intelligence product. Wrynch calls VKNG APIs to enrich vehicle, component, and relationship context. The integration is optional at runtime for core inspection capture.

## 2. Functional requirements

### Wrynch — shop and user administration
- **WR-ADM-01:** Support authenticated users and role-based permissions.
- **WR-ADM-02:** Associate users with one or more authorized shop tenants.
- **WR-ADM-03:** Allow authorized administrators to configure shop profile, staff, inspection templates, and settings.
- **WR-ADM-04:** Record administrative changes in an audit trail.

### Vehicle and customer workflow
- **WR-VEH-01:** Create and retrieve customer and vehicle records within tenant scope.
- **WR-VEH-02:** Capture VIN and available year/make/model/trim/engine/configuration details.
- **WR-VEH-03:** Validate and normalize vehicle identifiers where reliable data is available.
- **WR-VEH-04:** Preserve manual corrections and their source.
- **WR-VEH-05:** Prevent cross-tenant disclosure of customer and vehicle data.

### Inspections
- **WR-INSP-01:** Create inspections from configurable templates, including a configurable multi-point inspection such as a 34-point workflow.
- **WR-INSP-02:** Support inspection states: draft, in progress, pending review, ready to present, presented, and closed (exact state model to be finalized).
- **WR-INSP-03:** Capture per-item condition, notes, media, and component association where available.
- **WR-INSP-04:** Support condition categories such as OK, Monitor, and Immediate Attention; administrators may configure labels while preserving normalized semantics.
- **WR-INSP-05:** Support save/resume and safe recovery from interrupted sessions.
- **WR-INSP-06:** Require authorized technician confirmation before a finding becomes customer-facing.
- **WR-INSP-07:** Preserve timestamps and actor identity for changes.

### Evidence and reporting
- **WR-EVD-01:** Attach photographs and other supported evidence to an inspection finding.
- **WR-EVD-02:** Support captions, notes, and evidence metadata.
- **WR-EVD-03:** Generate a customer-readable inspection report.
- **WR-EVD-04:** Ensure report access is authorized, revocable where feasible, and time-bounded for share links.
- **WR-EVD-05:** Clearly distinguish technician-entered facts from AI-generated suggestions.

### Customer decisions and history
- **WR-CUS-01:** Present recommended work in understandable language.
- **WR-CUS-02:** Capture approve, decline, or defer decisions with actor and timestamp.
- **WR-CUS-03:** Preserve declined work for authorized future follow-up.
- **WR-HIS-01:** Provide vehicle inspection and component-related history within tenant permissions.
- **WR-HIS-02:** Avoid implying that a shop's record is a complete vehicle service history unless data completeness is established.
- **WR-ANA-01:** Provide shop-level operational and inspection analytics.

### Intelligence and integrations
- **WR-VKG-01:** Integrate with VKNG through versioned HTTPS APIs only.
- **WR-VKG-02:** Resolve vehicle and component identities when supported by VKNG.
- **WR-VKG-03:** Store VKNG identifiers and response provenance without copying the entire VKNG knowledge store.
- **WR-VKG-04:** Continue core inspection operations when VKNG is unavailable.
- **WR-VKG-05:** Retry transient failures with bounded backoff and idempotency.
- **WR-AI-01:** Provide AI-assisted photo or text interpretation only as a suggestion.
- **WR-AI-02:** Require human confirmation and retain model/version metadata for AI-assisted output.
- **WR-INT-01:** Support future shop-management integration (including a potential Tekmetric integration) through separately scoped adapters.

### VKNG platform
- **VK-ONT-01:** Maintain canonical vehicle, system, assembly, component, and relationship concepts.
- **VK-ONT-02:** Represent parent-child, installed-in, connected-to, driven-by, controlled-by, and other typed relationships as appropriate to the ontology.
- **VK-ID-01:** Resolve vehicle configurations using VIN and structured attributes with explicit confidence and ambiguity.
- **VK-CMP-01:** Resolve component concepts and aliases to canonical identifiers.
- **VK-FIT-01:** Evaluate fitment or compatibility only when required configuration attributes and evidence are sufficient.
- **VK-EVD-01:** Preserve provenance, source, effective dates, confidence, and review status for assertions.
- **VK-API-01:** Expose documented, authenticated, versioned APIs.
- **VK-GOV-01:** Support ontology versioning, deprecation, correction, and backward compatibility policy.

## 3. Non-functional requirements

- Tenant isolation and least-privilege authorization are mandatory.
- APIs must validate input, enforce rate limits, and return stable error envelopes.
- Data must be encrypted in transit and at rest using platform-supported controls.
- Critical user actions must be auditable.
- Core Wrynch inspection workflows must tolerate VKNG unavailability.
- Accessibility should target WCAG 2.2 AA for customer and staff-facing web workflows.
- Performance budgets must be measured under realistic shop network and device conditions.
- Backup, restore, incident response, and data deletion procedures must be tested before production launch.

## 4. Release priorities

**P0 — launch blockers:** authentication, tenant isolation, vehicle records, inspection creation and completion, finding ratings, notes, photo evidence, customer report, decision capture, auditability, backup/restore, core monitoring, and safe VKNG degradation.

**P1 — operational maturity:** component history, improved analytics, template management, VKNG enrichment, reliable retries, AI-assisted capture with review, and integration hardening.

**P2 — expansion:** predictive signals, advanced model training workflows, deeper shop-management integrations, mobile-native enhancements, and third-party VKNG consumers.

Priority is a planning classification, not a claim that any feature is already implemented.
