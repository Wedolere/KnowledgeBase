# Quality Gates

Quality gates reduce understanding drift and make Agent output auditable.

Use `harness/rules/` as the policy source for these gates. Use `harness/hooks/` to decide when the gates should run.

## Requirement Readiness Gate

A requirement can move to `ready` only when:

- Current understanding is clear.
- Acceptance criteria are testable.
- Non-goals are recorded if scope drift is likely.
- Open questions are listed or explicitly deferred.
- Important assumptions have source labels.

## Implementation Record Gate

After external implementation, the knowledge base update must include:

- Related `REQ-*`, `BUG-*`, or `CHG-*`.
- Business project name.
- Repository path.
- Branch.
- Commit hash, PR, issue, or explicit `pending`.
- Change summary.
- Validation command and result.

## Anti-Hallucination Gate

Before writing a conclusion:

- Separate user-stated facts from Agent inference.
- Prefer repo-observed evidence when the business repository is available.
- Mark uncertain conclusions as `agent-inferred`.
- Do not claim a test passed unless the command and result are recorded.
- Do not imply a Git commit exists unless the hash or trace status is recorded.

## Bug Closure Gate

A bug can be `verified` only when:

- Expected and actual behavior are documented.
- Related requirement is linked or explicitly `unlinked`.
- Fix summary exists.
- Git trace exists or is marked `pending`.
- Validation result exists.

## Harness Change Gate

Workflow changes must:

- State what rule changed.
- State why it changed.
- Identify affected harness files.
- Create a `DEC-*` when the change is durable or alters future Agent behavior.
- Preserve old context through deprecation instead of silent deletion.

## Workspace Boundary Gate

Before committing or recording new files:

- Apply `harness/rules/workspace-boundary.md`.
- Confirm business source code, build files, dependency folders, secrets, dumps, and raw logs are not included.
- If the work belongs to a business repository, record only summary, Git trace, and validation here.

## Human Documentation Gate

For `docs/` updates:

- Apply `harness/rules/human-docs-boundary.md`.
- Confirm human-facing docs do not become workflow authority.
- If workflow behavior changes, update `harness/` through `harness/change-protocol.md`.
