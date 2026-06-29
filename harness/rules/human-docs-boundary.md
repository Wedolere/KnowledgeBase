# Human Documentation Boundary Rule

The `docs/` directory is for human-facing documentation only.

## Rule

Do not use `docs/` as the authoritative source for Agent analysis, planning, quality gates, writeback rules, or workflow decisions.

## Authority Order

1. `AGENTS.md`
2. `harness/`
3. Templates and project adapters
4. `docs/` for human explanation only

## When To Read Or Update Docs

Read or update `docs/` only when the user explicitly asks for:

- Human-facing documentation.
- User guides.
- Onboarding docs.
- FAQs.
- Documentation localization.

If `docs/` conflicts with `AGENTS.md` or `harness/`, follow `AGENTS.md` and `harness/`.

