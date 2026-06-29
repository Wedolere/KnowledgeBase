# Linking Rules

Stable IDs are the backbone of the knowledge base.

## ID Formats

- `REQ-YYYY-NNNN`: requirement.
- `BUG-YYYY-NNNN`: bug.
- `CHG-YYYY-NNNN`: requirement change.
- `DEC-YYYY-NNNN`: decision.
- `TRACE-YYYY-NNNN`: Git trace.
- `STACK-YYYY-NNNN`: stack note.

Use four-digit sequence numbers, increasing within each year and type.

## Required Relationships

- `BUG-*` should link to one or more `REQ-*`.
- `CHG-*` must link to at least one `REQ-*`.
- `TRACE-*` should link to all related `REQ-*`, `BUG-*`, `CHG-*`, or `DEC-*`.
- `DEC-*` should link to related requirements or harness files when possible.
- `STACK-*` should link to decisions or work notes when it explains a chosen toolchain.

## Backlinks

When creating or updating a linked record:

- Add the new record ID to the source record.
- Add the source record ID to the new record.
- Add a timeline entry in the requirement when the relationship changes user-visible intent, validation, or status.

## Unlinked Records

Use `unlinked` only when the relationship is genuinely unknown.

When creating an unlinked record:

- Explain why it is unlinked.
- Add it to `index.md` under "Unlinked Items".
- Revisit it when related work resumes.

## Cross-Repository Work

Use `TRACE-*` when:

- One change spans multiple repositories.
- One commit affects multiple requirements.
- A release or PR bundles multiple bugs or changes.
- Git evidence needs more detail than fits in a concise requirement record.

