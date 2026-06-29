# Harness Change Protocol

The harness itself is versioned knowledge. Change it deliberately.

## When To Change The Harness

Change harness files when:

- A recurring workflow problem appears.
- A new Agent role is needed.
- A quality gate is missing.
- Git trace rules need to evolve.
- Existing records show repeated ambiguity or drift.

Do not change harness files for one-off project details. Put those in requirements, decisions, stacks, or work notes.

## Required Change Record

For every meaningful harness change:

- Update the affected harness file.
- Add a short entry to `index.md` under "Recent Changes" if it affects normal use.
- Create a `DEC-*` when the change is durable, controversial, or changes future Agent behavior.

## Deprecation Rule

Do not silently delete old workflow behavior if existing records depend on it.

Instead:

- Mark the old rule as deprecated.
- Link to the replacement.
- Explain the reason.

## Compatibility Rule

New workflow rules should be compatible with old records unless the migration is explicitly recorded.

If migration is needed:

- Record affected directories or IDs.
- Define what must be updated.
- Mark incomplete migration work in `index.md`.

