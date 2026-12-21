# DOC-012 — Operations and Maintenance Manual

## 1. Operating model

Assign named owners for Wrynch application operations, VKNG API operations, data/ontology stewardship, security, customer support, and release approval. Each product has separate incident responsibility with a defined integration escalation path.

## 2. Daily/weekly checks

Daily:
- Review service health, error rates, latency, and failed jobs.
- Check backup completion and storage/database alerts.
- Review authentication anomalies and security alerts.
- Monitor VKNG integration failures and dead-letter queues.

Weekly:
- Review dependency and vulnerability alerts.
- Review API consumption, quotas, and unusual traffic.
- Check data quality and unresolved ontology conflicts.
- Review support issues and recurring workflow friction.

## 3. Incident severity

SEV-1: confirmed data exposure, widespread outage, or material data loss.  
SEV-2: major feature or integration outage with significant customer impact.  
SEV-3: limited degradation with workaround.  
SEV-4: routine defect or support request.

For each incident record timeline, impact, affected tenants/consumers, containment, root cause, recovery, communications, and corrective actions.

## 4. VKNG outage runbook

1. Confirm health and scope through monitoring.
2. Wrynch adapter opens circuit and stops aggressive retries.
3. Keep local inspection workflows available.
4. Mark enrichment as pending/unavailable.
5. Queue safe, idempotent requests within retention and size limits.
6. Notify operators and affected users when material.
7. After recovery, drain queue gradually and reconcile failures.
8. Review dead-letter messages and prevent duplicate observations.

## 5. Data correction

Correct customer/vehicle shop records through authorized Wrynch workflows. Correct canonical ontology assertions through VKNG's governed process with provenance and version history. Never edit VKNG knowledge directly through Wrynch.

## 6. Backup and restore

Define backup frequency, encryption, retention, access, and offsite/region strategy. Test restore on a schedule. Validate record counts, relationships, media references, and application usability. A backup is not considered valid until restore is demonstrated.

## 7. Maintenance

Apply security updates, rotate credentials, review logs and access, prune expired data under policy, and test integrations. Publish maintenance windows where customer impact is expected.

## 8. Support

Support staff must verify tenant identity and authorization before accessing records. Avoid requesting passwords or secrets. Record support actions and escalate suspected security incidents immediately.
