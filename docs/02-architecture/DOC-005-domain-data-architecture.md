# DOC-005 — Domain and Data Architecture

## 1. Ownership rule

Wrynch owns operational shop records. VKNG owns reusable automotive knowledge. A record's owner is responsible for its lifecycle, access control, correction, retention, and authoritative semantics.

## 2. Wrynch bounded context

Core entities:
- Tenant / Shop
- User / Membership / Role
- Customer
- VehicleRecord
- InspectionTemplate / TemplateItem
- Inspection
- InspectionFinding
- MediaAsset / Evidence
- Recommendation
- CustomerDecision
- FollowUp
- IntegrationConnection
- AuditEvent

Every tenant-scoped business record must carry or derive a tenant boundary. Foreign-key relationships must not permit cross-tenant joins. A shop vehicle record may link to a VKNG canonical vehicle identifier, but the shop's customer association, notes, mileage observations, inspection findings, and decisions remain Wrynch data.

## 3. VKNG bounded context

Core concepts:
- VehicleMake, VehicleModel, ModelYear, Trim, Powertrain, Configuration
- VehicleIdentity and resolution candidate
- VehicleSystem, Assembly, Component
- ComponentAlias and identifier
- Typed ComponentRelationship
- FitmentAssertion and SubstitutionAssertion
- Observation and temporal state
- EvidenceSource / ProvenanceRecord
- OntologyVersion / Release
- ReasoningResult

Use stable canonical IDs independent of display names. Names and aliases may change; identifiers should remain stable where concept identity remains stable. Deprecate rather than reuse identifiers for materially different concepts.

## 4. Relationship model

Represent relationships as typed, directed edges with defined semantics, cardinality, applicability, provenance, and effective time. Example relationship types include:
- part-of / contains
- installed-in / mounts-to
- connects-to
- controls / controlled-by
- powered-by / drives
- compatible-with / supersedes

Avoid ambiguous generic edges where a typed relationship is possible. Vehicle component relationships may be configuration-dependent and should not be treated as universally true across every year, trim, or powertrain.

## 5. Temporal and evidence model

Assertions should support:
- subject, predicate, object/value;
- applicable vehicle/configuration scope;
- source and source reference;
- observed/effective time and ingestion time;
- confidence or evidence grade;
- review/verification status;
- ontology version;
- correction or supersession lineage.

Distinguish a shop's observation (“technician observed leakage at inspection”) from a knowledge assertion (“component is located within assembly”). The former is Wrynch-owned evidence; VKNG may receive a minimized, consented observation for intelligence purposes only under explicit policy.

## 6. Identity and mapping

Wrynch should store external IDs, provider name, mapping timestamp, and ontology/API version. Never use display labels as the only integration key. Unresolved and ambiguous matches must remain unresolved until reviewed or additional evidence is available.

## 7. Data lifecycle

Define retention, export, deletion, correction, and backup policies independently for each product. Cross-product deletion and correction workflows must be specified in the integration agreement. Do not assume deleting a Wrynch tenant record should delete canonical VKNG knowledge, or vice versa.

## 8. Data quality controls

Use schema validation, referential integrity, duplicate detection, alias review, conflict queues, provenance completeness checks, and versioned migrations. Ontology changes require regression tests for existing vehicle and component resolution.
