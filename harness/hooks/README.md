# Harness Hooks

Hooks are lifecycle check protocols for the KnowledgeBase workflow.

They are not executable scripts in this first version. They define when an Agent should pause and check context, rules, traceability, and documentation boundaries.

## Hook Files

- `session-start.md`: start-of-session context loading.
- `pre-plan.md`: checks before planning.
- `pre-implementation.md`: checks before changing business code.
- `post-implementation.md`: checks after business code changes.
- `pre-commit.md`: checks before committing knowledge-base changes.
- `documentation-update.md`: checks for human-facing documentation work.

## Execution Model

Use these hooks as checklist protocols. Do not create scripts or shell commands here unless a future decision explicitly adds executable automation.

