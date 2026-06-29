# KnowledgeBase Agent Rules

This workspace is a long-lived knowledge base. It records requirements, specs, workflow rules, decisions, bugs, changes, stack notes, and Git trace context.

It is not a business code repository.

## Hard Boundaries

- Do not add business source code to this workspace.
- Do not copy project directories into this workspace.
- Do not create build, package, dependency, or runtime files for a business project here.
- Do not store real secrets, tokens, credentials, customer private data, or raw production logs.
- Do not use this workspace as a scratch directory for generated artifacts.
- If business code must be changed, switch to the relevant business repository and only record the summary and trace here.

Examples of files that usually do not belong here:

- `src/`, `app/`, `lib/`, `dist/`, `build/`, `target/`, `node_modules/`
- `package.json`, `package-lock.json`, `pnpm-lock.yaml`, `pom.xml`, `build.gradle`, `Cargo.toml`, `requirements.txt`
- compiled binaries, generated assets, test snapshots, database dumps, raw log archives

## Allowed Content

- Markdown requirements, specs, decisions, bugs, changes, review notes, work notes, and stack files.
- Small structured metadata files when they support the knowledge base itself.
- Templates and process documentation.
- Project adapters under `projects/` that reference external business repositories.
- Human-facing documentation under `docs/`.
- Git trace records that reference external repositories by path, branch, commit, PR, issue, command, and result.

## Harness Layers

- `harness/rules/` contains durable policy rules for workspace boundaries, recording, source labels, and human documentation separation.
- `harness/hooks/` contains lifecycle check protocols. These are not executable scripts in the current version.
- `harness/agents/` contains reusable Agent role cards.
- `harness/*.md` contains the main workflow, state, linking, quality, routing, and change protocols.

## Human Documentation Boundary

The `docs/` directory is for human-facing documentation only.

- Do not use `docs/` as the authoritative source for Agent analysis, planning, quality gates, writeback rules, or workflow decisions.
- Use `AGENTS.md` and `harness/` as the authoritative workflow sources.
- Read or update `docs/` only when the user explicitly asks for human-facing documentation, user guides, onboarding docs, FAQs, or documentation localization.
- If `docs/` conflicts with `AGENTS.md` or `harness/`, follow `AGENTS.md` and `harness/`.
- Human documentation may explain the workflow, but it must not define new workflow rules by itself.

## Recording Policy

- Use "one event, one update" as the default.
- Requirement-related records should stay concise and traceable.
- Harness, workflow, Agent, and process-design documents should be detailed enough to guide future work.
- Always prefer updating an existing related `REQ-*` record before creating a new one.
- If a relationship cannot be confirmed, mark it as `unlinked` and list the item in `index.md`.

## Source Labels

When recording conclusions, mark the source when it matters:

- `user-stated`: explicitly stated by the user.
- `repo-observed`: observed from a business repository or command output.
- `agent-inferred`: inferred by an Agent and should be treated as less certain.
- `external-reference`: derived from external documentation or references.

## Git Trace Policy

This workspace records external Git references. It does not embed external repositories.

For each completed business change, record the relevant project name, repository path, branch, commit hash, PR or issue link if available, summary, validation command, result, and related `REQ-*`, `BUG-*`, or `CHG-*`.

For cross-repository or cross-requirement work, create a `TRACE-YYYY-NNNN` record in `git-traces/`.

## Required Update Behavior

When updating this knowledge base:

1. Search for an existing related requirement, bug, change, decision, stack, or trace.
2. Preserve existing context and append new timeline entries instead of overwriting history.
3. Keep current-state sections concise and update them when they become outdated.
4. Put detailed workflow reasoning in `harness/`, not in individual requirement records.
5. Apply the relevant lifecycle checks in `harness/hooks/`.
6. Keep every new record linkable by stable ID.
