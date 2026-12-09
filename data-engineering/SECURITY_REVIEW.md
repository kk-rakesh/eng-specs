---
name: data-engineering-security-review
description: "Security and privacy review of data pipelines, lakes and warehouses: access control, secrets, PII, encryption, lineage, retention and deletion, injection, supply chain. Use alongside data-engineering-cto-review."
---

# Data engineering security review

Cite `file:line` or design section, the exploit or leak path, severity (Critical/High/Medium/Low) and a fix. Trace sensitive data from source to every copy; do not pattern-match.

## Checks
1. **Access control.** Least privilege per pipeline, job and human. No shared admin credentials. Row, column or table-level policies on sensitive data. Service accounts scoped to the datasets they need. Access reviewed on a schedule.
2. **Secrets.** From a secret manager, never in code, DAGs, notebooks, configs, images or logs. Short-lived credentials (workload identity, STS) over static keys. Rotation path exists.
3. **PII and sensitive data.** Classified at ingestion and tagged in the catalog. Minimized: do not copy what is not needed. Masked, tokenized or hashed (salted) before gold unless required. Not present in logs, error messages, sample fixtures or test data.
4. **Encryption.** At rest (managed keys or CMK) and in transit (TLS). Buckets and topics not public. Block public access at the account level.
5. **Retention and deletion.** Retention per dataset. Deletion and consent-withdrawal requests (DPDP/GDPR) propagate to raw, silver, gold, backups, feature stores and derived extracts, with proof.
6. **Injection.** SQL built from parameters, never string concatenation of user or source values. Table and column names from allowlists. No `eval`/`exec` of data-supplied code. Safe deserialization (no pickle from untrusted sources).
7. **Ingestion trust.** Treat source data and files as untrusted: size limits, schema validation, zip-slip and path traversal checks, no formula or script execution from cells.
8. **Egress.** Exports, share links and reverse-ETL destinations approved and logged. Signed URLs short-lived. No data to personal accounts or unvetted SaaS.
9. **Audit and lineage.** Reads of sensitive tables are audit-logged. Lineage shows where PII flows. Admin actions logged and alerted.
10. **Supply chain.** Pinned dependencies and lockfile, vulnerability scan (`pip-audit`, `trivy`), vetted base images, non-root containers, minimal images. CI secrets scoped. Third-party connectors reviewed.
11. **Environments.** No production data in dev or test unless masked. Separate accounts or projects per environment.
12. **Multi-tenant data.** Tenant ID enforced in every query path and policy. Test for cross-tenant reads.

## Output
Verdict (Pass / Pass with fixes / Fail), then Critical/High findings first, each with leak path and fix, then Medium/Low, then questions. Say what could not be verified.
