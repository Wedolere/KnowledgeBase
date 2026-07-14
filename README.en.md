<div align="center">

# KnowledgeBase

**A durable memory and engineering harness for human-AI collaboration.**

Turn scattered conversations into traceable requirements, decisions, changes, and delivery evidence without mixing business code into the knowledge layer.

[![Knowledge System](https://img.shields.io/badge/Knowledge_System-Durable-2563EB?style=flat-square)](#what-it-solves)
[![Agent Harness](https://img.shields.io/badge/Agent_Harness-Protocol_Driven-0F766E?style=flat-square)](harness/workflow.md)
[![Records](https://img.shields.io/badge/Records-Traceable-B45309?style=flat-square)](index.md)
[![Format](https://img.shields.io/badge/Format-Markdown-24292F?style=flat-square&logo=markdown)](https://www.markdownguide.org/)

[简体中文](README.md) · [Get started](docs/README.md) · [Browse the index](index.md) · [Read the workflow](harness/workflow.md)

</div>

---

## What It Solves

Software work loses context easily: the conversation lives in one place, the code in another, and the reason behind a change disappears after delivery. KnowledgeBase keeps that context connected.

| Need | Durable record |
| --- | --- |
| What are we building? | Requirements and concise specs |
| Why did the direction change? | Changes and decisions |
| What failed and how was it verified? | Bugs and validation evidence |
| Which code proves the work happened? | Git traces to external repositories |
| How should humans and Agents collaborate? | Rules, hooks, quality gates, and role cards |

> [!IMPORTANT]
> This is a knowledge and traceability repository, not a business code repository. Business code stays in its own project; this repository preserves intent, evidence, and history.

## How It Works

```mermaid
flowchart LR
    A["Conversation or project event"] --> B["Requirement, bug, change, or decision"]
    B --> C["External business repository"]
    C --> D["Review and validation"]
    D --> E["Git trace and timeline update"]
    E --> B
```

Every meaningful event becomes one concise update. Stable IDs and backlinks connect intent to implementation evidence:

```text
REQ-2026-0001  ->  DEC-2026-0001  ->  TRACE-2026-0001
       |                                      |
       +------------ BUG-2026-0001 <----------+
```

## Start Here

**For people**

- Read the [human documentation](docs/README.md) or the [Chinese guide](docs/zh-CN/README.md).
- Use [index.md](index.md) as the current map of active and unlinked records.
- Start a record from the matching file in [templates/](templates/).

**For Agents**

- Load [AGENTS.md](AGENTS.md) first.
- Follow the [workflow protocol](harness/workflow.md) and [quality gates](harness/quality-gates.md).
- Select the smallest useful perspective through [Agent routing](harness/agent-routing.md).
- Keep implementation in the external project and write back only the summary, validation, and Git evidence.

## Repository Map

```text
KnowledgeBase/
├── harness/        Authoritative workflow, rules, hooks, and Agent roles
├── templates/      Reusable record and project-adapter templates
├── projects/       Thin adapters for external business repositories
├── requirements/   Requirements and concise specs
├── bugs/           Defects, causes, fixes, and verification
├── changes/        Accepted changes to existing requirements
├── decisions/      Durable architectural and workflow decisions
├── stacks/         Toolchain and environment knowledge
├── git-traces/     Cross-project implementation evidence
├── work-notes/     Investigations, sessions, and retrospectives
└── docs/           Human-facing, non-authoritative documentation
```

## Design Principles

- **One event, one update.** Preserve signal instead of narrating every implementation detail.
- **Evidence over confidence.** Label sources and never claim a test or commit without proof.
- **Stable links over loose notes.** Use durable IDs, backlinks, timelines, and explicit `unlinked` states.
- **Thin adapters over copied processes.** Share the harness while keeping project-specific commands near each project.
- **Clear authority boundaries.** `AGENTS.md` and `harness/` govern Agent behavior; `docs/` explains it to people.

---

<div align="center">

Built to keep the *why*, the *what*, and the *proof* connected.

</div>
