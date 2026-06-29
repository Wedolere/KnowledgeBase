# Hook: Documentation Update

Use this hook only when the user explicitly asks to create or update human-facing documentation.

## Inputs

- User documentation request.
- Related `docs/` files.
- Relevant authoritative rules under `AGENTS.md` and `harness/`.

## Checks

- Confirm the target belongs under `docs/`.
- Confirm the document says it is human-facing and not authoritative for Agent execution when appropriate.
- Confirm workflow definitions are not introduced only in `docs/`.
- If documentation describes workflow behavior, verify it matches `AGENTS.md` and `harness/`.
- If a workflow rule must change, update `harness/` through `harness/change-protocol.md` instead.

## Outputs

- Updated human-facing documentation.
- No change to workflow authority unless explicitly handled through harness change protocol.

