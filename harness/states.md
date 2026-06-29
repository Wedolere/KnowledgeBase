# State Model

States describe record lifecycle. They are intentionally simple.

## Requirement States

- `idea`: early idea, not yet shaped.
- `draft`: requirement exists but still needs clarification.
- `ready`: clear enough for implementation.
- `implemented`: implementation recorded and validation evidence exists.
- `changed`: intent changed after prior understanding.
- `paused`: intentionally deferred or blocked.
- `archived`: inactive but retained for history.

Allowed transitions:

- `idea` -> `draft`
- `draft` -> `ready`
- `ready` -> `implemented`
- `implemented` -> `changed`
- `changed` -> `ready`
- any active state -> `paused`
- any non-deleted state -> `archived`

## Bug States

- `new`: recorded but not investigated.
- `triaged`: related requirement and severity are known.
- `fixing`: fix is in progress in the business repository.
- `fixed`: fix recorded with Git trace.
- `verified`: validation evidence recorded.
- `wont-fix`: intentionally not fixed, with reason.
- `unlinked`: no confirmed related requirement yet.

## Change States

- `proposed`: requested but not accepted.
- `accepted`: accepted and should update the requirement.
- `implemented`: implementation recorded.
- `verified`: validation evidence recorded.
- `rejected`: not accepted, with reason.

## Decision States

- `proposed`: under consideration.
- `accepted`: current decision.
- `superseded`: replaced by a later decision.
- `deprecated`: no longer recommended but retained for history.

## Git Trace States

- `pending`: work exists but final commit or PR is not available yet.
- `recorded`: commit, branch, or PR reference has been captured.
- `verified`: validation evidence is captured.
- `superseded`: replaced by a later trace.

## Stack States

- `active`: currently recommended.
- `experimental`: being evaluated.
- `deprecated`: retained for history but not recommended.

