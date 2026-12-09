# Java service spec

Assumes Java 21+, Spring Boot or a similar framework, Gradle or Maven.

## 1. Principles
- Simple over clever. No interface with one implementation unless it is a real seam (port to an external system). No inheritance trees where composition works.
- Pure core, impure shell. Business rules are plain classes with no framework annotations, no I/O, no `Instant.now()`.
- Fail loudly at the boundary, wrap with context inside.

## 2. Layout
```
src/main/java/<org>/<app>/
  Application.java        wiring only
  api/                    controllers: decode, validate (Bean Validation), call service, map result
  service/                business rules, transaction boundaries, no HTTP types
  store/                  all SQL, behind small interfaces
  domain/                 records, enums, pure logic
  platform/               retry, pagination, http client, executors (extract at rule of three)
src/main/resources/db/migration/   Flyway or Liquibase, versioned
src/test/java/                     unit tests
src/systemTest/java/               system tests
build.gradle(.kts) or pom.xml, Makefile, docker-compose.test.yml
```
No `util` or `common` dumping grounds. No package cycles (enforce with ArchUnit).

## 3. Code rules
- Javadoc on every public class and method: say what and why, not a restatement.
- Prefer `record` for data, `sealed` types for closed variants, immutability by default, `Optional` only as a return type.
- Narrow method inputs: pass the two fields needed, not the whole entity or request DTO. Depend on small interfaces (`Supplier`, `Clock`) not concrete classes. No boolean flag parameters.
- Inject `java.time.Clock` and a random source. No static mutable state, no static singletons, no logic in static initializers.
- Constructor injection only. No field injection. No `@Autowired` on fields.
- Config via typed `@ConfigurationProperties`, validated at start. No hardcoded endpoints, credentials or timeouts.
- No `null` returned from collections methods; use empty collections. No raw types. Avoid `Object` to dodge typing.

## 4. Errors and logging
- Domain failures are specific exceptions (or a `Result` type) carrying context; always pass the cause (`new X("loading order " + id, e)`). Never swallow with an empty `catch`. Never `catch (Throwable)` outside a worker boundary.
- Map exceptions to HTTP errors in one `@ControllerAdvice`, one error response shape.
- Log once at the boundary with SLF4J, structured (JSON via Logback encoder), with request/trace ID in MDC. No log-and-rethrow. No logging in hot loops. No secrets or PII.

## 5. Database
- Explicit SQL via JDBC, `JdbcClient`/`JdbcTemplate`, jOOQ or MyBatis. No JPA/Hibernate entities with lazy loading magic for service-critical paths; if JPA is used, justify it and disable open-in-view.
- Parameterized queries only. No string concatenation into SQL.
- Every query has a serving index. No `SELECT *`. Keyset pagination for big tables. Batch instead of N+1 (`IN` with bounded size, joins, `batchUpdate`).
- Transactions: `@Transactional` on service methods only, as small as possible, no remote calls inside, explicit isolation, consistent row lock order, retry on serialization failure and deadlock.
- Query timeouts set (`setQueryTimeout`). Streams, `ResultSet` and connections closed with try-with-resources.
- HikariCP sized deliberately: `maximumPoolSize`, `maxLifetime`, `connectionTimeout` against DB limit divided by instance count.
- Reads that tolerate lag go to replicas; read-after-write paths do not.
- Migrations are safe on live tables: no long locks, batched backfills, reversible where possible.

## 6. Concurrency
- Use virtual threads or bounded executors. Never `new Thread` per request. Every executor has a size bound, a bounded queue, a rejection policy and a shutdown hook.
- Use `StructuredTaskScope` or `CompletableFuture` with timeouts; cancel siblings on first failure. Never block forever: all `get`, `take`, `await` have timeouts.
- Locks: document what each protects; `try/finally` unlock; never hold across I/O; consistent order. Prefer `java.util.concurrent` types over `synchronized` on hot paths. On virtual threads avoid long `synchronized` blocks that pin the carrier.
- Shared mutable state is `ConcurrentHashMap`, atomics or confined to one thread. No `SimpleDateFormat` or other non-thread-safe statics.
- `ThreadLocal`/MDC cleaned up. Handle `InterruptedException` by restoring the flag.
- Graceful shutdown: `server.shutdown=graceful`, drain consumers and executors with a deadline.

## 7. Caching
Add a cache only with a measurement. Use Caffeine with max size and expiry. Define invalidation, worst-case staleness, stampede protection (`LoadingCache`, jittered TTL), negative-caching policy, behavior when the backend is down, and how replicas converge (shared cache or pub/sub invalidation). Never return mutable cached objects.

## 8. API and resilience
- Idempotency keys on mutating endpoints. Validate at the boundary. Paginate lists. Version APIs.
- Timeouts on every outbound call (connect and read). Retries with backoff and jitter on idempotent calls only. Circuit breaker or bulkhead (Resilience4j) where a dependency can stall.
- Actuator health and readiness. Micrometer metrics for rate, errors, latency. Trace ID propagated.
- Authn/authz in one place (security filter chain). Secrets from env or secret manager. Dependency scan (OWASP/Snyk) in CI.

## 9. Tests
- JUnit 5 unit tests for business logic: parameterized for varied inputs, error and edge cases covered. Mock small interfaces with Mockito; no network or DB in unit tests.
- Time and randomness injected so tests are deterministic.
- System tests with Testcontainers: real Postgres with migrations, Kafka/Redis, LocalStack for AWS. Run via a separate source set or `@Tag("system")`. Cover dependency down, timeout, duplicate message, concurrent writers.
- ArchUnit tests enforce layering. Coverage gate in CI (JaCoCo) on the service and domain packages.

## 10. Build targets (required for every executable)
`make build` `make test` `make lint` `make run` `make system-test` (up, test, down), wrapping Gradle/Maven. CI runs formatter check (Spotless), static analysis (Checkstyle, SpotBugs or Error Prone), unit tests, dependency scan.

## 11. Definition of done
Javadoc, unit tests, build targets pass, one log line per failure, SQL only in store, timeouts set, graceful shutdown works, CI green.

## Security
Security is part of the bar. Follow `backend/java/SECURITY_REVIEW.md`: deny-by-default authz with object-level checks, validated input, parameterized SQL, no secrets in code or logs, vetted crypto, SSRF controls, dependency scanning in CI, non-root minimal containers.

## UI-facing services
Where an API feeds a designed screen, follow `shared/FIGMA_FIDELITY.md` (backend contract check): return every displayed field in its displayed format, and define empty, error and partial states.

## AI review
CI runs the specialist reviewers described in `shared/AI_REVIEW_PIPELINE.md`. Keep `AGENTS.md` current (commands, layout, boundaries). Do not flag: formatting caught by linters, theoretical risks needing unlikely preconditions, unchanged code, "consider library X".
