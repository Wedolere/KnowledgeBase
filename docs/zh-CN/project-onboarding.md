# 接入业务项目

> 本文档仅供人阅读，不作为 Agent 执行流程的权威来源。执行规则以 `AGENTS.md` 和 `harness/` 为准。

## 推荐接入方式

使用“通用 Skill + 项目 AGENTS.md + 知识库项目登记”的组合。

- 通用 Skill：`knowledgebase-workflow`
- 项目侧入口：业务项目根目录的 `AGENTS.md`
- 知识库侧登记：`D:\KnowledgeBase\projects\<project-name>.md`

## 项目侧 AGENTS.md

每个业务项目只需要一份很薄的 `AGENTS.md`。

它应该说明：

- 本项目遵循 `D:\KnowledgeBase` 的共享工作流。
- 开发前要读取哪些知识库规则。
- 本项目的构建、测试、Lint 命令。
- 本项目的重要路径。
- 完成后如何回写知识库。

可以从 `templates/project-agents.md` 创建。

## 知识库项目登记

长期稳定的项目信息放在 `projects/` 下。

项目登记文件应该记录：

- 项目名。
- 本地仓库路径。
- GitHub 地址，如有。
- 默认分支。
- 技术栈或 Stack 记录。
- 构建、测试、Lint 命令。
- 项目特有约束。
- Git 溯源规则。

可以从 `templates/project-adapter.md` 创建。

## 接入后的正常流程

1. 在业务项目中提出需求。
2. Agent 通过 skill 或项目 `AGENTS.md` 读取知识库流程。
3. Agent 查找或创建相关 `REQ-*`。
4. 业务代码在业务项目中修改。
5. 完成后回写知识库，记录需求、Bug、变更或 Git trace。

