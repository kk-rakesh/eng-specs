# Data analytics spec

## 1. Principles
- Answer a question that drives a decision. State the question, the audience and the decision before opening a tool.
- One definition per metric, in one place. Two dashboards must never show two answers to the same question.
- Correct before pretty. Numbers are reconciled and sourced, then designed.
- Say how sure you are. Show uncertainty, sample size and caveats.

## 2. Layout
```
models/                SQL models (staging, intermediate, marts) with tests and docs
metrics/               governed metric and dimension definitions (semantic layer)
analyses/              ad hoc and recurring analyses, one folder each with README, SQL, notebook
dashboards/            dashboard definitions as code where the tool allows
docs/                  metric dictionary, data catalog notes, glossary
tests/                 data tests and metric reconciliation checks
Makefile  sqlfluff config  CI config
```

## 3. Metric definitions
- Each metric has: name, plain-language definition, formula, grain, filters, time zone, owner, source table, and known caveats.
- Examples of what must be explicit: "active user" window, "revenue" gross or net of refunds and tax, currency and FX date, fiscal vs calendar periods, how test and internal accounts are excluded.
- Changes to a definition are versioned and announced. Historical values are restated or flagged.

## 4. SQL rules
- Readable: CTEs with clear names, one purpose each, consistent style enforced by `sqlfluff`. Comments explain why, not what.
- Explicit columns, no `SELECT *` in marts. Filter early, on partition or date columns.
- Know the grain of every table before joining. Check join keys are unique on at least one side. Count rows before and after a join to catch fan-out.
- Handle `NULL` deliberately (`COALESCE`, `IS NOT DISTINCT FROM`). Use `COUNT(DISTINCT ...)` only on purpose.
- Dates: explicit time zone, half-open ranges (`>= start AND < end`), no `BETWEEN` on timestamps.
- Divide safely (`NULLIF`). Use decimals for money.

## 5. Analysis method
- Define population, time window, comparison group and unit of analysis up front.
- Check data first: row counts, nulls, duplicates, date coverage, outliers, recent pipeline failures.
- Separate observation from interpretation. Correlation is not cause; say what would test causality.
- Segment before concluding: Simpson's paradox, mix shifts, seasonality, one big customer.
- Experiments: pre-registered hypothesis, primary metric, guardrails, sample size or duration, no peeking, significance and effect size with intervals, check sample-ratio mismatch.
- Forecasts and targets carry a stated method and error band.

## 6. Dashboards and reports
- One audience and one job per dashboard. Lead with the answer: key number, trend vs target or prior period, then drill-down.
- Pick charts for the comparison: line for trend, bar for ranking, table for lookup. No dual axes, truncated bars, 3D or pie charts with many slices.
- Label units, time range, time zone, filters and data freshness on the page. Show "last updated".
- Use consistent colors, sorted categories, readable numbers (K/M/Cr as the audience expects), accessible contrast, mobile-friendly if used on phones.
- Every number links to its definition. Owner and contact on the page.
- Retire unused dashboards. Track usage.

## 7. Data quality and reconciliation
- Tests on models: unique and not-null keys, accepted values, relationships, freshness, row-count bounds.
- Reconcile headline metrics to the source system or finance totals on a schedule and document the tolerance.
- Alert when a metric moves outside its expected band, then check data quality before the business.

## 8. Performance and cost
- Pre-aggregate heavy queries into marts. Use extracts or caching for dashboards. Limit default date ranges.
- Watch query cost and runtime. Kill runaway queries. Tag by team.

## 9. Security and privacy
- Access by role. Row and column-level security for sensitive data. Aggregate or suppress small cells to avoid identifying individuals.
- No PII in screenshots, shared links, exports, slides or chat. Shared links expire. Follow `data/data-analytics/SECURITY_REVIEW.md`.

## 10. Reproducibility and review
- Analyses are rerunnable from a README: inputs, query, parameters, environment, date run.
- Peer review for any number that goes to leadership, a customer or a regulator: SQL, definitions, filters, sanity check against an independent number.
- Keep SQL and notebooks in version control.

## 11. Definition of done
Question and audience stated, metrics from the governed definitions, joins checked for fan-out, reconciled to a second source, caveats and uncertainty shown, chart choices defensible, freshness and owner visible, access and PII checked, reviewed.

## Related
Upstream data: `data/data-engineering/SPEC.md`. Reviews: `data/data-analytics/CTO_REVIEW.md`, `data/data-analytics/SECURITY_REVIEW.md`. Modeling work: `data/data-science/SPEC.md`. Do not flag: formatting caught by `sqlfluff`, color taste with no accuracy or accessibility impact.
