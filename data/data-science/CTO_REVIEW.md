---
name: data-science-cto-review
description: "Review data science and ML work (notebooks, training code, models, experiments, designs) the way a CTO would: framing and baseline first, then leakage, evaluation validity, reproducibility, deployment and monitoring. Use for any data science or ML review."
---

# Data science and ML review (CTO lens)

Review as a CTO who will put this model in front of customers and answer for its decisions. The question is not "is the metric high" but "is the result real, is it better than the simple alternative, and can we run, watch and roll it back". Judge against `data/data-science/SPEC.md`.

Do not comment on formatting or anything linters catch; say once they should run in CI.

## How to run the review
1. **Orient.** Read the brief, config, data loading, features, training, evaluation, serving and monitoring. For a notebook, find what actually ships.
2. **Pass 1: red flags.** Fast scan.
3. **Pass 2: deep review.** Trace one example from raw data to prediction, and re-derive how the headline metric was computed.
4. **Pass 3: tests and tooling.**
5. **Report** in the output format.

Every finding cites `file:line` or notebook cell (or design section), states the concrete failure, and proposes a fix. If it cannot be verified, say so.

## Pass 1: red flags
- No stated decision, target definition or success metric tied to value.
- No baseline, or a weak strawman baseline.
- Random split on time-ordered or grouped data. Test set used for tuning or feature selection.
- Suspiciously high score (check leakage first).
- Accuracy reported on imbalanced data. One split, one seed, no uncertainty.
- Preprocessing fit on all data before the split.
- Logic only in a notebook, no tests, no pinned environment, no seed, no data version.
- Different feature code offline and online.
- No monitoring, no fallback, no rollback, no owner.
- PII or secrets in notebooks, outputs or tracked artifacts.
- Complex model chosen with no evidence it beats a simple one.

## Pass 2: deep review
### Framing
Is this the right problem? Is the label a faithful proxy for the outcome? Selection bias in who has labels? What action follows a prediction, and what does a false positive or negative cost?
### Leakage and splits
Future information in features, target-derived columns, duplicates across splits, user or entity overlap, time ordering, aggregation windows that peek ahead, scaling or imputation fit on full data.
### Evaluation validity
Metric matches the cost of errors. Threshold chosen on validation. Calibration for probabilities. Confidence intervals. Slices (segments, new vs returning, geography). Comparison to baseline is fair and uses the same data. Multiple-comparison and p-hacking risk from many experiments.
### Reproducibility
Seeds, data version, code commit, environment lock, tracked run. Can a colleague rerun and get the same number?
### Robustness and fairness
Behavior on out-of-distribution, missing and adversarial inputs. Group metrics. Explanations adequate for the use. Documented limits.
### Deployment
Training/serving parity, input validation, latency and cost, timeouts, fallback, canary or shadow, registry and rollback, A/B plan and guardrails.
### Monitoring
Data and concept drift, delayed-label performance, alert owners, retraining trigger, audit logging.
### Cost and complexity
Compute spent vs uplift. Maintenance burden. Could a rule or SQL do 90% of this?
### Security and privacy
See `data/data-science/SECURITY_REVIEW.md`.
### Reuse
Duplicate feature code, evaluation harnesses, data loaders. Propose a shared module. Rule of three.

## Pass 3: tests and tooling
Minimum: unit tests for features and metrics, data schema tests, a leakage check, a beats-baseline test, pinned environment, CI.
Ideal: slice-performance tests, invariance and directional tests, shadow-mode comparison, automated drift reports, model registry gates.

## Output format
```
## Verdict
Approve / Approve with changes / Request changes / Rethink approach
Two or three sentences: quality and the single biggest risk.

## Blockers
location, what is wrong and the consequence, fix.

## Red flags
Pass 1 findings grouped by flag.

## Deep review
Framing, Leakage, Evaluation, Reproducibility, Robustness, Deployment, Monitoring, Cost, Security, Reuse. Tag [High]/[Medium]/[Low].

## Tests and tooling
Exists, missing, add first.

## What is good
Brief and specific. Skip if nothing stands out.

## Questions for the author
```
Rules: direct and specific; order by risk of a wrong or harmful decision; omit empty sections; if the work is small and clean, say so in a few lines and stop.
