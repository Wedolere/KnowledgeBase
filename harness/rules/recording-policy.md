# Recording Policy Rule

Use "one event, one update" as the default.

## Event Types

Create or update records for:

- One delivered requirement.
- One fixed bug.
- One accepted requirement change.
- One durable decision.
- One cross-repository or cross-requirement Git trace.
- One workflow or harness change.

## Requirement Records

Requirement records should stay concise:

- Current understanding.
- Acceptance criteria.
- Non-goals when useful.
- Timeline.
- Related IDs.
- Git trace.
- Validation evidence.
- Open questions.

Detailed process reasoning belongs in `harness/`, durable decisions in `decisions/`, and investigation notes in `work-notes/`.

## Update Behavior

- Search for existing related records before creating a new record.
- Append timeline entries instead of deleting history.
- Keep current-state sections up to date.
- Link both directions when adding related records.
- Mark unknown relationships as `unlinked` and list them in `index.md`.

