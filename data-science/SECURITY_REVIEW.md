---
name: data-science-security-review
description: "Security and privacy review of data science and ML systems: training data, notebooks, model artifacts, serving APIs, LLM features, poisoning, extraction, privacy leakage, supply chain. Use alongside data-science-cto-review."
---

# Data science and ML security review

Cite `file:line`, notebook cell or design section, the attack or leak path, severity (Critical/High/Medium/Low) and a fix. Trace data and artifacts end to end; do not pattern-match.

## Checks
1. **Training data privacy.** Minimum necessary data. PII removed, tokenized or aggregated. Legal basis and consent for the purpose (DPDP/GDPR). Deletion requests reach training sets, features and retrained models on a defined schedule.
2. **Notebooks and workspaces.** No secrets, tokens, customer data or PII in code, outputs, cell history or shared links. Outputs cleared before commit. Access to notebook servers authenticated and scoped; no public endpoints.
3. **Secrets and access.** Credentials from a secret manager, short-lived. Least-privilege access to data stores and registries. Separate dev and prod data; no prod data on laptops.
4. **Unsafe deserialization.** `pickle`, `joblib`, `torch.load` and similar execute code. Load only artifacts from trusted, signed sources. Prefer safe formats (safetensors, ONNX). Never load user-supplied model files.
5. **Data poisoning and label integrity.** Provenance of training data and labels. Validation of external and user-contributed data. Outlier and anomaly checks before training. Review of changes to training sets.
6. **Model extraction and inversion.** Rate limit and authenticate prediction APIs. Limit output detail (no raw logits or full probability vectors unless needed). Monitor for systematic probing. Assess membership inference and memorization for models trained on sensitive data.
7. **Adversarial inputs.** Input validation and range checks. Behavior tested on malformed, extreme and crafted inputs. Safe fallback when input is out of distribution.
8. **LLM features.** Treat prompts, retrieved documents, tool outputs and user text as untrusted. Defend against prompt injection. Tools run with least privilege and require confirmation for side effects. No secrets or other users' data in prompts or context. Output filtered before use in code, SQL, HTML or shell. Log and cap cost and tokens.
9. **Serving API.** Authn and authz on every endpoint, request size limits, timeouts, schema validation, no stack traces to clients, tenant isolation in features and caches.
10. **Artifact integrity.** Models and datasets stored with hashes, signed where possible, in access-controlled registries. Promotion to prod needs an approver. Rollback tested.
11. **Supply chain.** Pinned dependencies and lockfile, vulnerability scan, vetted base images, no unreviewed packages or pretrained weights from unknown sources. Check licenses of data and models.
12. **Logging.** Prediction logs hold model version and request ID, not raw PII. Retention bounded. Audit of access to training data and models.

## Output
Verdict (Pass / Pass with fixes / Fail), then Critical/High findings first, each with attack or leak path and fix, then Medium/Low, then questions. Say what could not be verified.
