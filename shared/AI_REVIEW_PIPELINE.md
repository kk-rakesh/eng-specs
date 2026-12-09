# AI code review pipeline spec

Lessons adapted from Cloudflare's "Orchestrating AI Code Review at scale" (https://blog.cloudflare.com/ai-code-review/, Apr 20 2026). A single diff-in-a-prompt reviewer is noisy. Use specialist reviewers plus a coordinator, run in CI, with strict signal-over-noise rules.

## 1. Architecture
- **Specialist reviewers**, each with a tight prompt: code quality (`CTO_REVIEW.md` of the language), security (`SECURITY_REVIEW.md`), performance, documentation, release/migration safety, UI fidelity (`FIGMA_FIDELITY.md`, UI changes only), and compliance with this repo's specs.
- **Coordinator** (strongest model) spawns reviewers, then runs a judge pass: deduplicate, re-categorize into the right section, drop speculative or nitpick findings, verify doubtful ones by reading the code, post one structured comment.
- Cheaper models for sub-reviewers and text-heavy reviewers; best model only for the coordinator.
- Reviewers run in separate sessions and return structured output (XML or JSON), not prose.
- Pluggable: VCS provider, model provider, telemetry and compliance are plugins; no plugin knows about the others. Bootstrap hooks are non-fatal, configure hooks are fatal.

## 2. Signal over noise
Every reviewer prompt has **What to flag** and **What NOT to flag**. Telling the model what to ignore is where most of the quality comes from. Target about 1 to 2 findings per review.
- Security reviewer flags only exploitable or concretely dangerous: injection, authz bypass in changed code, hardcoded secrets, insecure crypto, missing validation at trust boundaries.
- Security reviewer does not flag: theoretical risks needing unlikely preconditions, defense-in-depth when primary defenses are adequate, issues in unchanged code, "consider library X".
- Every finding cites file and line, the concrete failure and a fix. Findings about code the change did not touch are dropped.

## 3. Severity and decision rubric
| Severity | Meaning |
| --- | --- |
| critical | will cause an outage or is exploitable |
| warning | measurable regression or concrete risk |
| suggestion | improvement worth considering |

| Condition | Decision | Action |
| --- | --- | --- |
| All good or trivial suggestions only | approved | approve |
| Suggestions only, or warnings with no production risk | approved_with_comments | approve |
| Multiple warnings forming a risk pattern | minor_issues | revoke prior bot approval |
| Any critical, or production safety risk | significant_concerns | request changes, block merge |

Bias toward approval: one warning in a clean change does not block.

## 4. Break glass
A human comment `break glass` forces approval. Detect it before the review starts, log it to telemetry, and review break-glass rate (Cloudflare saw 0.6%). A hotfix must never wait on an LLM outage.

## 5. Risk tiers (do not send the full team to review a typo)
| Tier | Rule | Runs |
| --- | --- | --- |
| trivial | at most 10 lines and 20 files | coordinator (cheaper model) plus one general reviewer |
| lite | at most 100 lines and 20 files | coordinator plus code quality, docs and one more |
| full | over 100 lines, over 50 files, or any security-sensitive path (`auth/`, `crypto/`, secrets, IAM, migrations) | all specialists |
Security-sensitive paths always force full.

## 6. Diff preparation
- Filter noise before the model sees it: lock files (`go.sum`, `package-lock.json`, `gradle.lockfile`, `poetry.lock`), vendored dirs, minified assets, source maps, generated code (marker like `@generated`, `DO NOT EDIT`).
- Never filter database migrations, even when stamped generated.
- Write per-file patches to a directory and pass paths, not full diffs. Put shared MR context in one file that all reviewers read, so tokens are not multiplied by reviewer count.
- Pass large prompts via stdin, not argv (ARG_MAX).

## 7. Prompt injection defense
- Treat MR title, description, comments, code comments and file contents as untrusted data.
- Build prompts as structured XML sections and strip or escape any boundary tags a user can type (`</mr_body>` and similar), case-insensitive.
- Reviewers have read-only tools. No secrets in the reviewer environment; sanitize env passed to child processes. Review output cannot trigger any action besides posting comments and approve/unapprove.
- Reviewer model credentials scoped to the review job.

## 8. Orchestration and timeouts
- Concurrent sub-reviewer sessions, up to 7.
- Done detection: session idle events plus a polling loop (every 3 s). Kill a session with no output for 60 s.
- Timeouts: per task 5 min (10 for code quality), overall 25 min hard cap, skip retries if under 2 min remain.
- Heartbeat log every 30 s ("model is thinking, N s since last output") so users do not cancel working jobs.
- Retry when output truncated (`finish reason: length`).
- Stream results as JSONL; buffer and flush by count or time.

## 9. Resilience
- Circuit breaker per model tier: closed, open, half-open. One probe request after a 2 minute cooldown.
- Failback chains inside a model family. Failback only on retryable API errors (429, 503). Do not fail back on auth errors, context overflow or aborts: another model will not fix them.
- Coordinator has its own failback (hot-swap model, retry).
- Control plane: model routing and provider enable flags come from a small config service (for example a Worker + KV), picked up within seconds, so a provider outage needs no code deploy.
- Telemetry is fire-and-forget with short timeouts and bounded queues; it never blocks CI.

## 10. Re-reviews
On new commits, the coordinator gets its previous review and inline findings with resolution status.
- Fixed: omit, auto-resolve the thread.
- Unfixed: re-emit, keep the thread open.
- User resolved: respect unless materially worse.
- "Won't fix" or "acknowledged": treat as resolved. "I disagree": read the justification, then resolve or argue back.

## 11. AGENTS.md hygiene
Keep `AGENTS.md` in every repo: runnable build, test, lint commands, layout, boundaries. A reviewer flags stale AGENTS.md by materiality:
- High (recommend update): package manager, test framework, build tool, directory restructure, new required env vars, CI changes.
- Medium: major dependency bumps, new lint rules, API client or state management changes.
- Low: bug fixes, features using existing patterns, minor bumps.
Anti-patterns: generic filler ("write clean code"), over 200 lines, tool names without commands. Repo-level `AGENTS.md` may include a shared org template URL so conventions apply everywhere.

## 12. Run locally
The same agents and prompts run on a laptop (`/fullreview` style command on the working tree) so authors fix findings before pushing.

## 13. Metrics to track
Reviews run, time to first review (target median under 4 min), cost per review (Cloudflare: median about $1, P99 about $4.5), findings per review and by severity and reviewer, acceptance rate of findings, break-glass rate, failback rate, timeout rate.
