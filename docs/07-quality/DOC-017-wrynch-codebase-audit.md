# DOC-017 — Wrynch RC1 Codebase Audit

**Audit date:** 2026-12-22  
**Target:** [wrynchdev/Wrynch-RC1](https://github.com/wrynchdev/Wrynch-RC1)  
**Branch reviewed:** `main`  
**Reviewed commit:** `f1c6c57726561a17938689258ae3564175f8a026`  
**Method:** Static source, migration, test, workflow, branch, and pull-request review through GitHub. No source files were changed.

## 1. Executive assessment

Wrynch RC1 is a substantial working product implementation, not merely a prototype. The codebase includes a React/TypeScript web application, native SwiftUI technician app, Supabase database and security-definer RPC architecture, vehicle/component ontology, AI-assisted inspection workflow, customer reporting, declined-work follow-up, shop analytics, training-data workflow, and a Tekmetric adapter.

The core product direction is coherent: component-level inspection records, shop-configurable rating rules, human review of AI output, and a customer report that is intended to expose only approved content. The database is the primary enforcement layer for shop roles and inspection state.

**Current assessment: feature-rich release candidate; not launch-ready without remediation and integration validation.** The most important blockers are:
1. Report delivery authorization is checked after the external SMS/email send, not before.
2. VKNG integration is coupled directly to VKNG Supabase RPCs and a service-role credential, rather than a public VKNG API.
3. Customer approval writes are not constrained to components actually presented for approval in the report.
4. The open ontology and security pull requests contain material corrections but have not been merged or rebased onto the current main branch.
5. The VKNG integration is currently primarily a one-way write/sync path; Wrynch does not yet consume VKNG component-history intelligence in its inspection workflow.

This is a static code audit. It does not certify the deployed Supabase project, Vercel environment, live provider credentials, live Tekmetric connectivity, or live VKNG behavior.

## 2. Scope and repository identity

The reviewed repository is `wrynchdev/Wrynch-RC1`, not the older `wrynchdev/Wrynch` repository and not the empty `Wrynch-2.0` repository. The reviewed main commit was pushed on 2026-12-09.

The main branch contains approximately 197 tracked tree entries, including:
- `src/`: React UI, domain rules, state management, generated ontology.
- `server/`: API routes, AI provider calls, VIN decode, Tekmetric and VKNG adapters.
- `supabase/migrations/`: schema, business rules, row-level security, and RPC functions.
- `ios/`: SwiftUI client and shared TypeScript/JavaScript domain bridge.
- `ontology/`: source workbook and Python catalog-generation pipeline.
- `training/`: dataset/model training scripts.
- `tests/` and `supabase/tests/`: browser, server, domain, and database tests.

## 3. Implemented capabilities found in source

These capabilities are present in the reviewed source. Their live production operation still requires environment and runtime validation.

| Area | Source-level implementation |
|---|---|
| Identity and shops | Supabase authentication, shop membership, owner/advisor/technician roles, invitations, multiple shop memberships, pilot application and approval flow |
| Vehicle intake | VIN decoding, customer and vehicle records, vehicle configuration confirmation |
| Inspection setup | Versioned templates, configurable stages/points/components, versioned shop rating thresholds, platform/template check disabling |
| Technician workflow | Inspection start, component-level checks, numeric measurements, OK/Monitor/Immediate ratings, DTC entry, not-inspected reasons, photos and component placement |
| AI assistance | Photo sorting and component suggestions, candidate findings, AI wording/point summaries, voice transcription, optional part detector |
| Human review | Technician review of AI findings and photo placement; advisor review/approval of customer-facing notes |
| Advisor workflow | Inspection summary, component history within Wrynch, estimate lines, customer report preview and sending, reopening for technician work |
| Customer workflow | Token-based report access and approval controls |
| Follow-up | Declined-work tracking, due/upcoming/booked/closed states, later-visit recovery logic |
| Analytics | Shop dashboard, approval baseline, technician statistics and inspection timing |
| AI key management | Shop-owned Anthropic/OpenAI keys encrypted server-side with AES-GCM and shop-bound additional authenticated data |
| Training | Shop opt-in for confirmed photos, staff-only labeling, YOLO manifest export, training script |
| External shop system | Tekmetric repair-order import and advisor export summary; the current code documents that automatic inspection write-back is not available |
| iOS | Native SwiftUI technician client using the same domain rules through the bridge |
| VKNG | Server-side vehicle resolution and batch observation write using stable Wrynch observation IDs |

## 4. Explicitly not built or incomplete

The repository README explicitly lists payments, appointment scheduling, push notifications, offline capture, multi-location reporting, non-Tekmetric shop-management integrations, and changing a template after an inspection has started as not built.

Other incomplete areas found during review:
- VKNG is not yet a standalone public API integration from Wrynch's perspective.
- VKNG component history is exposed in the adapter interface, but no Wrynch API route or UI workflow was found that retrieves and displays it. Wrynch's existing vehicle/component history is sourced from Wrynch records.
- VKNG sync has a manual retry endpoint and advisor button, but no durable background outbox/retry queue.
- VKNG component mapping is a static `VKNG_COMPONENT_MAP_JSON` environment variable rather than a governed, versioned mapping/identity workflow.
- AI training scripts and dataset export exist, but model evaluation, deployment governance, drift monitoring, and validated production performance are not established by this repository review.
- Tekmetric export currently prepares text for the advisor to paste; it does not write inspection points or photos into Tekmetric.
- Customer/advisor functions remain web-based; the native iOS README scopes the iOS app to technician work.

## 5. Findings

### WRY-SEC-001 — Report delivery can occur before role authorization

**Severity:** High  
**Status:** Present on reviewed main  
**Evidence:** `server/routes.ts` (`sendReport`); `supabase/migrations/20260926000000_core.sql` (`mark_sent`).

The current route sends the SMS or email first, then calls `mark_sent`. The database function `mark_sent` restricts the operation to owner/advisor roles. A technician who calls the API directly can therefore cause an external message containing the customer report link to be sent before the database rejects the status update.

The UI hides the send action from technicians, but that is not an authorization boundary.

**Recommended fix:** Merge the pre-send database authorization check `assert_report_sender` from PR #52, retain the database check at `mark_sent`, validate channel and payload, and keep server-side rate limiting. Add an end-to-end test proving a technician request sends no SMS/email and records no delivery.

### WRY-SEC-002 — Customer approval endpoint accepts components not shown for approval

**Severity:** Medium  
**Status:** Present on reviewed main  
**Evidence:** `supabase/migrations/20260926000000_core.sql`, `customer_set_approval`.

The customer approval function resolves the supplied component key against any component instance on the vehicle. It does not verify that the component is part of the sent inspection's displayed Monitor/Immediate work or an estimate line shown to the customer. A person holding a valid report token can call the endpoint with a different vehicle component key and create an approval that was not actually presented in the report.

**Recommended fix:** Restrict approvals to the set of components represented by eligible findings/estimate items in the specific sent inspection. Validate both approve and revoke operations against that set. Add database tests for hidden, OK-rated, unknown, and non-report components.

### WRY-SEC-003 — Customer report payload includes internal AI metadata

**Severity:** Low / privacy and trust hardening  
**Status:** Present in database response shape on reviewed main  
**Evidence:** `inspection_doc(p_id, p_customer)` in `supabase/migrations/20260926000000_core.sql`.

The customer-mode JSON still includes finding confidence, rationale, and AI-original metadata even though the UI may not render those fields. This unnecessarily exposes internal model metadata through the customer report API.

**Recommended fix:** Omit internal AI confidence, rationale, and original suggestion fields from the customer response at the database projection layer, not merely in the UI.

### WRY-SEC-004 — Per-instance rate limiting is not a durable global limit

**Severity:** Medium  
**Status:** Present on reviewed main  
**Evidence:** `server/lib.ts`, `rateLimit`.

The rate limiter stores counters in an in-memory map per server instance. Its own comment correctly describes it as a speed bump rather than a wall. Serverless scaling, cold starts, and multiple instances can bypass a global limit. The current public AI template routes use this mechanism.

**Recommended fix:** Use a shared atomic limiter (database/Redis/provider gateway) for public AI usage and costly authenticated actions. Apply quotas per user/shop/API credential as well as per IP. Treat forwarded IP headers as trusted only when supplied by the hosting platform.

### WRY-SEC-005 — Session tokens are stored in a JavaScript-readable parent-domain cookie

**Severity:** Medium  
**Status:** Design trade-off requiring mitigation  
**Evidence:** `src/state/remote.ts`, `shared.set` and session persistence.

The web client stores access and refresh tokens in a cookie scoped to the parent app domain so sign-in can be shared across shop subdomains. The cookie is set by JavaScript and therefore cannot be HttpOnly. A cross-site scripting flaw on any in-scope subdomain could expose the shared session tokens.

**Recommended fix:** Evaluate a server-managed HttpOnly/Secure/SameSite session with a backend-for-frontend or centralized authentication domain. If the current model is retained, document the trust boundary, shorten token exposure where feasible, and enforce strict content security policy and subdomain governance.

### WRY-SEC-006 — Missing request timeouts on several external calls

**Severity:** Medium  
**Status:** Present on reviewed main  
**Evidence:** `server/lib.ts`, `server/tekmetric.ts`, and `server/routes.ts`.

The reviewed main code does not consistently apply abort timeouts to Supabase RPC/storage, VIN, Tekmetric, Twilio, and Resend requests. Slow upstreams can consume serverless execution time and leave users waiting.

**Recommended fix:** Apply bounded request timeouts, safe retry policy for idempotent operations, and clear timeout errors. PR #52 includes several timeout changes, but those changes need to be rebased and retested.

### WRY-DATA-001 — Main branch catalog does not enforce per-check finding applicability

**Severity:** High for inspection correctness; launch blocker for catalog confidence  
**Status:** Addressed in an open PR, not present on reviewed main  
**Evidence:** `supabase/migrations/20261015000000_check_findings_and_report_notes.sql`; [PR #48](https://github.com/wrynchdev/Wrynch-RC1/pull/48).

The current database validation for `set_check_findings` validates that a finding belongs to the component class, but does not validate that the finding is offered by the particular check being rated. The client domain code similarly falls back to all class findings when a non-visual check has no `failFindings` mapping. This can allow a finding to be attached to a check that does not establish that condition.

PR #48 adds per-check finding applicability, catalog validation, and ontology corrections. Its description reports that 62 part/finding combinations previously had findings not offered by any check and includes additional check-specific corrections.

**Recommended fix:** Rebase and merge PR #48 after reviewing generated catalog migration behavior. Confirm each class/check/finding mapping with automotive domain review. Run the full catalog-generation parity test, database rules, domain tests, iOS bridge tests, and browser E2E tests after merge.

### WRY-VKG-001 — Current Wrynch-to-VKNG adapter bypasses the intended public API boundary

**Severity:** High architectural blocker  
**Status:** Present on reviewed main  
**Evidence:** `server/vkngAdapter.ts`, `server/routes.ts`, `docs/VKNG_INTEGRATION.md`.

Wrynch currently connects to VKNG through Supabase REST RPC endpoints using `VKNG_SUPABASE_URL` and `VKNG_SUPABASE_SERVICE_ROLE_KEY`. This is a direct dependency on VKNG's Supabase project and internal RPC names, not an independent public VKNG API. It couples Wrynch deployments to VKNG database/RPC implementation and gives Wrynch a privileged credential in VKNG's data plane.

**Recommended fix:** Implement a VKNG-owned, versioned HTTPS API with consumer-scoped credentials. Replace the Supabase RPC adapter with an HTTP client using OpenAPI-defined contracts, stable error envelopes, idempotency, quotas, timeouts, and version negotiation. Keep all VKNG secrets server-side. Do not expose VKNG database details to Wrynch.

### WRY-VKG-002 — VKNG integration is mostly one-way and does not yet enrich Wrynch history

**Severity:** High product gap against the intended integration value  
**Status:** Partial  
**Evidence:** `src/domain/vkngIntegration.ts`, `server/vkngAdapter.ts`, `server/routes.ts`, `src/ui/advisor.tsx`, `src/state/store.ts`.

Wrynch projects reviewed inspection results/findings into VKNG. The adapter interface includes `getComponentHistory`, but no route or Wrynch UI/store usage was found that calls it. The advisor's vehicle history is loaded from Wrynch's own `get_vehicle_history` database function. Therefore VKNG is currently receiving selected Wrynch observations rather than actively supplying canonical component history or intelligence back into the technician/advisor workflow.

**Recommended fix:** Define concrete read use cases and endpoints: canonical vehicle resolution, configuration-aware component graph, component identity resolution, fitment/compatibility, and evidence-backed component history. Add a Wrynch server adapter and UI surfaces that clearly distinguish shop-observed history from VKNG-sourced knowledge.

### WRY-VKG-003 — VKNG sync is allowed before the customer report is sent and has no durable retry queue

**Severity:** Medium  
**Status:** Present on reviewed main; partially addressed in open PR #52  
**Evidence:** `syncInspectionToVkng` in `server/routes.ts`; `src/domain/vkngIntegration.ts`; `docs/VKNG_INTEGRATION.md`.

The current sync guard accepts both `submitted` and `sent` inspections. A submitted inspection can still be reopened and changed, so VKNG may receive observations before the report is final with the customer. The integration documentation also confirms that a failed automatic sync is not queued; the advisor must retry manually.

**Recommended fix:** Restrict synchronization to a final, customer-sent report or define a versioned correction/retraction model. Add a durable outbox with idempotent delivery, retry/backoff, dead-letter review, and reconciliation. PR #52 changes the status requirement to `sent`; verify that change after rebase.

### WRY-OPS-001 — No dependency lockfile

**Severity:** Medium  
**Status:** Present on reviewed main  
**Evidence:** Repository tree and `package.json`; no `package-lock.json` is tracked.

The project uses semver ranges and CI runs `npm install`. Without a committed lockfile, dependency resolution can vary between builds.

**Recommended fix:** Generate and commit a reviewed lockfile in a network-enabled environment, then use `npm ci` in CI and deployment. Review dependency updates through controlled pull requests.

### WRY-OPS-002 — Main branch protection is disabled and important PRs are stale

**Severity:** Medium  
**Status:** Present at audit time  
**Evidence:** GitHub branch metadata and PR comparison.

The `main` branch is reported as unprotected. PR #48 and PR #52 remain open. Both branches diverged from current main and are three commits behind it. Their checks passed on their October 11, 2026 heads, but they must be rebased and all checks rerun against the December main baseline.

**Recommended fix:** Rebase/merge PR #48 first, then rebase PR #52 as its migration sequence requires. Rerun CI and review the combined database migration order. Protect main with required CI checks, review requirements, and no force pushes.

## 6. Pull request disposition

| PR | Purpose | Current state | Audit recommendation |
|---|---|---|---|
| [#48](https://github.com/wrynchdev/Wrynch-RC1/pull/48) | Catalog 1.4.0; findings belong to the checks that offer them | Open; branch is 3 commits behind main; historical checks passed | Rebase onto current main, review catalog diff, rerun full CI, then merge |
| [#52](https://github.com/wrynchdev/Wrynch-RC1/pull/52) | Security hardening | Open; branch is 3 commits behind main; historical checks passed | Merge after #48 as its description requires; rebase, rerun full CI, and verify migration order |

The latest reviewed main commit has a successful GitHub Actions build check dated 2026-12-09. The CI workflow includes ontology generation parity, TypeScript typecheck, unit/server tests, database rules, production build, and browser E2E. A green check does not validate live provider credentials, production configuration, or live VKNG connectivity.

## 7. Recommended remediation order

### P0 — before production customer use
1. Rebase and merge #48; verify catalog correctness and all generated migrations.
2. Rebase and merge #52 after #48; verify owner/advisor pre-send authorization, customer approval scope, AI response minimization, global public AI quota, security headers, and request timeouts.
3. Replace direct VKNG Supabase RPC coupling with the independent VKNG public API.
4. Add VKNG finalization, durable outbox/retry, and reconciliation.
5. Perform live tenant-isolation, customer-report authorization, and external-send tests against a staging Supabase project.

### P1 — before broad launch
1. Complete VKNG read-side integration so canonical history and component intelligence are used by Wrynch.
2. Add dependency lockfile and switch to reproducible installs.
3. Protect main and enforce required CI.
4. Validate ontology mapping and check/finding semantics with automotive domain reviewers.
5. Establish AI evaluation sets, false-positive/false-negative thresholds, and model release/rollback controls.
6. Review session-token storage and cross-subdomain XSS exposure.

### P2 — product expansion
1. Offline capture and safe synchronization.
2. Multi-location reporting.
3. Additional shop-management integrations.
4. Payments, appointments, push notifications, and expanded customer communication.
5. Broader VKNG developer API, sandbox, consumer documentation, quotas, and analytics.

## 8. Test and audit limitations

- The source review used GitHub's repository content and metadata APIs; it did not clone or execute the repository in a local runtime.
- The latest main-branch CI check was observed as successful, but the audit did not independently rerun npm, database, browser, or iOS tests.
- VKNG adapter tests use mocked HTTP transport. They do not prove live VKNG project credentials, RPC/API permissions, canonical graph coverage, or production data correctness.
- The audit did not inspect deployed Vercel environment variables, Supabase policies in the live project, production logs, provider dashboards, or actual customer data.
- No Wrynch source code, database migration, deployment, or production configuration was modified during this audit.

## 9. Final verdict

Wrynch RC1 has a strong functional foundation and a meaningful amount of completed product work. The core inspection workflow, component-level rating model, human review gates, customer report, and shop follow-up features are represented in code and have a useful automated test structure.

It should not yet be treated as launch-ready. The report-send authorization ordering is the most urgent application security issue. The current VKNG Supabase RPC coupling is the largest architecture mismatch with the agreed independent-product strategy. The open catalog/security PRs should be reconciled with current main and tested before production decisions.

**Recommended next engineering milestone:** merge the catalog and security corrections, then implement the independent VKNG API boundary and end-to-end contract tests before adding further AI or predictive features.


---

## 10. Supplemental cross-repository and AI artifact review — 2026-12-22

### VKNG main-branch review

The independent repository [wrynchdev/VKNG](https://github.com/wrynchdev/VKNG) was reviewed at main commit `880036cd0e5b28cf992148a72c8e2d4bcacd6372` (2026-11-30). Its main tree contains 67 files. The package exports the domain modules through `src/index.ts`, including validation, fitment, graph, schema, semantic validation, condition, fitment engine, state history, provenance, mappings, diagnostics, ontology linting, vision, substitution, confidence, and the Wrynch integration contract. The main CI run for that commit completed successfully.

No obviously orphaned source module was identified from the reviewed export surface. A full local import-graph, coverage, and runtime reachability audit is still required before deleting any VKNG module.

### VKNG PR #4 — ontology browser and record-generated graph

[VKNG PR #4](https://github.com/wrynchdev/VKNG/pull/4) is open as of this supplemental review. Its CI run completed successfully on 2026-12-21. It adds:
- ontology browser for classes, properties, and relationship predicates;
- sample vehicle/component/inspection records;
- a graph generated from those records and typed relationships;
- tests for record-to-graph generation.

This work is not yet part of VKNG main. Review the PR's noted ontology-direction and modeling discrepancies before merging, especially the direction of `INSTALLED_ON` and the distinction between canonical ontology classes and record references. It supports the VKNG ontology visualization roadmap but is not itself proof of a complete populated production vehicle graph.

### AI artifact disposition

The source references reviewed confirm that the apparent AI candidates are active:
- `src/domain/aiStub.ts` is imported by the server AI module and the Wrynch client state store. Its deterministic photo analysis is used for demo/test mode, and its wording helper is also used by server-side AI wording validation/fallback.
- `server/detector.ts` is imported by `server/routes.ts`; the staff training-suggestion route uses the detector when configured and falls back to the AI path when unavailable.
- `src/ui/training.tsx` is routed by `src/ui/App.tsx` and invokes training queue, labeling, suggestion, and export actions.
- `src/domain/training.ts` provides the shared box/label/export types and helpers.
- `training/train.py` consumes the dataset export described in `training/README.md`.

**Disposition:** retain these files. The deterministic stub must remain clearly restricted to demo/test use and must never be represented as production vision inference. The offline training script is tooling, not a deployed model. No model weights or packaged production inference artifact were found in the Wrynch-RC1 main tree.

### Older Wrynch repository disposition

The separate [wrynchdev/Wrynch](https://github.com/wrynchdev/Wrynch) repository is a FastAPI/SQLAlchemy implementation last updated 2026-09-25, not the current TypeScript/Supabase RC1 codebase. Its tracked `test_wrynch.db` is explicitly selected by `tests/test_core.py`; it is not an unreferenced file. No cleanup was made there. Confirm whether this repository is to be archived or maintained before removing files or changing its test setup.

### Cross-repository roadmap update

| Stage | Updated status |
|---|---|
| Stage 0 — Discovery and baseline | Partially complete. Wrynch-RC1, VKNG, the older Wrynch prototype, and empty 2.0 repositories have been distinguished. Full local dependency/coverage and deployed-environment audits remain. |
| Stage 1 — Wrynch launch foundation | Substantially implemented in RC1, but not launch-certified. Catalog PR #48 and security PR #52 remain open; clean-checkout testing and production operations still need verification. |
| Stage 2 — VKNG integration foundation | Partially implemented through Supabase RPCs and migrations. The independent public versioned VKNG API remains the primary architecture gap. |
| Stage 3 — Intelligence and workflow maturity | Partially implemented. AI assistance and training-data workflow exist, but no validated deployed detector model was found. Component history and predictive workflow need end-to-end verification. |
| Stage 4 — Ecosystem and scale | Early/partial. Tekmetric support exists in Wrynch; VKNG's ontology browser/record-generated graph is proposed in open PR #4; public developer API, sandbox, SDKs, and broader consumer ecosystem remain outstanding. |

### Cleanup result

No application code was deleted in this audit. The review found no AI or source-code candidate that was demonstrably unreachable or unneeded. The next safe cleanup pass should run from local clean checkouts and include:
1. complete static import/reference graph, including dynamic imports and build-time entry points;
2. test and coverage execution;
3. generated-file and asset reference checks;
4. runtime route/feature reachability;
5. separate classification of production, demo, test, migration, seed, training, and historical source assets.

Only files that are both unreachable and not required by tests, migrations, tooling, deployment, documentation, or historical source-of-truth workflows should be removed.
