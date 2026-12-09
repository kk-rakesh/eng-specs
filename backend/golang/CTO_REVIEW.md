---
name: go-cto-review
description: "Review Go code, pull requests or designs the way a CTO would, with red flags first, then deep checks on concurrency, SQL, caching, purity and reuse. Use for any Go code or design review."
---

# Go code and design review (CTO lens)

Review as a CTO who will own this system in production for years. The question is not "does it work" but "is it simple, correct under load, testable, and maintainable by someone who did not write it". Judge against `backend/golang/SPEC.md`.

Do not comment on formatting or anything `gofmt`, `go vet` or `golangci-lint` would catch; say once that they should run in CI.

## How to run the review
1. **Orient.** Read the layout (`cmd/`, `internal/`, `Makefile`, `go.mod`, compose files, tests). For a PR, read the diff then the files around it. For a design doc, apply the same checks to the design.
2. **Pass 1: red flags.** Fast scan.
3. **Pass 2: deep review.** Trace real execution paths.
4. **Pass 3: tests and tooling.**
5. **Report** in the output format.

Every finding cites `file:line` (or design section), states the concrete failure, and proposes a fix. If it cannot be verified, say so.

## Pass 1: red flags
- Overcomplication: one-implementation abstractions, early interfaces, needless generics/reflection/goroutines, forwarding layers, unused config options.
- Overly specific parameters: whole structs where two fields do, concrete types where a small interface fits, bool flags.
- No doc comments on exported names.
- No unit tests, happy-path only, not table-driven, or tests needing network/DB.
- No separation of concerns: logic or SQL in handlers, `http.Request` in business code, scattered SQL, `utils` packages, cycles. Expected: transport -> service -> store.
- Noisy logging: same failure logged at every level. Expected: wrap with `%w`, log once at the boundary with `slog`.
- No Makefile (`build`, `test`, `lint`, `run`, `system-test`).
- Ignored errors, string-compared errors, `panic` in request code, missing `context`, mutable package state, hardcoded config, calls with no timeout, no graceful shutdown, `any` to dodge types, abandoned dependencies.

## Pass 2: deep review
### Concurrency
Map every mutex and what it protects. Locks across I/O or callbacks, inconsistent lock order, missing deferred unlock, copied mutexes, recursive `RLock`, writer starvation. Channels: unbuffered sends without receiver, no close, double close, `select` without `ctx.Done()`. `WaitGroup.Add` inside goroutine. Unsynchronized shared maps. Is `-race` in CI?
### Goroutines
Every `go` in a loop or per request needs a bound. Who stops each goroutine? Leaks after early return. Unbounded queues. Unstopped tickers. Fan-out ignoring cancellation. Panics without recover at worker boundary.
### Database
No ORMs. SQL segregated in store. Tuned: index per query, no `SELECT *`, no OFFSET on big tables, no functions on indexed columns, bounded `IN`. N+1. Parameterized only. `rows.Close`, `rows.Err`, context deadlines, `ErrNoRows`. Small transactions with `defer Rollback`, no network calls inside, lock order, retry on serialization failure. Pool sized. Replica reads vs read-after-write. Safe migrations.
### Purity
Business logic pure; inject clock and randomness; no argument mutation (slices/maps alias); no hidden dependencies. Propose pure core plus thin shell where mixed.
### Caching
Invalidation, multi-instance convergence, bounds and eviction, concurrency safety, stampede, error and negative caching, backend-down behavior, measured need.
### Reuse
Near-duplicate retry, pagination, validation, client setup, worker pools. Propose package, signature and call sites. Rule of three. Prefer stdlib.
### Also
API idempotency/validation/errors/pagination; resilience (timeouts, backoff with jitter, shedding); observability; security (`govulncheck`); performance (hot-path allocs, unbounded `io.ReadAll`, unclosed bodies).

## Pass 3: tests and tooling
Minimum: table-driven unit tests, small-interface mocks, `go test -race`, `go vet`, `golangci-lint` via Makefile in CI.
Ideal: system tests with the real binary and Docker dependencies (real DB with migrations, LocalStack/MinIO), one command `make system-test`, behind `//go:build system`, covering failure cases.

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
Concurrency, Goroutines, Database, Purity, Caching, Reuse, Other. Tag [High]/[Medium]/[Low].

## Tests and tooling
Exists, missing, add first.

## What is good
Brief and specific. Skip if nothing stands out.

## Questions for the author
```
Rules: direct and specific; order by production impact; short fix snippets; omit empty sections; if the change is small and clean, say so in a few lines and stop.
