# Workflow Protocol

This workflow is the default operating protocol for the knowledge base. It is intentionally generic so it can support many business repositories without becoming tied to any one of them.

## Principles

- The spec is the shared source of truth for human and Agent work.
- Business code changes happen in business repositories, not here.
- This workspace records why work happened, what changed, how it was validated, and which Git references prove it.
- Requirement records stay concise; workflow rules stay detailed.
- Every event should be linkable by stable ID.
- Durable rules live in `harness/rules/`.
- Lifecycle checks live in `harness/hooks/`.

## Lifecycle Hooks

Use the hook protocols as checkpoints during normal work:

- `hooks/session-start.md`: load workspace, project, and harness context.
- `hooks/pre-plan.md`: search related records and choose Agent perspectives before planning.
- `hooks/pre-implementation.md`: confirm readiness before business code changes.
- `hooks/post-implementation.md`: record Git trace, validation evidence, and follow-ups.
- `hooks/pre-commit.md`: check staged knowledge-base changes before committing.
- `hooks/documentation-update.md`: update human docs only when explicitly requested.

## Standard Flow

### 1. Intake

Use this step when a new idea, request, defect, or workflow improvement appears.

Inputs:

- User request or discussion.
- Existing requirement, bug, change, decision, or stack records.
- Optional business repository observations.

Actions:

- Search for related records before creating new ones.
- Decide whether this is a requirement, bug, change, decision, stack update, or work note.
- If uncertain, create a concise work note and mark relationships as `unlinked`.

Outputs:

- New or updated `REQ-*`, `BUG-*`, `CHG-*`, `DEC-*`, `STACK-*`, `TRACE-*`, or work note.

### 2. Requirement Framing

Use this step when the work is a new or materially changed feature.

Required Agent perspectives:

- `business-analyst` for business context and user scenarios.
- `product-manager` for scope, priority, and acceptance criteria.
- `spec-writer` for the final concise requirement record.

Outputs:

- A `REQ-*` record with current understanding, scope, non-goals, acceptance criteria, open questions, and source labels.

### 3. Spec Readiness

A requirement is ready for implementation only when:

- Current understanding is clear.
- Acceptance criteria are concrete enough to verify.
- Non-goals are recorded when they prevent scope drift.
- Open questions are either answered or explicitly accepted as deferred.
- Important assumptions are labeled.

If these conditions are not met, keep the requirement in `draft`.

### 4. Technical Planning

Use this step when a change has implementation risk, architectural impact, compatibility concerns, or cross-system effects.

Required Agent perspectives:

- `architect` for design boundaries and risk.
- `qa-analyst` for test scenarios.
- `security-reviewer` if a future role is added and the work involves auth, permissions, secrets, user data, payment, or network exposure.

Outputs:

- Concise technical notes in the requirement.
- `DEC-*` when there is a durable design decision.

### 5. Implementation Record

After business code changes happen in the external repository, update the knowledge base.

Record:

- Business project name.
- Local repository path.
- Branch.
- Commit hash or pending commit status.
- PR or issue link if available.
- Short change summary.
- Validation commands and results.
- Related `REQ-*`, `BUG-*`, `CHG-*`, and `DEC-*`.

Do not copy implementation code into this workspace.

### 6. Bug Record

Use a `BUG-*` record when behavior is wrong, regressed, unclear, or unexpectedly different from the accepted requirement.

Required:

- Symptom.
- Expected behavior.
- Actual behavior.
- Related `REQ-*`, or `unlinked`.
- Root cause if known.
- Fix summary.
- Validation result.

If the bug changes the requirement, create a `CHG-*` record too.

### 7. Change Record

Use a `CHG-*` record when the intended behavior changes after the requirement exists.

Required:

- Related `REQ-*`.
- Before.
- After.
- Reason.
- Impact.
- Whether acceptance criteria changed.
- Git trace if implementation followed.

### 8. Review and QA

Use this step after implementation or after a substantial spec change.

Required Agent perspectives:

- `code-reviewer` for defects, regression risk, maintainability, and missing tests.
- `qa-analyst` for scenarios, boundary cases, and verification evidence.

Outputs:

- Updated requirement timeline.
- Bug or change records if new issues are found.
- Validation summary.

### 9. Close or Continue

Move the record state based on evidence:

- `implemented` when done and validated.
- `changed` when the requirement has materially shifted.
- `paused` when blocked or intentionally deferred.
- `archived` when no longer active but retained for history.

## One Event, One Update

Each completed meaningful event should update the knowledge base once:

- One feature delivery.
- One bug fix.
- One confirmed requirement change.
- One important decision.
- One cross-repository trace.
- One workflow or harness change.

Avoid noisy updates for every tiny implementation detail.
