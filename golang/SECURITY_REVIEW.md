---
name: go-security-review
description: "Security review of Go services, PRs and designs: authn/authz, input handling, SQL, secrets, crypto, SSRF, dependencies, container and logging hygiene. Use alongside go-cto-review."
---

# Go security review

Cite `file:line` or design section, the exploit path, severity (Critical/High/Medium/Low) and a fix. Trace data from untrusted source to sink; do not pattern-match.

## Checks
1. **AuthN/AuthZ.** Enforced in one middleware, deny by default. Every handler checks object-level ownership (IDOR) and role. Tokens: verify signature, `alg`, `iss`, `aud`, `exp`; no `none`/algorithm confusion. Session and API key rotation and revocation.
2. **Input.** Validate at the boundary: type, length, range, allowlist. `http.MaxBytesReader` on bodies, `json.Decoder.DisallowUnknownFields`, no `io.ReadAll` on untrusted input. Timeouts on `http.Server` (`ReadHeaderTimeout`, `ReadTimeout`, `WriteTimeout`, `IdleTimeout`).
3. **Injection.** SQL parameterized only. `os/exec` never with a shell and user input; path inputs cleaned and rooted (`filepath.Clean`, `os.Root` or prefix check) against traversal and zip-slip. Template: `html/template`, not `text/template`, for HTML.
4. **SSRF and outbound.** User-supplied URLs resolved and checked against an allowlist; block private, link-local and metadata ranges (169.254.169.254); no redirects to them. Outbound clients have timeouts and TLS verification on (`InsecureSkipVerify` is a blocker).
5. **Secrets.** From env or a secret manager, never in repo, images, logs or error messages. Constant-time compare (`subtle.ConstantTimeCompare`) for tokens and HMACs.
6. **Crypto.** `crypto/rand`, never `math/rand`, for tokens and IDs. AES-GCM or ChaCha20-Poly1305 with unique nonces; argon2id or bcrypt for passwords; no MD5/SHA1 for security; TLS 1.2+.
7. **Data protection.** PII classified, minimized, encrypted at rest and in transit, masked in logs; retention and deletion paths exist. Rate limiting and lockout on auth endpoints; abuse limits per tenant.
8. **Concurrency safety.** TOCTOU on authorization or balance checks; race conditions on one-time tokens (use atomic DB update).
9. **Dependencies and build.** `govulncheck`, pinned `go.sum`, minimal deps, SBOM. Container: distroless or scratch, non-root, read-only FS, no secrets in layers. CI secrets scoped.
10. **Errors and logging.** No stack traces or SQL errors to clients. Security events (login failure, permission denied, admin action) audit-logged once, structured, tamper-evident where required.
11. **Headers and transport.** HSTS, CSP, `X-Content-Type-Options`, CORS allowlist (no `*` with credentials), CSRF protection for cookie sessions.

## Output
Verdict (Pass / Pass with fixes / Fail), then Critical/High findings first, each with exploit path and fix, then Medium/Low, then questions. Say what could not be verified.
