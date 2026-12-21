# DOC-007 — UX/UI Design Specification

## 1. Experience goals

Wrynch must make inspections faster to complete, easier to review, and clearer for customers. Interfaces should be optimized for technicians working around vehicles, often on tablets or phones, with variable connectivity and limited time.

## 2. Primary workflows

1. Sign in and select shop / work context.
2. Find or create customer and vehicle.
3. Start an inspection from a template.
4. Work through inspection items.
5. Record condition, notes, photos, and component association.
6. Review findings and resolve missing information.
7. Generate and present customer report.
8. Capture approval, decline, or defer decisions.
9. View history and schedule follow-up.

## 3. Staff interface

- Persistent indication of active shop and user.
- Clear inspection progress and incomplete-item count.
- Large, touch-friendly controls for condition ratings.
- Fast photo capture/upload with visible upload state.
- Autosave indicator and recovery from interrupted sessions.
- Draft/internal notes clearly separated from customer-visible text.
- Accessible validation errors next to the affected field.
- Explicit confirmation for destructive or irreversible actions.
- No hidden dependency on VKNG for core inspection actions.

## 4. Customer report

The report should identify the vehicle, inspection date, facility, findings, condition ratings, evidence, and recommendations. Use plain language and explain urgency without overstating risk. Show what was inspected and what was not inspected. Distinguish observed condition from recommended service. Present approval/decline/defer controls only when the report and user session authorize them.

## 5. Intelligence presentation

VKNG-derived information should be labeled as reference context, with source/version where useful. Ambiguous vehicle or component matches require user confirmation. AI-generated interpretations must be labeled as suggestions and remain editable. Confidence scores should not be displayed without explanation and calibration.

## 6. Accessibility and responsive design

Target WCAG 2.2 AA. Support keyboard navigation, visible focus, semantic labels, adequate contrast, screen-reader status announcements, reduced-motion preferences, and scalable text. Test common mobile/tablet widths and landscape use.

## 7. Design system

Define tokens for typography, spacing, color, elevation, status, and interaction. Use consistent semantic status colors but never rely on color alone. Establish reusable components for inspection cards, condition controls, media capture, finding summaries, report sections, decision controls, empty states, loading states, and error states.

## 8. UX validation

Conduct task-based usability tests with technicians, advisors, and customers. Measure task completion, time, errors, comprehension, and recovery from poor connectivity. Validate the actual RC before redesigning; retain familiar and effective patterns unless testing identifies a problem.
