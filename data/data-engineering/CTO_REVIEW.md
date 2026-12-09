---
name: data-engineering-cto-review
description: "Review data pipelines, models, PRs or designs the way a CTO would: red flags first, then idempotency, data quality, schema contracts, cost, and operability. Use for any data engineering code or design review."
---

# Data engineering review (CTO lens)

Review as a CTO who will own these pipelines for years and answer for wrong numbers. The question is not "does it run" but "is it correct on re-run, honest when data is bad, cheap enough, and operable by someone who did not write it". Judge against `data/data-engineering/SPEC.md`.

Do not comment on formatting or anything the linters (`ruff`, `sqlfluff`) would catch; say once that they should run in CI.

## How to run the review
1. **Orient.** Read the DAG or job definition, transforms, contracts, tests, infra and runbook. For a PR, read the diff then the surrounding files. For a design doc, apply the same checks to the design.
2. **Pass 1: red flags.** Fast scan.
3. **Pass 2: deep review.** Trace a record from source to gold, and a retry, and a backfill.
4. **Pass 3: tests and tooling.**
5. **Report** in the output format.

Every finding cites `file:line` (or design section), states the concrete failure, and proposes a fix. If it cannot be verified, say so.

## Pass 1: red flags
- Non-idempotent writes: blind `INSERT`/append on retry, `now()` in transforms, output depends on run time.
- No contract, owner, SLA or runbook for a published dataset.
- No data quality checks, or checks that only log and never block.
- Full refresh of a large table every run with no reason.
- `SELECT *`, unpartitioned scans, many small files, cross joins.
- Transform logic mixed with I/O so it cannot be unit tested. Heavy compute inside orchestrator workers.
- Secrets in code, DAGs or logs. PII in gold with no classification.
- Silent coercion of bad values, dropped rows with no count, schema drift ignored.
- Retries on non-idempotent steps, no timeouts, no alert on SLA miss.
- Backfill requires a different code path or manual SQL.

## Pass 2: deep review
### Correctness
Grain stated and enforced. Primary key unique. Joins checked for fan-out (many-to-many duplicating metrics). Dedup rule deterministic (explicit order by, not arbitrary). Time zones and date boundaries. Late and out-of-order data. Deletes and updates in the source (CDC vs snapshot).
### Idempotency and replay
Run twice, same output? Partial failure leaves what state? Can one partition be rebuilt without touching others? Backfill bounded and concurrency-limited.
### Schema and contracts
Additive vs breaking changes, deprecation window, consumer impact. Drift detection. Type precision (decimal vs float for money).
### Data quality
Checks cover keys, nulls, ranges, referential integrity, volume and freshness. Failure blocks publish. Quarantine with reason. Reconciliation to source totals.
### Performance and cost
Partition pruning, skew, shuffle, spill, file sizes. Cost per run and per owner. Idle clusters. Retention and expiry of temp and raw data.
### Streaming
Delivery semantics, event time vs processing time, watermark, lag alerts, dead-letter and replay, schema compatibility.
### Operability
Alerts route to an owner. Runbook says how to rerun and how to roll back. Lineage exists. Run metrics (rows in/out/rejected) visible.
### Security and privacy
Least-privilege IAM, secrets, PII handling, deletion propagation. See `data/data-engineering/SECURITY_REVIEW.md`.
### Reuse
Near-duplicate ingestion, dedup, SCD, quality-check code. Propose a shared module with signature and call sites. Rule of three.

## Pass 3: tests and tooling
Minimum: unit tests on transforms with edge fixtures (nulls, dupes, late, empty), idempotency test, lint and type checks in CI.
Ideal: end-to-end run on an ephemeral environment, backfill test, contract tests against producers, cost check on the diff.

## Output format
```
## Verdict
Approve / Approve with changes / Request changes / Rethink design
Two or three sentences: quality and the single biggest risk.

## Blockers
file:line, what breaks and when, fix.

## Red flags
Pass 1 findings grouped by flag.

## Deep review
Correctness, Idempotency, Schema, Quality, Cost, Operability, Security, Reuse. Tag [High]/[Medium]/[Low].

## Tests and tooling
Exists, missing, add first.

## What is good
Brief and specific. Skip if nothing stands out.

## Questions for the author
```
Rules: direct and specific; order by impact on data correctness and production; short fix snippets; omit empty sections; if the change is small and clean, say so in a few lines and stop.
