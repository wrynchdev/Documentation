# DOC-003 — Software Requirements Specification

## 1. Purpose

This specification converts product goals into testable system behavior. Requirements are proposed until mapped to actual code and verified in the RC. Each implementation must have acceptance evidence.

## 2. Actors and authorization

| Actor | Typical permissions |
|---|---|
| Shop owner/admin | Manage tenant settings, staff, templates, reporting |
| Service advisor | Manage customer-facing workflow, review findings, record decisions |
| Technician | Create and update assigned inspections and findings |
| Customer | View explicitly shared report and submit permitted decisions |
| Platform operator | Operational access under audited, limited support procedures |
| VKNG service client | Access only granted API scopes |

Authorization must be enforced server-side for every resource. UI hiding is not an authorization control.

## 3. Core use cases and acceptance criteria

### UC-01 Create an inspection
1. Authorized staff selects a tenant customer and vehicle or creates permitted records.
2. User selects an active inspection template.
3. System creates an inspection with unique ID, tenant ID, creator, status, and timestamps.
4. System returns a resumable inspection.
**Acceptance:** unauthorized tenant access is rejected; duplicate submissions do not create duplicate inspections when an idempotency key is supplied.

### UC-02 Record a finding
1. Technician selects an inspection item.
2. Technician selects condition, enters notes, and optionally associates a component.
3. Technician attaches evidence when available or required by template.
4. System persists actor and timestamp.
**Acceptance:** finding remains attributable; required fields are validated; a failed upload does not silently discard the finding.

### UC-03 Review and present
1. Authorized reviewer checks findings and evidence.
2. Reviewer confirms, edits, or returns a finding for correction.
3. System generates a report from the approved snapshot.
**Acceptance:** customer-facing report excludes draft/internal-only content and identifies the report version.

### UC-04 Record customer decision
1. Customer or authorized staff views recommendation.
2. Decision is recorded as approved, declined, or deferred.
3. System stores actor, timestamp, recommendation reference, and any comment.
**Acceptance:** prior decisions remain historically visible; updates do not erase the original event.

### UC-05 Enrich with VKNG
1. Wrynch submits a vehicle or component resolution request using an API credential.
2. VKNG validates request and returns canonical identifiers, matches, confidence, provenance, and version metadata as applicable.
3. Wrynch stores the identifiers and a bounded response snapshot or reference.
**Acceptance:** timeout or service error does not block inspection save; retries are idempotent; ambiguous results are not silently treated as confirmed matches.

### UC-06 AI-assisted interpretation
1. User submits permitted image or text input.
2. AI service returns candidate interpretation with model/version and confidence or uncertainty metadata.
3. User reviews and accepts, edits, or rejects.
**Acceptance:** no AI output is automatically represented as a verified mechanical diagnosis or customer-approved work.

## 4. Data validation

- Validate VIN format and checksum where applicable; do not infer unknown attributes as facts.
- Validate tenant ownership for all foreign keys and media references.
- Enforce enumerated status values and legal state transitions.
- Normalize units and preserve original values when conversion occurs.
- Limit upload size, type, and count; inspect files for malicious content.
- Reject malformed or unsupported API payloads with actionable errors.
- Treat external data as untrusted and preserve source metadata.

## 5. State and concurrency

Inspection state transitions must be explicit and server-enforced. Concurrent updates must not silently overwrite another user's work. Use optimistic concurrency (version or updated-at token) or a documented equivalent. Decision events and audit events should be append-only; corrections should be represented as new events or versioned changes.

## 6. API behavior

All public APIs require documented authentication, authorization, validation, pagination where collections are returned, stable error codes, and version policy. Mutating operations should support idempotency where duplicate requests could create duplicate business records.

## 7. Acceptance and definition of done

A requirement is complete only when:
- implementation exists in the target branch;
- automated tests cover normal, boundary, and authorization behavior;
- manual acceptance criteria pass on supported devices;
- observability and failure handling exist;
- documentation and support procedures are updated;
- no unresolved P0 security or data-integrity defect remains.

## 8. Open specification items

Confirm exact inspection status model, report delivery mechanism, customer authentication model, retention periods, supported media formats, mobile/offline requirements, billing model, and the precise RC feature inventory during discovery.
