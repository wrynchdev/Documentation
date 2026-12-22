# Wrynch and VKNG — Product & Engineering Documentation

**Status:** Baseline product and engineering specification  
**Revision:** 1.0  
**Date:** 2026-12-21

This repository contains the product, requirements, architecture, integration, security, quality, operations, roadmap, and business documentation for Wrynch and VKNG.

## Product boundary

- **Wrynch** is the automotive shop operations and digital vehicle inspection product.
- **VKNG** is an independent automotive intelligence platform: vehicle ontology, component knowledge, relationships, fitment, evidence, and reasoning.
- Wrynch consumes VKNG capabilities through a versioned, authenticated API. Wrynch must not depend on VKNG's database, internal RPCs, or deployment internals.

The products have separate repositories, data stores, infrastructure, identity boundaries, release processes, and ownership of their respective data.

## Document index

| ID | Document |
|---|---|
| DOC-001 | [Product Vision and Strategy](docs/00-overview/DOC-001-product-vision.md) |
| DOC-002 | [Product Requirements](docs/01-requirements/DOC-002-product-requirements.md) |
| DOC-003 | [Software Requirements Specification](docs/01-requirements/DOC-003-software-requirements.md) |
| DOC-004 | [System Architecture](docs/02-architecture/DOC-004-system-architecture.md) |
| DOC-005 | [Domain and Data Architecture](docs/02-architecture/DOC-005-domain-data-architecture.md) |
| DOC-006 | [API and Integration Specification](docs/04-integrations/DOC-006-api-integration.md) |
| DOC-007 | [UX/UI Design Specification](docs/03-design/DOC-007-ux-ui-specification.md) |
| DOC-008 | [AI and Intelligence Specification](docs/05-ai/DOC-008-ai-intelligence.md) |
| DOC-009 | [Security and Privacy](docs/06-security/DOC-009-security-privacy.md) |
| DOC-010 | [Testing and QA Plan](docs/07-quality/DOC-010-testing-qa.md) |
| DOC-011 | [Infrastructure and Deployment](docs/08-infrastructure/DOC-011-infrastructure-deployment.md) |
| DOC-012 | [Operations and Maintenance](docs/09-operations/DOC-012-operations-maintenance.md) |
| DOC-013 | [Product Roadmap](docs/11-roadmap/DOC-013-product-roadmap.md) |
| DOC-014 | [Requirements Traceability](docs/01-requirements/DOC-014-traceability-matrix.md) |
| DOC-015 | [Architecture Decision Records](docs/02-architecture/DOC-015-architecture-decisions.md) |
| DOC-016 | [Commercialization and Business Model](docs/10-business/DOC-016-commercialization.md) |
| DOC-017 | [Wrynch RC1 Codebase Audit](docs/07-quality/DOC-017-wrynch-codebase-audit.md) |

## Evidence and implementation status

This is a requirements and target-design baseline informed by product discussions and known project context. The Wrynch RC1 source-code audit is recorded separately in DOC-017. The audit is static and does not certify deployed infrastructure or live external integrations. Proposed endpoints and service-level objectives remain targets, not claims of implemented functionality.

Before launch, create an implementation inventory and update each requirement with evidence: repository path, migration, API route, test, screenshot, or production observation. Do not label a capability complete solely because it appears in this specification.

## Governance

Changes to product boundaries, data ownership, public API contracts, security posture, or release policy require an architecture decision record (ADR). Requirements should have stable IDs and traceable acceptance tests. See DOC-014 and DOC-015.
