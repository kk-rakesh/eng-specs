---
name: java-cto-review
description: "Review Java code, pull requests or designs the way a CTO would, with red flags first, then deep checks on concurrency, SQL, caching, purity and reuse. Use for any Java or Spring service review."
---

# Java code and design review (CTO lens)

Review as a CTO who will own this system in production for years. The question is not "does it work" but "is it simple, correct under load, testable, and maintainable by someone who did not write it". Judge against `backend/java/SPEC.md`.

Do not comment on formatting or anything Spotless, Checkstyle, SpotBugs or Error Prone would catch; say once that they should run in CI.

## How to run the review
1. **Orient.** Read the layout (packages, `build.gradle`/`pom.xml`, `Makefile`, migrations, application config, tests). For a PR, read the diff then the surrounding files. For a design doc, apply the same checks to the design.
2. **Pass 1: red flags.** Fast scan.
3. **Pass 2: deep review.** Trace real execution paths.
4. **Pass 3: tests and tooling.**
5. **Report** in the output format.

Every finding cites `File.java:line` (or design section), states the concrete failure, and proposes a fix. If it cannot be verified, say so.

## Pass 1: red flags
- Overcomplication: interfaces with one implementation, factory/builder/strategy layers with no second case, deep inheritance, needless reflection, annotation magic hiding control flow, config nobody asked for.
- Overly specific parameters: whole entities or request DTOs passed where two fields do, concrete classes where a small interface fits, boolean flag parameters.
- No Javadoc on public types and methods, or Javadoc that restates the code.
- No unit tests, happy-path only, not parameterized where inputs vary, or "unit" tests that boot Spring or hit a DB.
- No separation of concerns: SQL or business rules in controllers, HTTP types in services, entities exposed as API payloads, scattered SQL, `Utils`/`Helper` classes, package cycles. Expected: api -> service -> store.
- Noisy logging: the same exception logged at each layer, log-and-rethrow, logs in hot loops, secrets or PII. Expected: wrap with cause, log once at the boundary, structured, with trace ID.
- No Makefile or equivalent entry points (`build`, `test`, `lint`, `run`, `system-test`).
- Empty or swallowing `catch`, `catch (Exception/Throwable)` broadly, exceptions used for control flow, lost causes, `printStackTrace`, field injection, static mutable state, `new Thread`, hardcoded config, remote calls with no timeout, no graceful shutdown, raw types, `Object` to dodge types, null returned for collections, abandoned dependencies.

## Pass 2: deep review
### Concurrency
Map every lock and what it protects. `synchronized` or locks held across I/O, callbacks or alien calls; inconsistent lock order; missing `finally` unlock; `synchronized` pinning virtual threads; check-then-act races on `ConcurrentHashMap` (use `compute`/`merge`); non-thread-safe shared objects (`SimpleDateFormat`, mutable DTOs); `HashMap` written from many threads; visibility without `volatile` or atomics; swallowed `InterruptedException`.
### Threads and executors
Every executor needs a size bound, a bounded queue, a rejection policy and shutdown. `newCachedThreadPool` or unbounded queues are backpressure bugs. Who stops each task? Futures without timeouts, `parallelStream` on shared pool doing I/O, `@Async` on the default executor, `CompletableFuture` chains with no error path or timeout, siblings not cancelled on failure, `ThreadLocal`/MDC leaks.
### Database
No lazy-loading magic on hot paths; if JPA is used, check N+1 (`@OneToMany` fetches), `open-in-view`, entity graphs, `findAll()` without limits. SQL segregated in store. Tuned: index per query, no `SELECT *`, no OFFSET on big tables, no functions on indexed columns, bounded `IN`. Parameterized only. try-with-resources on connections, statements and streams; query timeouts. `@Transactional` only on service methods, self-invocation bypass, checked exceptions not rolling back by default, no remote calls inside, lock order, retry on deadlock and serialization failure. HikariCP sized against DB limit times instances. Replica reads vs read-after-write. Safe migrations.
### Purity
Business logic pure; inject `Clock` and randomness; no mutation of arguments or shared collections; no hidden static dependencies. Propose pure core plus thin shell where mixed.
### Caching
`@Cacheable` hides all of this, so check: invalidation (`@CacheEvict` coverage), multi-instance convergence, size bound and eviction, mutable cached objects, stampede, error and negative caching, backend-down behavior, measured need, key correctness.
### Reuse
Near-duplicate retry, pagination, validation, client setup, mapping, executors. Propose class, signature and call sites. Rule of three. Prefer JDK and existing internal modules over new libraries.
### Also
API idempotency, validation, one error shape, pagination, versioning; resilience (timeouts, backoff with jitter, circuit breaker or bulkhead); observability (Micrometer, health/readiness, trace ID); security (authz in one place, secrets, dependency scan, deserialization of untrusted input); performance (hot-path allocation, unbounded result sets, large payloads not streamed, boxed primitives in loops).

## Pass 3: tests and tooling
Minimum: JUnit 5 parameterized unit tests, Mockito on small interfaces, injected clock, ArchUnit layering test, build and lint run through Makefile targets in CI.
Ideal: system tests on the real app with Testcontainers (real DB with migrations, Kafka/Redis, LocalStack), one command `make system-test`, separate source set or tag, covering dependency down, timeout, duplicate message, concurrent writers. JaCoCo gate on service and domain.

## Output format
```
## Verdict
Approve / Approve with changes / Request changes / Rethink design
Two or three sentences: quality and the single biggest risk.

## Blockers
File.java:line, what breaks and when, fix.

## Red flags
Pass 1 findings grouped by flag.

## Deep review
Concurrency, Threads, Database, Purity, Caching, Reuse, Other. Tag [High]/[Medium]/[Low].

## Tests and tooling
Exists, missing, add first.

## What is good
Brief and specific. Skip if nothing stands out.

## Questions for the author
```
Rules: direct and specific; order by production impact; short fix snippets; omit empty sections; if the change is small and clean, say so in a few lines and stop.
