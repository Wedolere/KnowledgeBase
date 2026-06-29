# Hook: Pre Implementation

Use this hook before changing business code in an external repository.

## Inputs

- Related `REQ-*`, `BUG-*`, or `CHG-*`.
- Project adapter.
- Current repository status.
- Planned validation commands.

## Checks

- Confirm the work belongs in the business repository, not `D:\KnowledgeBase`.
- Confirm current understanding and acceptance criteria are clear enough.
- Confirm non-goals or deferred questions are visible when relevant.
- Confirm repository path, branch, and project name can be recorded later.
- Confirm expected validation command is known or explicitly pending.

## Outputs

- Implementation readiness: ready / needs clarification / blocked.
- Required validation evidence.
- Records that must be updated after implementation.

