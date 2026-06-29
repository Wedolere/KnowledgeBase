# Harness Rules

Rules are durable instruction layers for this KnowledgeBase harness.

They are not executable scripts. They define what Agents must treat as stable policy while working with this repository or with business repositories connected to it.

## Rule Files

- `workspace-boundary.md`: what may and may not live in this knowledge base.
- `recording-policy.md`: how records are created, updated, and kept concise.
- `source-labels.md`: how to label fact sources and uncertainty.
- `human-docs-boundary.md`: how `docs/` differs from authoritative workflow files.

## Authority

If a rule conflicts with human-facing documentation under `docs/`, follow the rule.

If a rule conflicts with `AGENTS.md`, follow `AGENTS.md` and update the rule through `harness/change-protocol.md`.

