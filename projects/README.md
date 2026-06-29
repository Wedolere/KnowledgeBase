# Projects

Business project adapters live here.

Each adapter connects an external business repository to this shared KnowledgeBase workflow without copying business code into the knowledge base.

Use `templates/project-adapter.md` for new project adapters.

Use `templates/project-agents.md` when creating the thin `AGENTS.md` inside a business repository.

## Adapter Purpose

A project adapter records stable project context:

- project name
- local repository path
- GitHub URL if available
- default branch
- stack references
- build, test, and lint commands
- important project paths
- project-specific Agent routing notes
- knowledge-base writeback rules

## Usage

When working in a business project:

1. Read the business project's local `AGENTS.md` if it exists.
2. Read the matching adapter in this directory if one exists.
3. Read the shared harness under `D:\KnowledgeBase\harness\`.
4. Make business code changes in the business repository.
5. Write long-lived requirements, bugs, changes, decisions, stack notes, and Git traces back to this knowledge base.
