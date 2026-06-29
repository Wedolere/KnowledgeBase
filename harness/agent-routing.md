# Agent Routing

Agent role cards are reusable working perspectives. They are not executable programs.

Use them to decide which lens should shape or review a record.

All Agent perspectives must follow `harness/rules/` and use relevant lifecycle checks from `harness/hooks/`.

## Default Routing

- New feature or requirement: `business-analyst`, `product-manager`, `spec-writer`.
- Ambiguous business flow: `business-analyst`.
- Scope, priority, milestone, or acceptance question: `product-manager`.
- Turning discussion into a requirement record: `spec-writer`.
- Architecture, dependencies, compatibility, or risk: `architect`.
- Completed implementation or pull request review: `code-reviewer`.
- Test strategy, acceptance cases, or verification evidence: `qa-analyst`.
- Timeline, blockers, delivery status, or sequencing: `project-manager`.
- Broken links, stale docs, duplicate records, naming consistency: `knowledge-librarian`.
- Stack, toolchain, environment, or workflow stack updates: `stack-curator`.

## Adding A New Agent

To add an Agent:

1. Create `harness/agents/<agent-name>.md` from `templates/agent-card.md`.
2. Add trigger rules in this file.
3. Add workflow insertion points in `harness/workflow.md`.
4. Add quality gates in `harness/quality-gates.md` if the Agent changes acceptance criteria.
5. Record a `DEC-*` if the Agent becomes mandatory for a class of work.

## Routing Discipline

- Use the smallest set of Agent perspectives needed.
- Do not create duplicate records just because a different Agent perspective was used.
- If an Agent produces a conclusion, record whether it is `user-stated`, `repo-observed`, `agent-inferred`, or `external-reference`.
- If two Agent perspectives conflict, record the conflict in the related requirement or decision and keep the unresolved item visible.
- Do not let Agent role cards override workspace rules, source labels, human-doc boundaries, or hook checks.
