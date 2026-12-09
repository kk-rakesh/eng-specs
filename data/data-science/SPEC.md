# Data science spec

## 1. Principles
- Start from the decision. Every project states the question, the decision it informs, the metric, and the baseline to beat.
- Reproducible by default. Same code, data version and seed give the same result.
- Simple first. A well-tuned baseline (rules, linear model, gradient boosting) before anything deep.
- A model is only useful in production. Plan serving, monitoring and retraining from day one.

## 2. Layout
```
src/<package>/       importable code: data, features, models, evaluation, serving
notebooks/           exploration only, numbered, cleared of outputs and secrets; no logic that ships
configs/             YAML per experiment: data version, features, params, seed
tests/               unit tests for features, metrics, preprocessing
reports/             experiment writeups and model cards
pipelines/           training and batch scoring entry points
Makefile  pyproject.toml  lockfile
```
Logic that matters moves from notebook to `src/` with tests. Notebooks are not deployed.

## 3. Problem framing
- Write a one-page brief: objective, target definition, population, success metric tied to business value, constraints (latency, cost, fairness, explainability), and what happens if the model is wrong.
- Define the baseline (current process or trivial model) and the minimum uplift worth shipping.

## 4. Data
- Version datasets (hash, snapshot ID or table version). Record in every experiment.
- Split correctly: by time for forecasting and anything with drift, by group (user, account) to prevent leakage, stratified when classes are rare. Test set is touched once.
- Leakage checks: no features computed with future information, no target-derived columns, no duplicates across splits.
- Handle missing values, outliers and label noise explicitly and document the choice. Check label quality on a sample by hand.
- Training/serving parity: the same feature code runs offline and online, or a feature store guarantees it.

## 5. Modeling
- Fixed seeds. Config-driven runs. Track params, metrics, data version, code commit and artifacts in an experiment tracker (MLflow or equivalent).
- Cross-validate or use a time-based backtest. Report mean and spread, not one lucky split.
- Tune on validation only. Cap the search budget and record it.
- Choose metrics that match the cost of errors (precision/recall at a threshold, PR-AUC for imbalance, MAE/MAPE/quantile loss for forecasts, calibration for probabilities). Accuracy alone is not enough.
- Compare to baseline with confidence intervals or a significance test. Slice metrics by key segments and check for regressions.

## 6. Evaluation and responsible use
- Error analysis: look at the worst misses, not only the aggregate.
- Fairness and bias check across relevant groups where the model affects people. Document findings and mitigations.
- Explainability suited to the use (feature importance, SHAP, reason codes). Do not ship what cannot be defended to the people it affects.
- Model card: purpose, data, metrics, limits, known failure modes, owner, review date.
- Online decisions need an A/B test or staged rollout with guardrail metrics before full launch.

## 7. Deployment
- Package model with its preprocessing in one versioned artifact. Pin library versions.
- Batch or online: state latency, throughput and cost budget. Load test online serving. Timeouts and a safe fallback (previous model or rule) when the model fails.
- Input validation on every request or batch. Reject or flag out-of-range and schema-violating inputs.
- Shadow or canary release, easy rollback, model registry with stage and approver.

## 8. Monitoring
- Data drift (feature distributions), concept drift (performance vs delayed labels), prediction distribution, null and out-of-range rates, latency, errors, cost.
- Alerts with thresholds and an owner. Retraining trigger and cadence defined. Log inputs, predictions and model version for audit and debugging, with PII controls.

## 9. Security and privacy
- Minimum data needed. PII removed or tokenized for training unless required. No secrets or customer data in notebooks, repos or tracked artifacts.
- Guard against prompt injection, data poisoning and model extraction where relevant. Follow `data/data-science/SECURITY_REVIEW.md`.

## 10. Tests
- Unit tests for feature functions, metric code and preprocessing (edge cases: empty, nulls, extremes, new categories).
- Data tests: schema, ranges, class balance, split leakage.
- Model tests: beats baseline, stable under seed change, minimum performance on key slices, invariance checks where known.
- Pipeline smoke test on a small sample. CI runs lint, types and tests.

## 11. Definition of done
Brief and baseline recorded, no leakage, reproducible run, uplift shown with uncertainty, slices and fairness checked, model card written, serving tested with fallback, monitoring and retraining defined, security review passed, CI green.

## Related
Upstream data: `data/data-engineering/SPEC.md`. Reviews: `data/data-science/CTO_REVIEW.md`, `data/data-science/SECURITY_REVIEW.md`. Metric definitions shared with `data/data-analytics/SPEC.md`. Do not flag: formatting caught by linters, "try a bigger model" without evidence.
