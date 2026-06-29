# Hook: Pre Plan

Use this hook before creating a plan for non-trivial work.

## Inputs

- User request.
- Known project adapter.
- Existing requirement, bug, change, decision, stack, and Git trace records.

## Checks

- Search for related `REQ-*`, `BUG-*`, `CHG-*`, `DEC-*`, `TRACE-*`, and `STACK-*`.
- Identify whether the work is new, a bug, a requirement change, a decision, a stack update, or documentation.
- Choose relevant Agent perspectives from `harness/agent-routing.md`.
- Apply `harness/rules/source-labels.md` for uncertain conclusions.
- If no relationship is known, plan to mark the record as `unlinked`.

## Outputs

- Record type to create or update.
- Related IDs, or `unlinked`.
- Required Agent perspectives.
- Open questions that materially affect scope.

