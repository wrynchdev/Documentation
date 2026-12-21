# DOC-004 — System Architecture

## 1. Architectural overview

The system consists of two independently deployable products connected over an API boundary.

### Wrynch
Presentation clients → Wrynch application/API → Wrynch-owned database and object storage → asynchronous workers and external adapters.

Wrynch owns tenant workflows, staff, customers, vehicles as shop records, inspections, findings, evidence, reports, decisions, follow-ups, and shop analytics.

### VKNG
API gateway/authentication → VKNG domain services → VKNG-owned ontology and knowledge data → ingestion, validation, provenance, and reasoning pipelines.

VKNG owns canonical automotive concepts, vehicle configurations, component identities, typed relationships, fitment assertions, diagnostic knowledge, provenance, and ontology releases.

## 2. Trust and deployment boundaries

- Separate repositories and CI/CD pipelines.
- Separate databases, storage, secrets, service identities, and operational dashboards.
- No direct Wrynch connection to VKNG database, Supabase tables, internal RPCs, or private service endpoints.
- VKNG access is via HTTPS API using scoped credentials.
- Each product may select its own infrastructure and implementation technology.
- API contracts, not shared implementation, define integration.

## 3. Integration pattern

Wrynch calls VKNG synchronously for user-visible resolution where latency is acceptable, and asynchronously for enrichment or bulk observations. Use bounded timeouts, retry only transient errors, exponential backoff with jitter, circuit breaking, and idempotency keys. Cache stable identifiers and low-volatility metadata with explicit TTL and ontology version. Do not cache sensitive tenant data in VKNG unless a separate agreement and data model explicitly require it.

## 4. Failure isolation

If VKNG is unavailable:
- Wrynch continues intake, inspection capture, evidence upload, review, report generation, and decision recording.
- Enrichment-dependent fields show unavailable/pending rather than fabricated values.
- Requests are queued for retry where safe.
- User interface communicates degraded intelligence status.
- Reconciliation is observable and bounded; poison messages move to a dead-letter path for operator review.

If Wrynch is unavailable, VKNG continues serving other authorized consumers.

## 5. Logical components

Wrynch modules:
- Identity and tenant authorization
- Shop configuration and staff
- Customer and vehicle records
- Inspection templates and execution
- Findings and evidence
- Reports and customer decisions
- Component history and follow-up
- Analytics
- Integration adapters and background jobs
- Audit and operational telemetry

VKNG modules:
- Vehicle identity and configuration resolution
- Ontology and taxonomy management
- Component identity and alias resolution
- Relationship graph
- Fitment and substitution
- Observation ingestion and temporal history
- Evidence/provenance management
- Reasoning and query APIs
- Developer access and API governance

## 6. Data flow

A Wrynch vehicle record may submit a VIN and known configuration attributes to VKNG. VKNG returns match candidates and provenance. Wrynch stores the chosen VKNG canonical ID and the resolution version. During an inspection, Wrynch can submit component-linked observations. VKNG can return canonical component context and relationships. Wrynch remains authoritative for the shop's actual inspection and customer decision.

## 7. Architecture qualities

Prioritize tenant security, correctness, independent deployability, graceful degradation, API stability, observability, and evolvability. Avoid premature microservice decomposition inside either product; internal modules may remain a modular monolith until scale or ownership boundaries justify service extraction.

## 8. Deployment topology

The exact hosting topology is implementation-dependent. Existing discussions mention Supabase and Vercel in the VKNG environment, but this document does not assert that every proposed service is deployed or production-ready. Record actual regions, projects, environments, and network controls in deployment runbooks after infrastructure audit.
