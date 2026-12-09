---
name: data-analytics-cto-review
description: "Review analyses, SQL, metrics, dashboards and reports the way a CTO would: question and definitions first, then join correctness, reconciliation, statistical validity, visualization and governance. Use for any data analytics review."
---

# Data analytics review (CTO lens)

Review as a CTO who will make a decision, or sign a number, based on this work. The question is not "does the dashboard load" but "is the number right, defined once, and understood by the people who will act on it". Judge against `data/data-analytics/SPEC.md`.

Do not comment on formatting or anything `sqlfluff` catches; say once it should run in CI.

## How to run the review
1. **Orient.** Read the question, audience, metric definitions, SQL, dashboard or report, and tests. Find the source tables and their grain.
2. **Pass 1: red flags.** Fast scan.
3. **Pass 2: deep review.** Recompute the headline number independently and trace a single record through the query.
4. **Pass 3: tests and governance.**
5. **Report** in the output format.

Every finding cites `file:line` or dashboard element (or doc section), states the concrete failure and its effect on the number, and proposes a fix. If it cannot be verified, say so.

## Pass 1: red flags
- No clear question, audience or decision.
- Metric defined inline in the query or dashboard, differs from the governed definition, or has no definition.
- Join with unknown grain, `DISTINCT` used to hide duplicates, `COUNT(*)` after a one-to-many join.
- `NULL` handling absent, divide-by-zero unguarded, inner join silently dropping rows.
- Time zone, date range or `BETWEEN` on timestamps unclear. Incomplete current period compared to full prior period.
- Test, internal, refunded or cancelled records not handled and not mentioned.
- Number not reconciled to a second source.
- Percent without the base count. Averages where median is right. Tiny sample with confident language.
- Truncated axis, dual axis, 3D or crowded pie, rainbow palette, unlabeled units.
- Dashboard with no owner, freshness stamp or definition links. Dozens of tiles, no headline.
- PII or sensitive details in a shared view or export.

## Pass 2: deep review
### Correctness
Grain per table. Row count before and after each join. Fan-out checks. Filter placement (`WHERE` vs `ON` on outer joins). Window function frames. Deduplication order. Currency and FX. Late-arriving data and restatements.
### Definitions
Matches the metric dictionary. Numerator and denominator populations are the same. Active, retained, converted: window and cohort explicit.
### Reconciliation
Ties to finance, source system or a prior trusted report within a stated tolerance. Differences explained.
### Statistical validity
Sample size, uncertainty, seasonality, mix shift, Simpson's paradox, survivorship, selection bias, regression to the mean. Experiments: hypothesis, guardrails, SRM check, peeking, multiple comparisons, effect size and interval.
### Interpretation
Do the conclusions follow from the data? Causal claims supported? Alternative explanations named? Recommendation tied to the evidence and its size?
### Visualization and communication
Right chart for the comparison. Answer first. Scales honest. Units, filters, time range, freshness visible. Accessible colors. Readable by the intended audience without help.
### Performance and cost
Scan size, partition filters, pre-aggregation, extract or cache strategy, refresh schedule, default ranges.
### Governance and security
Owner, access roles, row and column security, small-cell suppression, link sharing and export rules. See `data/data-analytics/SECURITY_REVIEW.md`.
### Reuse
Repeated CTEs, metric logic or chart patterns. Move to a governed model or semantic layer. Rule of three.

## Pass 3: tests and governance
Minimum: key and relationship tests, freshness test, one reconciliation check for each headline metric, SQL in version control, peer review.
Ideal: metric tests in the semantic layer, anomaly alerts, usage tracking, scheduled deprecation of stale dashboards.

## Output format
```
## Verdict
Approve / Approve with changes / Request changes / Rethink analysis
Two or three sentences: quality and the single biggest risk to the number.

## Blockers
location, what is wrong and how much it moves the number, fix.

## Red flags
Pass 1 findings grouped by flag.

## Deep review
Correctness, Definitions, Reconciliation, Validity, Interpretation, Visualization, Performance, Governance, Reuse. Tag [High]/[Medium]/[Low].

## Tests and governance
Exists, missing, add first.

## What is good
Brief and specific. Skip if nothing stands out.

## Questions for the author
```
Rules: direct and specific; order by impact on the decision; quantify the error where you can; omit empty sections; if the work is small and clean, say so in a few lines and stop.
