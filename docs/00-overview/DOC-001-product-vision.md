# DOC-001 — Product Vision and Strategy

**Status:** Baseline / proposed target  
**Owner:** Product  
**Applies to:** Wrynch and VKNG

## 1. Vision

Wrynch helps automotive repair businesses perform consistent, evidence-backed inspections, communicate vehicle condition clearly, and convert inspection findings into informed customer decisions and durable service history.

VKNG provides the automotive intelligence foundation that software products can use to identify vehicles and components, understand their relationships, interpret observations, and retrieve evidence-backed automotive knowledge.

The products are independent. Wrynch is a customer-facing workflow application; VKNG is a reusable intelligence service with its own product roadmap and API.

## 2. Problem

Repair facilities often rely on disconnected inspection forms, technician memory, photographs, free-text notes, and separate shop-management systems. This can create inconsistent inspections, weak documentation, difficult customer explanations, fragmented history, and missed follow-up opportunities.

Automotive data is also structurally difficult: a component name may vary by manufacturer, model, year, trim, engine, configuration, or market. Component fitment and relationships require a canonical, versioned knowledge model rather than ad hoc labels embedded in an individual shop application.

## 3. Product value

### Wrynch
- Standardize multi-point digital vehicle inspections.
- Make findings understandable through condition ratings, notes, and visual evidence.
- Support technician workflows from vehicle intake through inspection completion.
- Present inspection results and recommended work to customers.
- Record approvals, declines, and follow-up history.
- Provide shop-level visibility into inspection activity and outcomes.
- Use VKNG intelligence without coupling Wrynch to VKNG internals.

### VKNG
- Maintain canonical vehicle and component concepts.
- Represent component hierarchies and relationships.
- Resolve vehicle configurations and component identities.
- Support fitment, substitution, and compatibility evaluation where evidence exists.
- Associate observations and claims with provenance, confidence, and time.
- Expose stable APIs for Wrynch and future third-party consumers.

## 4. Product principles

1. **Evidence before assertion.** AI suggestions and intelligence results must expose supporting evidence and uncertainty.
2. **Human accountability.** A technician or authorized user confirms inspection findings and customer-facing recommendations.
3. **Independent products.** VKNG can operate, version, and serve consumers without Wrynch.
4. **API boundary.** Wrynch integrates with VKNG only through documented, authenticated APIs.
5. **Graceful degradation.** A VKNG outage must not prevent core inspection capture and completion.
6. **Tenant isolation.** A shop must not access another shop's data.
7. **Traceability.** Findings, approvals, changes, and AI-assisted decisions must be attributable.
8. **Incremental delivery.** Preserve verified RC functionality; replace components only where evidence justifies it.

## 5. Users and stakeholders

- Shop owner / administrator: configures the facility, staff, templates, integrations, and reporting.
- Service advisor: reviews findings, prepares customer presentations, and records decisions.
- Technician / inspector: performs inspections and captures findings and evidence.
- Customer: views inspection results and responds to recommendations.
- Platform operator: manages service health, support, and platform configuration.
- VKNG data steward: manages ontology quality, source provenance, and release governance.
- Integration developer: consumes VKNG APIs under scoped credentials.

## 6. Strategic positioning

Wrynch should compete on inspection quality, customer clarity, workflow efficiency, and structured vehicle history—not simply on digitizing a paper checklist. VKNG's differentiated asset is the structured automotive intelligence layer and its reusable API.

Potential later capabilities include component-level longitudinal history, predictive maintenance signals, AI-assisted photo interpretation, voice-to-finding capture, third-party shop-management integrations, and a VKNG developer ecosystem. These are roadmap concepts until implemented and validated.

## 7. Success measures

Establish measured baselines before setting launch targets:
- Inspection completion rate and median inspection duration.
- Percentage of findings with required evidence and complete metadata.
- Customer report delivery and viewing rates.
- Approval / decline capture completeness.
- Repeat-work and declined-work follow-up conversion.
- Technician adoption and weekly active shop usage.
- VKNG API availability, latency, error rate, and successful vehicle/component resolution.
- Data quality: unresolved identities, conflicting assertions, provenance coverage, and correction rate.

## 8. Scope boundaries

Wrynch owns shop workflows and tenant business records. VKNG owns canonical automotive intelligence. Neither product may silently become the system of record for the other's domain. Customer payment processing, parts ordering, repair execution, OEM-authorized diagnosis, and guaranteed predictive outcomes are out of scope unless separately specified and legally/commercially validated.
