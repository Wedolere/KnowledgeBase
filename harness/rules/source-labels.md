# Source Labels Rule

Use source labels when a conclusion may affect requirements, scope, validation, or traceability.

## Labels

- `user-stated`: explicitly stated by the user.
- `repo-observed`: observed from repository files, Git history, command output, tests, or runtime evidence.
- `agent-inferred`: inferred by an Agent and should be treated as less certain.
- `external-reference`: derived from external documentation or references.

## Required Behavior

- Do not write Agent inference as fact.
- Prefer `repo-observed` evidence when the relevant business repository is available.
- Do not claim validation passed unless a command and result are recorded.
- Do not claim a commit exists unless the hash, PR, issue, or explicit `pending` status is recorded.
- Promote `agent-inferred` to `user-stated` or `repo-observed` only when confirmation exists.

