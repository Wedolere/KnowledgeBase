# Hook: Session Start

Use this hook when starting work in the KnowledgeBase or in a business project connected to it.

## Inputs

- User request.
- Current working directory.
- Local project `AGENTS.md`, if present.
- Matching `projects/<project-name>.md`, if present.

## Checks

- Read `AGENTS.md`.
- Read `harness/workflow.md`.
- Read `harness/quality-gates.md`.
- Read `harness/agent-routing.md`.
- Read relevant `harness/rules/` files.
- If in a business project, read the project adapter and local project rules.
- If the user asks for human docs, read `harness/rules/human-docs-boundary.md`.

## Outputs

- Clear statement of whether the task is knowledge-base maintenance, business implementation, documentation, or investigation.
- List of records or adapters that should be checked next.

