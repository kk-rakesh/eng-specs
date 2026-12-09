# Go service spec

## 1. Principles
- Simple over clever. No interface before a second consumer. No generics or reflection where a function works.
- Pure core, impure shell. Business rules take values and return values. I/O, clock and randomness live at the edges.
- Fail loudly at the boundary, wrap quietly inside.

## 2. Layout
```
cmd/<binary>/main.go     wiring only: config, deps, servers, shutdown
internal/transport/      http/grpc handlers: decode, validate, call service, encode
internal/service/        business rules, no http types, no SQL
internal/store/          all SQL, behind small interfaces
internal/domain/         types and pure logic
internal/platform/       retry, pagination, http client, worker pool (extract at rule of three)
migrations/              versioned SQL, reversible
test/system/             system tests (build tag `system`)
Makefile  go.mod  docker-compose.test.yml
```
No `utils` or `common` packages. No cycles.

## 3. Code rules
- Every exported name has a doc comment starting with its name. Unexported non-obvious code says why.
- Functions take the narrowest input: two fields, not the whole struct; `io.Reader`, not `*os.File`. No bool flag params.
- `context.Context` is the first param of every I/O function. Never stored in structs. Never replaced by `context.Background()` mid-chain.
- Inject `Clock` and random source. No package-level mutable state, no side-effect `init()`.
- Config from environment, validated at start. No hardcoded endpoints, credentials or timeouts.

## 4. Errors and logging
- Wrap with `%w` and context: `fmt.Errorf("loading order %d: %w", id, err)`. Compare with `errors.Is/As`. No `_ = f()`. No `panic` in library or request code.
- Log once, at the boundary (handler, worker loop, main), as one `log/slog` structured line with request ID. No log-and-return. No secrets or PII in logs.

## 5. Database
- `database/sql` or `pgx` with explicit SQL. No ORM. sqlc allowed if agreed.
- Parameterized only. Never build SQL with `fmt.Sprintf`.
- Every query has a serving index. No `SELECT *`. Keyset pagination on large tables. Batch instead of N+1.
- `QueryContext/ExecContext` with deadlines. `defer rows.Close()`, check `rows.Err()`. Handle `sql.ErrNoRows` deliberately.
- Transactions: small, `defer tx.Rollback()`, no network calls inside, consistent row lock order, retry on serialization failure.
- Pool sized: `SetMaxOpenConns`, `SetMaxIdleConns`, `SetConnMaxLifetime`, against DB limit divided by instance count.
- Migrations are safe on live tables: no long locks, batched backfills.

## 6. Concurrency
- Every `go` statement has an owner, a stop signal and a bound (worker pool, semaphore, `errgroup.SetLimit`).
- `select` always includes `ctx.Done()`. First error cancels siblings (`errgroup.WithContext`).
- Locks: document what each protects; never hold across I/O; `defer Unlock`; consistent order.
- Recover at worker boundaries. Stop tickers and timers.
- Graceful shutdown: handle SIGTERM, drain servers and workers with a deadline.

## 7. Caching
Add a cache only with a measurement. Define invalidation, worst-case staleness, size bound with eviction, stampede protection (`singleflight`, jittered TTL), behavior when the backend is down, and how replicas converge.

## 8. API and resilience
- Idempotency keys on mutating endpoints. Validate at the boundary. One error response shape. Paginate lists. Version APIs.
- Timeouts on every outbound call. Retries with backoff and jitter on idempotent calls only. Load shedding where a dependency can stall.
- Health and readiness endpoints. Metrics for rate, errors, latency. Trace ID flows through `context`.
- Authn/authz in one place. Secrets from env or secret manager.

## 9. Tests
- Table-driven unit tests for logic, including errors and edges. Dependencies mocked through small interfaces. No network or DB in unit tests.
- `go test -race ./...` in CI.
- System tests (`//go:build system`) run the real binary against Docker dependencies: real DB with migrations, queues, LocalStack/MinIO. Cover failure cases: dependency down, timeout, duplicates, concurrent writers.

## 10. Makefile (required for every binary)
`make build` `make test` `make lint` `make run` `make system-test` (up, test, down). CI runs `gofmt`, `go vet`, `golangci-lint`, `govulncheck`, `go test -race`.

## 11. Definition of done
Doc comments, unit tests, Makefile targets pass, one log line per failure, SQL only in store, timeouts set, shutdown works, CI green.

## Security
Security is part of the bar. Follow `backend/golang/SECURITY_REVIEW.md`: deny-by-default authz with object-level checks, validated input, parameterized SQL, no secrets in code or logs, vetted crypto, SSRF controls, dependency scanning in CI, non-root minimal containers.

## UI-facing services
Where an API feeds a designed screen, follow `shared/FIGMA_FIDELITY.md` (backend contract check): return every displayed field in its displayed format, and define empty, error and partial states.

## AI review
CI runs the specialist reviewers described in `shared/AI_REVIEW_PIPELINE.md`. Keep `AGENTS.md` current (commands, layout, boundaries). Do not flag: formatting caught by linters, theoretical risks needing unlikely preconditions, unchanged code, "consider library X".
