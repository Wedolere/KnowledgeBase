<div align="center">

# KnowledgeBase

**面向人与 AI 协作的长期工程记忆与 Harness。**

把碎片化讨论沉淀为可追溯的需求、决策、变更和交付证据，同时让业务代码始终留在它所属的项目中。

[![知识系统](https://img.shields.io/badge/知识系统-长期沉淀-2563EB?style=flat-square)](#它解决什么问题)
[![Agent Harness](https://img.shields.io/badge/Agent_Harness-协议驱动-0F766E?style=flat-square)](harness/workflow.md)
[![记录](https://img.shields.io/badge/记录-全程可追溯-B45309?style=flat-square)](index.md)
[![格式](https://img.shields.io/badge/格式-Markdown-24292F?style=flat-square&logo=markdown)](https://www.markdownguide.org/)

[English](README.en.md) · [快速开始](docs/zh-CN/getting-started.md) · [浏览索引](index.md) · [查看工作流](harness/workflow.md)

</div>

---

## 它解决什么问题

软件研发很容易丢失上下文：讨论在聊天窗口里，代码在业务仓库里，交付后却没人记得当初为什么这样改。KnowledgeBase 负责把这些信息重新连接起来。

| 你想知道 | 对应的长期记录 |
| --- | --- |
| 我们到底要做什么？ | 需求与简洁 Spec |
| 为什么方向发生变化？ | 变更与决策 |
| 什么地方出错，如何确认修复？ | Bug 与验证证据 |
| 哪段代码证明工作已经完成？ | 指向外部仓库的 Git 溯源 |
| 人和 Agent 应该怎样协作？ | Rules、Hooks、质量门禁与角色卡 |

> [!IMPORTANT]
> 这里是知识与溯源仓库，不是业务代码仓库。业务代码留在对应项目中；这里保存意图、证据和历史。

## 工作方式

```mermaid
flowchart LR
    A["讨论或项目事件"] --> B["需求、Bug、变更或决策"]
    B --> C["外部业务仓库"]
    C --> D["评审与验证"]
    D --> E["Git 溯源与时间线更新"]
    E --> B
```

每个有意义的事件只产生一次简洁更新。稳定 ID 与双向链接把需求意图和实现证据连接起来：

```text
REQ-2026-0001  ->  DEC-2026-0001  ->  TRACE-2026-0001
       |                                      |
       +------------ BUG-2026-0001 <----------+
```

## 从这里开始

**给人使用**

- 阅读[中文用户文档](docs/zh-CN/README.md)，了解快速开始、项目接入与常见问题。
- 通过 [index.md](index.md) 查看当前活跃记录和未关联事项。
- 从 [templates/](templates/) 选择对应模板开始记录。

**给 Agent 使用**

- 首先加载 [AGENTS.md](AGENTS.md)。
- 遵循[工作流协议](harness/workflow.md)和[质量门禁](harness/quality-gates.md)。
- 通过 [Agent 路由](harness/agent-routing.md)选择最小且必要的工作视角。
- 实现在外部业务项目完成，知识库只回写摘要、验证结果和 Git 证据。

## 仓库地图

```text
KnowledgeBase/
├── harness/        权威工作流、规则、Hooks 与 Agent 角色
├── templates/      记录模板与项目接入模板
├── projects/       外部业务项目的薄适配器
├── requirements/   需求与简洁 Spec
├── bugs/           缺陷、原因、修复与验证
├── changes/        对既有需求的正式变更
├── decisions/      长期架构与流程决策
├── stacks/         技术栈、工具链与环境知识
├── git-traces/     跨项目实现证据
├── work-notes/     排查、工作会话与复盘
└── docs/           面向人的非权威说明文档
```

## 设计原则

- **一事一更。** 保留高价值信号，不记录每个琐碎实现动作。
- **证据优先。** 标注信息来源，没有验证结果就不声称测试通过，没有哈希就不声称已提交。
- **稳定关联。** 使用稳定 ID、双向链接、时间线和明确的 `unlinked` 状态。
- **薄接入，少复制。** 共享 Harness，项目专属命令和约束留在对应项目附近。
- **权威边界清晰。** `AGENTS.md` 与 `harness/` 约束 Agent，`docs/` 只负责向人解释。

---

<div align="center">

让每一次交付的「为什么」「做了什么」和「如何证明」始终连在一起。

</div>
