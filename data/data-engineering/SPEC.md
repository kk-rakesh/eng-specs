# Data engineering spec

## 1. Principles
- Pipelines are products. Each has an owner, an SLA, a contract and a runbook.
- Idempotent and replayable. Re-running any task for any date range gives the same result, with no duplicates.
- Pure transforms, impure edges. Transform logic takes data in and returns data out. Reads, writes, clocks and secrets live at the edges.
- Bad data is caught at the boundary, not found by a dashboard user.

## 2. Layout
```
pipelines/<domain>/<pipeline>/   DAG or job definition, one pipeline per folder
transforms/                      pure transformation code (SQL models, Spark/Polars/pandas functions)
contracts/                       schema and quality contracts per dataset (YAML)
infra/                           IaC for storage, compute, orchestrator, IAM
tests/unit/  tests/integration/  fixtures with small sample data
docs/runbooks/                   one runbook per pipeline
Makefile  pyproject.toml (or build.sbt)  docker-compose.test.yml
```
No `utils` or `common` dumping ground. Extract shared code at the rule of three.

## 3. Data layers
- Raw (bronze): append-only copy of the source, untouched, with ingestion timestamp, source file or offset, and batch ID. Never edited.
- Cleaned (silver): typed, deduplicated, conformed keys, PII tagged. One row per business entity or event.
- Curated (gold): business-ready marts with documented grain, owners and definitions.
- Consumers read gold only. Raw is readable by the pipeline owner only.

## 4. Pipeline rules
- Incremental by default, keyed on a watermark or partition. Full refresh is an explicit, documented mode.
- Write with `MERGE` or partition overwrite, never blind `INSERT` that duplicates on retry.
- Run date and parameters are inputs. No `now()` inside transforms.
- Backfills use the same code path as daily runs, with a bounded date range and a concurrency limit.
- Late and out-of-order data: define the lateness window and how corrections are applied.
- Tasks are small and retryable. Retries with backoff and jitter on transient errors only. Timeouts on every task. Alert on SLA miss, not only on failure.
- Orchestrator holds scheduling and dependencies only. Heavy work runs in the compute engine, not in the scheduler's workers.

## 5. Schema and contracts
- Every published dataset has a contract: schema, types, nullability, primary key, grain, freshness, owner.
- Schema changes: additive is safe. Rename, drop or type change needs a deprecation period and consumer sign-off.
- Detect source drift (new, missing or retyped columns) and fail or quarantine, never silently coerce.
- Use columnar formats (Parquet, Delta, Iceberg) for lake storage. Partition by a low-cardinality, query-aligned key. Avoid small files: compact on a schedule.

## 6. Data quality
- Checks run in the pipeline, before publish: not-null, unique key, accepted values, referential integrity, row-count and volume anomaly vs recent history, freshness.
- Failing checks block publish of the affected partition and alert the owner. Bad rows go to a quarantine table with the reason.
- Reconcile to source: row counts and a control total per batch.

## 7. SQL and performance
- Explicit columns, no `SELECT *` in models. Filter on partition columns. Avoid cross joins and unbounded window functions on large tables.
- Handle skew (salting, broadcast of small side). Watch shuffle size and spill.
- Cost is a requirement: tag jobs by owner, set budgets and alerts, auto-stop idle clusters, expire temp tables.

## 8. Streaming (where used)
- Delivery semantics stated (at-least-once plus idempotent sink, or exactly-once with transactions).
- Event time and watermarks, not processing time. Defined handling of late events.
- Consumer lag, dead-letter topic and replay procedure exist. Schema registry with compatibility checks.

## 9. Security and privacy
- Least-privilege IAM per pipeline. Secrets from a secret manager, never in code, DAGs or logs.
- PII classified at ingestion. Encrypt at rest and in transit. Mask or tokenize before gold unless needed. Retention and deletion (DPDP/GDPR requests) propagate through all layers.
- Audit who reads sensitive tables. Follow `data/data-engineering/SECURITY_REVIEW.md`.

## 10. Observability
- Per run: rows in, rows out, rows rejected, duration, bytes, cost. Structured logs with run ID and batch ID.
- Lineage captured (dataset to dataset). Owner and runbook linked from every alert.

## 11. Tests
- Unit tests on pure transforms with small fixtures, including nulls, duplicates, late data and empty input.
- Integration tests run the pipeline end to end on a local or ephemeral environment with real file formats and a real engine.
- Idempotency test: run twice, assert same output. Backfill test: run a past range, assert no gaps or overlaps.
- CI runs lint (`ruff`/`sqlfluff`), type checks, tests, and a dry-run of DAG imports.

## 12. Definition of done
Contract and owner set, idempotent and replay-tested, quality checks block bad publish, alerts and runbook exist, PII handled, cost tagged, CI green.

## Related
Reviews: `data/data-engineering/CTO_REVIEW.md`, `data/data-engineering/SECURITY_REVIEW.md`. Downstream consumers: `data/data-science/SPEC.md`, `data/data-analytics/SPEC.md`. CI review pipeline: `shared/AI_REVIEW_PIPELINE.md`. Do not flag: formatting caught by linters, theoretical risks needing unlikely preconditions, unchanged code.
