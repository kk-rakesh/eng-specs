---
name: data-analytics-security-review
description: "Security and privacy review of analytics work: warehouse access, BI tool permissions, shared links and exports, PII in reports, small-cell disclosure, SQL injection, embedded analytics, audit. Use alongside data-analytics-cto-review."
---

# Data analytics security review

Cite `file:line`, dashboard element or doc section, the exposure path, severity (Critical/High/Medium/Low) and a fix. Trace sensitive data from the warehouse to every screen, export and share; do not pattern-match.

## Checks
1. **Warehouse and BI access.** Role-based, least privilege. Analysts read curated marts, not raw. No shared accounts. Service accounts for BI tools scoped to what dashboards need. Access reviews on a schedule and on role change.
2. **Row and column security.** Sensitive columns (PII, salary, health, financial) masked or hidden by policy. Row-level security by region, tenant or team enforced in the warehouse or semantic layer, not only by dashboard filters that users can remove.
3. **Small-cell disclosure.** Suppress or aggregate groups below a minimum size so individuals cannot be identified, including by differencing two reports.
4. **Sharing and exports.** Public or "anyone with the link" sharing disabled for sensitive content. Links expire. CSV and API exports limited by role and logged. No data pasted into chat, email or slides without need. Screenshots checked for PII.
5. **PII in analyses.** Use pseudonymous IDs where possible. Hash with a salt, not plain MD5 of email or phone. Remove PII from notebooks, saved queries, query names, dashboard descriptions and tickets.
6. **SQL injection and parameters.** Dashboard filters and parameters bound as parameters, never concatenated. Custom SQL fields and embedded analytics validate inputs. Table and column names from allowlists.
7. **Embedded and customer-facing analytics.** Tenant ID enforced server-side, signed embed tokens with short expiry, tested for cross-tenant access, no secrets in client code.
8. **Credentials.** Warehouse credentials in a secret manager, never in notebooks, BI connection strings shared in chat, or repos. Rotate on staff change.
9. **Retention and deletion.** Extracts, caches and saved results follow dataset retention. Deletion requests (DPDP/GDPR) reach extracts and exported files where feasible.
10. **Audit.** Query and access logs for sensitive tables retained and reviewed. Alerts on bulk export or unusual access.
11. **Third-party tools.** BI and data tools reviewed (vendor security, data residency, SSO, SCIM). No data to unapproved SaaS or AI tools. Where AI assistants query data, they use the user's permissions and do not send sensitive data to unvetted services.
12. **Integrity.** Who can edit metric definitions and certified dashboards. Changes reviewed and logged, so numbers cannot be altered silently.

## Output
Verdict (Pass / Pass with fixes / Fail), then Critical/High findings first, each with exposure path and fix, then Medium/Low, then questions. Say what could not be verified.
