# KnowledgeBase

This repository is a durable knowledge base for requirements, specs, workflow rules, decisions, bugs, changes, stack notes, and Git trace context.

Business code belongs in business repositories. This repository records knowledge and traceability.

## Human Documentation

- [中文用户文档](docs/zh-CN/README.md)
- [Human documentation index](docs/README.md)

Human documentation is explanatory only. Agent execution rules live in `AGENTS.md` and `harness/`.

## Agent Entry Points

- [Agent rules](AGENTS.md)
- [Workflow protocol](harness/workflow.md)
- [Quality gates](harness/quality-gates.md)
- [Agent routing](harness/agent-routing.md)

## Main Directories

- `harness/`: authoritative workflow protocols.
- `templates/`: record and adapter templates.
- `projects/`: external business project adapters.
- `requirements/`, `bugs/`, `changes/`, `decisions/`, `stacks/`, `git-traces/`, `work-notes/`: knowledge records.

