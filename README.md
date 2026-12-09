# eng-specs

Engineering specs and CTO-lens review skills for Java and Go services. Modeled on cookingkode/skills (CTO_REVIEW.md).

| Path | Purpose |
| --- | --- |
| `golang/SPEC.md` | How we write Go services: layout, layering, errors, logging, SQL, concurrency, tests, Makefile |
| `golang/CTO_REVIEW.md` | Review skill: how to review Go code or designs |
| `golang/SECURITY_REVIEW.md` | Review skill: security review of Go services |
| `java/SPEC.md` | How we write Java services: layout, layering, errors, logging, SQL, concurrency, tests, build |
| `java/CTO_REVIEW.md` | Review skill: how to review Java code or designs |
| `java/SECURITY_REVIEW.md` | Review skill: security review of Java and Spring services |
| `shared/FIGMA_FIDELITY.md` | Review skill: UI matches Figma (tokens, states, responsive, a11y) plus backend contract check |
| `shared/AI_REVIEW_PIPELINE.md` | Spec for running these as multi-agent AI code review in CI (coordinator, risk tiers, severity, break glass, injection defense, resilience), from the Cloudflare post |
| `AGENTS.md` | Conventions for editing this repo |

Use the SPEC as the bar when writing. Use CTO_REVIEW as the bar when reviewing. Both share the same principles: simple, correct under load, testable, maintainable by someone who did not write it.

Each CTO_REVIEW.md has skill front matter (`name`, `description`) so it can be dropped into an agent skills folder.
