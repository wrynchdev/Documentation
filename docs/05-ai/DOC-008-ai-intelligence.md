# DOC-008 — AI and Intelligence Specification

## 1. Scope

AI may assist with photo interpretation, text cleanup, voice transcription, component suggestion, and inspection summarization. VKNG may provide structured automotive context and evidence-backed reasoning. Neither AI nor VKNG should be represented as a substitute for technician inspection or OEM procedures.

## 2. Use cases

- Photo-based candidate detection of visible wear, damage, leaks, corrosion, or other supported conditions.
- Voice dictation converted to editable inspection notes.
- Suggested mapping from a finding to a canonical component.
- Plain-language rewrite of technician-approved findings.
- Inspection summary generation from verified findings.
- Knowledge-assisted component relationships and fitment lookup.
- Future predictive maintenance signals when validated data supports them.

## 3. Human-in-the-loop controls

Every AI-generated finding or diagnosis-like suggestion must be reviewed by an authorized human before becoming a verified finding or customer-facing recommendation. Users must be able to accept, edit, reject, and report errors. Preserve the original input and accepted output where lawful and necessary.

## 4. Evidence and uncertainty

Store model/provider, model version, prompt or pipeline version where appropriate, timestamp, input reference, output, confidence/uncertainty, and reviewer action. Do not equate model confidence with probability of mechanical failure unless calibrated and validated for that task. Do not infer hidden defects from images that cannot support the conclusion.

## 5. Data governance

Define lawful basis, consent, purpose limitation, retention, access, and opt-out before using customer or shop data for model training. Separate operational inference from training-data contribution. Remove or minimize PII. Do not send customer media to third-party AI providers without approved contractual and privacy controls.

## 6. Model lifecycle

- Define a task-specific dataset and labeling guide.
- Establish expert-reviewed ground truth.
- Split data to prevent vehicle, shop, or image leakage between train and test sets.
- Measure precision, recall, false-positive rate, calibration, and subgroup performance where applicable.
- Run offline evaluation and shadow testing before release.
- Version models and prompts.
- Monitor drift, user overrides, and error reports.
- Roll back when quality or safety thresholds fail.

## 7. Safety boundaries

AI output must not claim certainty where evidence is incomplete, prescribe unsafe repair procedures, or create an unsupported urgency rating. Customer-facing language must be traceable to technician-confirmed findings. Provide clear disclaimers for automated suggestions and route uncertain or safety-critical cases to qualified human review.

## 8. VKNG reasoning

VKNG reasoning must identify input assumptions, applicable configuration, evidence/provenance, ontology version, and uncertainty. Unsupported inference should return insufficient evidence rather than fabricate an answer. Reasoning outputs should be reproducible against recorded knowledge versions where feasible.
