# Hook: Post Implementation

Use this hook after business code changes are completed.

## Inputs

- Business repository path.
- Branch.
- Commit hash, PR, issue, or `pending`.
- Validation command and result.
- Related `REQ-*`, `BUG-*`, `CHG-*`, or `DEC-*`.

## Checks

- Record Git trace context in the related requirement, bug, or change.
- Create `TRACE-*` if the work spans multiple repositories or multiple requirements.
- Record validation command and observed result.
- Update timeline entries without deleting history.
- If behavior changed beyond the original requirement, create or update `CHG-*`.

## Outputs

- Updated concise record.
- Optional `TRACE-*`.
- Validation evidence.
- Follow-up items, if any.

