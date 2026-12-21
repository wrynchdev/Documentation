# DOC-006 — VKNG API and Integration Specification

**Status:** Proposed contract; endpoint existence and schemas must be verified against VKNG implementation.

## 1. Principles

Wrynch integrates with VKNG exclusively through a documented, versioned HTTPS API. No shared database, direct SQL, internal RPC, or environment-secret coupling is permitted. The public API must be usable by consumers other than Wrynch.

## 2. Authentication and authorization

Use service-to-service credentials with least-privilege scopes, rotation, expiry, revocation, and audit. Credentials must be stored server-side in a secrets manager. Never expose VKNG credentials to browser or mobile clients. Enforce tenant and consumer quotas where appropriate.

## 3. Proposed resource surface

The following are candidate endpoints, not confirmed deployed routes:

| Method | Candidate route | Purpose |
|---|---|---|
| POST | /v1/vehicles/resolve | Resolve VIN/configuration to candidate vehicle identities |
| GET | /v1/vehicles/{vehicle_id} | Retrieve canonical vehicle details |
| POST | /v1/components/resolve | Resolve names, identifiers, or context to components |
| GET | /v1/components/{component_id} | Retrieve component concept and metadata |
| GET | /v1/vehicles/{vehicle_id}/components | Retrieve applicable component graph |
| POST | /v1/observations/batch | Submit authorized structured observations |
| GET | /v1/components/{component_id}/history | Retrieve permitted temporal assertions |
| POST | /v1/fitment/evaluate | Evaluate fitment against a defined configuration |
| POST | /v1/reasoning/evaluate | Request a supported reasoning result |

Finalize route names and schemas from the actual VKNG API before implementation or client generation.

## 4. Response contract

Responses should include stable IDs, schema version, ontology version, request/correlation ID, match status, confidence/uncertainty where relevant, and provenance references. A resolution response should distinguish exact, probable, ambiguous, and no-match outcomes. Never return a single definitive match when the evidence supports multiple candidates.

## 5. Error contract

Use a consistent JSON error envelope with:
- stable machine-readable code;
- safe human-readable message;
- request ID;
- retryable boolean or equivalent classification;
- validation details where safe.

Distinguish authentication failure, authorization failure, validation failure, not found, conflict, rate limit, transient dependency failure, and internal failure. Do not expose stack traces, SQL, secrets, or internal topology.

## 6. Reliability

Mutating calls should support idempotency keys. Retry only retryable failures and respect Retry-After. Apply timeouts and circuit breakers. Use pagination and bounded batch sizes. Version APIs explicitly and publish deprecation windows. Maintain consumer contract tests.

## 7. Wrynch adapter behavior

Implement a server-side VKNG adapter that:
- maps Wrynch domain objects to API payloads;
- validates response schema and version;
- records correlation IDs and outcome;
- stores canonical identifiers, not duplicated knowledge graphs;
- caches only approved data with TTL;
- queues safe asynchronous enrichment;
- surfaces unavailable/ambiguous status;
- supports credential rotation without client redeployment.

## 8. Data sharing and consent

Define what inspection observations, vehicle identifiers, and derived information may be shared with VKNG. Default to data minimization. Do not transmit customer PII, shop notes, or media unless a documented purpose, consent/legal basis, and retention policy authorize it.

## 9. Contract governance

Publish OpenAPI specifications, changelogs, examples, SDK guidance, sandbox credentials, rate-limit policy, and status information. Changes must be backward-compatible within a major version or use a new major version with migration guidance.
