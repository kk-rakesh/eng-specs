# eng-specs

Engineering specs and CTO-lens review skills for Java, Go and data (engineering, science, analytics) work. Modeled on cookingkode/skills (CTO_REVIEW.md).

| Path | Purpose |
| --- | --- |
| `backend/golang/SPEC.md` | How we write Go services: layout, layering, errors, logging, SQL, concurrency, tests, Makefile |
| `backend/golang/CTO_REVIEW.md` | Review skill: how to review Go code or designs |
| `backend/golang/SECURITY_REVIEW.md` | Review skill: security review of Go services |
| `backend/java/SPEC.md` | How we write Java services: layout, layering, errors, logging, SQL, concurrency, tests, build |
| `backend/java/CTO_REVIEW.md` | Review skill: how to review Java code or designs |
| `backend/java/SECURITY_REVIEW.md` | Review skill: security review of Java and Spring services |
| `data/data-engineering/SPEC.md` | How we build data pipelines: layers, idempotency, contracts, quality checks, cost, streaming, tests |
| `data/data-engineering/CTO_REVIEW.md` | Review skill: how to review data pipelines, models or designs |
| `data/data-engineering/SECURITY_REVIEW.md` | Review skill: security and privacy review of pipelines, lakes and warehouses |
| `data/data-science/SPEC.md` | How we do data science and ML: framing, leakage-safe data, evaluation, deployment, monitoring |
| `data/data-science/CTO_REVIEW.md` | Review skill: how to review data science and ML work |
| `data/data-science/SECURITY_REVIEW.md` | Review skill: security review of ML systems (artifacts, poisoning, extraction, LLM features) |
| `data/data-analytics/SPEC.md` | How we do analytics: metric definitions, SQL rules, analysis method, dashboards, reconciliation |
| `data/data-analytics/CTO_REVIEW.md` | Review skill: how to review analyses, SQL, metrics and dashboards |
| `data/data-analytics/SECURITY_REVIEW.md` | Review skill: security and privacy review of analytics and BI |
| `shared/FIGMA_FIDELITY.md` | Review skill: UI matches Figma (tokens, states, responsive, a11y) plus backend contract check |
| `shared/AI_REVIEW_PIPELINE.md` | Spec for running these as multi-agent AI code review in CI (coordinator, risk tiers, severity, break glass, injection defense, resilience), from the Cloudflare post |
| `AGENTS.md` | Conventions for editing this repo |

Use the SPEC as the bar when writing. Use CTO_REVIEW as the bar when reviewing. Both share the same principles: simple, correct under load, testable, maintainable by someone who did not write it.

Each CTO_REVIEW.md has skill front matter (`name`, `description`) so it can be dropped into an agent skills folder.
