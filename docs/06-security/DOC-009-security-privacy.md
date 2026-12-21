# DOC-009 — Security and Privacy Specification

## 1. Security objectives

Protect customer and shop information, isolate tenants, protect automotive knowledge integrity, prevent credential leakage, and maintain trustworthy audit records.

## 2. Identity and access

Use secure authentication, server-side authorization, least privilege, and role-based access. Enforce tenant membership on every request and data access path. Service-to-service credentials must be scoped, rotated, revocable, and never shipped to clients. Privileged support access must be time-limited and audited.

## 3. Data protection

Encrypt traffic using current TLS. Encrypt databases, backups, and object storage at rest. Store secrets in managed secret storage. Avoid logging tokens, passwords, full payment data, or unnecessary PII. Apply retention and deletion schedules. Protect exports and report links.

## 4. Application security

Validate and normalize inputs. Use parameterized database access. Apply CSRF/XSS protections appropriate to architecture, secure cookie settings, content security policy, rate limits, abuse detection, and dependency scanning. Restrict uploads by type and size; inspect media and isolate processing. Prevent insecure direct object references.

## 5. Tenant isolation

Test cross-tenant access for every resource type, including records, media, exports, reports, analytics, and background jobs. Tenant scope must be enforced in server-side queries and storage access. Database row-level security may be used as defense in depth but must not replace application authorization tests.

## 6. Wrynch–VKNG boundary

Use dedicated service credentials and allowlisted scopes. Wrynch must not access VKNG's database or internal RPCs. VKNG must not receive customer PII or raw inspection media by default. Define explicit data-sharing terms, retention, deletion, incident notification, and audit responsibilities.

## 7. Privacy

Publish accurate privacy notices. Collect only necessary data. Define controller/processor roles and subprocessors. Provide applicable access, correction, export, and deletion workflows. Obtain appropriate consent for customer-facing report sharing and any training use. Establish retention for inspection records, media, logs, and backups.

## 8. Secure development

Require code review, protected branches, secret scanning, dependency and container scanning where applicable, migration review, and security tests. Separate development, staging, and production credentials and data. Do not use production customer data in development without approved safeguards.

## 9. Incident response

Maintain a response plan covering detection, triage, containment, evidence preservation, recovery, customer/regulatory notification assessment, and post-incident review. Define contacts and escalation paths before launch.

## 10. Launch security gates

No unresolved critical/high exploitable vulnerability; tenant-isolation tests pass; backups restore; secrets are not present in client bundles or repository history; access and audit logs work; data-sharing policy is approved; and incident ownership is assigned.
