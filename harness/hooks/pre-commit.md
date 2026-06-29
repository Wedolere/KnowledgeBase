# Hook: Pre Commit

Use this hook before committing knowledge-base changes.

## Inputs

- Git status.
- Changed files.
- Related IDs.

## Checks

- Confirm no business source code, build files, dependency folders, secrets, raw logs, dumps, or generated artifacts are staged.
- Confirm new records have stable IDs where required.
- Confirm `BUG-*`, `CHG-*`, and `TRACE-*` records link back to related requirements or are explicitly `unlinked`.
- Confirm human documentation changes under `docs/` do not redefine workflow rules.
- Confirm `AGENTS.md` and `harness/` remain the authoritative workflow sources.

## Outputs

- Commit readiness: ready / needs cleanup.
- Missing links or evidence.
- Files that should not be committed.

