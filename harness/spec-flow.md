# Spec Flow

This flow defines how requirements become clear enough to implement and maintain.

## Goal

Reduce understanding drift by turning discussion into a concise, source-labeled requirement record with explicit acceptance criteria and traceable updates.

## Spec Stages

### Idea

Use when the request is early or exploratory.

Record:

- User-stated goal.
- Known context.
- Unknowns.
- Possible related records.

Do not over-specify.

### Draft

Use when the requirement is real but still being clarified.

Record:

- Current understanding.
- Intended users or systems.
- Scope.
- Non-goals if relevant.
- Open questions.
- Assumptions with source labels.

### Ready

Use when the requirement can be implemented.

Required:

- Acceptance criteria.
- Important constraints.
- Validation approach.
- Known risks or deferred questions.

### Implemented

Use after implementation evidence exists.

Record:

- Git references.
- Change summary.
- Validation commands and results.
- Remaining follow-ups.

### Changed

Use when intent changes after the requirement was created.

Required:

- `CHG-*` record.
- Updated current understanding.
- Updated acceptance criteria if affected.
- Timeline entry.

## Required Sections In Requirement Records

- Metadata.
- Current Understanding.
- Acceptance Criteria.
- Non-Goals.
- Timeline.
- Related Records.
- Git Trace.
- Validation Evidence.
- Open Questions.

Keep each section concise. Long analysis belongs in work notes, decisions, or harness documents.

## Source Discipline

Use source labels when ambiguity matters:

- `user-stated`: the user explicitly said it.
- `repo-observed`: observed from repository files, tests, command output, or Git history.
- `agent-inferred`: inferred by the Agent; should be reviewed before becoming a firm requirement.
- `external-reference`: based on external sources.

## Drift Controls

- Do not silently rewrite old intent. Append timeline entries.
- When current understanding changes, also create or link a `CHG-*`.
- When an assumption becomes confirmed, update its source label.
- When a bug reveals the old spec was incomplete, link the bug and update acceptance criteria.

