# DOC-014 — Requirements Traceability Matrix

## 1. Purpose

This matrix links product requirements to implementation evidence and verification. The repository and deployed RC have not yet been audited in this documentation task; therefore implementation locations and test IDs are intentionally marked **TBD** rather than invented.

| Requirement group | Requirement IDs | Planned evidence | Verification |
|---|---|---|---|
| Administration | WR-ADM-01–04 | Auth, membership, roles, audit implementation paths TBD | Role and tenant authorization tests |
| Vehicle | WR-VEH-01–05 | Vehicle/customer schema and routes TBD | VIN validation and isolation tests |
| Inspection | WR-INSP-01–07 | Templates, inspection workflow, state model TBD | End-to-end inspection tests |
| Evidence | WR-EVD-01–05 | Media storage, report generation TBD | Upload, access, report tests |
| Decisions/history | WR-CUS-01–02, WR-HIS-01–02 | Recommendation and decision models TBD | Customer access and event history tests |
| Analytics | WR-ANA-01 | Analytics queries and dashboard TBD | Metric correctness and tenant tests |
| VKNG integration | WR-VKG-01–05 | Server adapter and API contract TBD | Contract, outage, retry tests |
| AI | WR-AI-01–02 | Provider adapter, review flow TBD | Human-review and model evaluation tests |
| External integrations | WR-INT-01 | Adapter interfaces TBD | Sandbox and contract tests |
| VKNG ontology | VK-ONT-01–02 | Ontology schema and graph model TBD | Ontology consistency tests |
| VKNG identity | VK-ID-01 | Resolution service TBD | VIN/configuration test corpus |
| VKNG components | VK-CMP-01 | Component resolver TBD | Alias and ambiguity tests |
| VKNG fitment | VK-FIT-01 | Fitment service TBD | Known-fitment and unknown-fitment tests |
| VKNG evidence | VK-EVD-01 | Provenance model TBD | Source lineage tests |
| VKNG API | VK-API-01 | OpenAPI and route implementation TBD | Consumer contract tests |
| VKNG governance | VK-GOV-01 | Release/deprecation workflow TBD | Version compatibility tests |

## 2. Implementation status vocabulary

- **Verified:** code and tests inspected; behavior reproduced.
- **Implemented, unverified:** code appears present but acceptance evidence is missing.
- **Partial:** only part of requirement is implemented.
- **Planned:** approved backlog item, not implemented.
- **Not found:** absent in inspected scope.
- **Blocked:** implementation depends on unresolved prerequisite.
- **Not audited:** repository has not been inspected.

## 3. Evidence record template

For each requirement, record:
- requirement ID and description;
- status;
- repository and commit SHA;
- file path, route, migration, or configuration reference;
- automated test ID and latest result;
- manual acceptance evidence;
- known defects and owner;
- release/version in which it is available.

## 4. Audit rule

Do not mark a requirement verified based only on a UI label, mock, configuration variable, documentation claim, or successful build. Verify the complete behavior including authorization, persistence, error handling, and relevant tests.
