---
name: java-security-review
description: "Security review of Java and Spring services, PRs and designs: authn/authz, input handling, SQL, deserialization, secrets, crypto, SSRF, dependencies and logging hygiene. Use alongside java-cto-review."
---

# Java security review

Cite `File.java:line` or design section, the exploit path, severity (Critical/High/Medium/Low) and a fix. Trace data from untrusted source to sink; do not pattern-match.

## Checks
1. **AuthN/AuthZ.** One Spring Security filter chain, deny by default (`anyRequest().authenticated()`). Method security (`@PreAuthorize`) plus object-level ownership checks (IDOR). JWT: verify signature, algorithm, `iss`, `aud`, `exp`; no `none`. Session fixation, token rotation and revocation. Actuator endpoints locked down.
2. **Input.** Bean Validation at the boundary with length, range and allowlists. Request size limits (`max-http-request-header-size`, multipart limits). No binding straight into entities (mass assignment): use request DTOs and explicit field mapping.
3. **Injection.** SQL parameterized only (no concatenation in JDBC, JPQL or native queries, including `ORDER BY` fields: allowlist). No `Runtime.exec`/`ProcessBuilder` with user input. Path traversal and zip-slip on file handling. Expression injection (SpEL, OGNL) and template injection. Log injection (CRLF).
4. **Deserialization and XML.** No Java native serialization of untrusted data. Jackson default typing disabled. XML parsers with external entities and DTDs disabled (XXE). YAML `SafeConstructor`.
5. **SSRF and outbound.** User-supplied URLs resolved and checked against an allowlist; block private, link-local and metadata ranges; control redirects. Timeouts and TLS verification on; custom trust-all `TrustManager` or `HostnameVerifier` is a blocker.
6. **Secrets.** From env or a secret manager, never in repo, properties files, images, logs or exception messages. `MessageDigest.isEqual` for constant-time compare.
7. **Crypto.** `SecureRandom`, never `Random`, for tokens. AES-GCM with unique IVs; Argon2id, bcrypt or scrypt for passwords (`DelegatingPasswordEncoder`); no MD5/SHA1/DES/ECB; TLS 1.2+.
8. **Data protection.** PII classified, minimized, encrypted at rest and in transit, masked in logs and `toString()`; retention and deletion paths. Rate limiting and lockout on auth endpoints.
9. **Concurrency safety.** TOCTOU on authorization or balance checks; one-time tokens consumed with an atomic update.
10. **Dependencies and build.** OWASP Dependency-Check or Snyk in CI, Dependabot/Renovate, locked versions, SBOM. Container: minimal JRE image, non-root, read-only FS, no secrets in layers. Spring Boot and JDK on supported versions.
11. **Errors and logging.** No stack traces or SQL errors to clients (`server.error.include-*` off). Security events audit-logged once, structured.
12. **Headers and transport.** HSTS, CSP, `X-Content-Type-Options`, CORS allowlist (no `*` with credentials), CSRF on for cookie sessions.

## Output
Verdict (Pass / Pass with fixes / Fail), then Critical/High findings first, each with exploit path and fix, then Medium/Low, then questions. Say what could not be verified.
