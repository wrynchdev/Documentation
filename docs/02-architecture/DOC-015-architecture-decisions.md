# DOC-015 — Architecture Decision Records

This register captures decisions established by the product direction. Individual decisions may be superseded only through a documented ADR.

## ADR-001 — VKNG is an independent product
**Status:** Accepted  
**Decision:** VKNG is independently deployable and independently consumable, not a Wrynch module.  
**Rationale:** Enables reuse, separate product evolution, and independent operational ownership.  
**Consequences:** Separate repos, infrastructure, data stores, credentials, release cycles, and API governance.

## ADR-002 — Wrynch integrates with VKNG through API
**Status:** Accepted  
**Decision:** Wrynch uses VKNG's documented, authenticated, versioned API.  
**Rejected alternatives:** Shared database, direct RPC/database access, embedding VKNG internals in Wrynch.  
**Consequences:** API contract tests, adapter layer, rate limits, retries, versioning, and graceful degradation are required.

## ADR-003 — Wrynch owns shop workflow data
**Status:** Accepted  
**Decision:** Wrynch owns tenants, users, customers, shop vehicle records, inspections, findings, media, reports, and customer decisions.  
**Consequences:** VKNG receives only explicitly authorized, minimized data.

## ADR-004 — VKNG owns canonical automotive knowledge
**Status:** Accepted  
**Decision:** VKNG owns ontology concepts, canonical component IDs, typed relationships, fitment assertions, provenance, and reasoning.  
**Consequences:** Wrynch stores canonical references and relevant snapshots, not a shadow copy of the VKNG knowledge graph.

## ADR-005 — Core inspections must degrade gracefully
**Status:** Accepted  
**Decision:** VKNG unavailability must not block core Wrynch inspection workflows.  
**Consequences:** Queue/retry, local persistence, explicit unavailable states, and reconciliation are required.

## ADR-006 — AI output requires human review
**Status:** Accepted  
**Decision:** AI-generated interpretations are suggestions until confirmed by an authorized human.  
**Consequences:** Review UI, attribution, model metadata, audit history, and evaluation are required.

## ADR-007 — Preserve verified RC capabilities
**Status:** Accepted  
**Decision:** Do not rebuild from scratch solely because the product vision has become clearer. Audit first, preserve functioning capabilities, and replace only with a justified migration plan.  
**Consequences:** Establish baseline inventory and regression suite before large architectural changes.

## ADR-008 — Proposed targets are not implementation claims
**Status:** Accepted  
**Decision:** Proposed endpoints, SLOs, and feature concepts must be labeled as proposed until verified.  
**Consequences:** Documentation, sales material, and release notes must not overstate shipped capability.

## ADR template for future decisions

- ID and title
- Status: proposed / accepted / superseded / rejected
- Context and constraints
- Decision
- Alternatives considered
- Security and privacy implications
- Operational and migration consequences
- Date, owner, and superseding ADR
