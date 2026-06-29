# Workspace Boundary Rule

This KnowledgeBase records durable context. It is not a business code repository.

## Allowed

- Requirements, specs, decisions, bugs, changes, work notes, stack notes, and Git traces.
- Harness workflow protocols, Agent role cards, rules, hook protocols, and templates.
- Human-facing documentation under `docs/`.
- Project adapters that reference external repositories.

## Not Allowed

- Business source code.
- Copied business project directories.
- Build outputs, dependency folders, generated runtime files, binaries, archives, logs, dumps, or snapshots.
- Real secrets, credentials, tokens, private customer data, raw production logs, or database dumps.
- Business package/build files such as `package.json`, `pom.xml`, `build.gradle`, `Cargo.toml`, or `requirements.txt`, unless they are quoted inside documentation as examples.

## Required Behavior

When business code must change, work in the business repository and record only summary, Git trace, validation, and related IDs here.

