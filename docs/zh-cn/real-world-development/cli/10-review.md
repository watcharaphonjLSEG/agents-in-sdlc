---
title: "课程 10 - 总结和后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用的自定义项和更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

您已使用 GitHub Copilot CLI 完成 Tailspin Toys 的连续工作流。您：

- 准备了 Codespace、安装 Copilot CLI、探索项目并找到预置的筛选议题；
- 为游戏添加星级评分，在转发浏览器中审查结果，并手动合并了第一个拉取请求（PR）；
- 从筛选议题出发，在 Plan 模式下确定方案，在 Autopilot 模式下实现功能，并在 Interactive 模式下审查；
- 使用自定义指令引导代理、自定义现有的 `quality-checks` 技能，并使用它运行单元测试、lint 和类型检查；
- 添加 Playwright Model Context Protocol（MCP）服务器，并用它在真实浏览器中体验筛选功能；
- 创建并选择质量保障（QA）自定义代理，评估需求、覆盖率、技能结果和浏览器验证证据；
- 审查完整的筛选功能更改，并授权 Agent Merge 合并筛选 PR；
- 探索用于上下文、模型、会话共享和可选委派到云端代理的斜杠命令。

## 您交付的内容

本研讨会包括两个 PR 里程碑，每个里程碑都从更新后的 `main` 分支创建独立分支：

1. **星级评分：** 在游戏卡片上显示现有的 `starRating`，并明确显示尚未评分的状态。
2. **筛选功能和质量工作流：** 实现筛选功能、更新指令并将其应用到功能中、自定义 `quality-checks` 报告、创建 QA 配置文件，并添加相关测试。

从规划筛选功能到创建 PR，您一直使用同一对话和分支。为了简化研讨会，我们将这些更改放在一个 PR 中。

## 不同类型的验证

您通过多种方式检查代码：自动化测试、亲自使用浏览器检查，以及通过 MCP 让 Copilot 探索浏览器。`quality-checks` 技能运行单元测试、lint 和类型检查，并按您设置的新格式报告结果。QA 汇总这些结果，并在创建 PR 前审查需求和测试覆盖率。

新添加的测试应弥补真实的覆盖缺口；如果 QA 运行后不需要添加测试，也可能是正确结果。授权合并前，请审查代码和证据，并在更改后重新验证相关内容。

## 最佳实践

提供给 Copilot 的上下文和工具会影响它的工作。在本研讨会中，您更新了指令、自定义了技能、创建了 QA 配置文件并设置了 MCP 服务器。可以在不同对话中复用这些自定义项，并根据团队需求调整。指令定义标准，技能描述可重复的任务，自定义代理定义专业角色，MCP 服务器连接外部工具。请审查实际更改和工具结果，而不要只看代理的摘要。

根据任务选择**模式和模型**。使用 **Plan** 在开发前考虑方案；使用 **Interactive** 处理需要保持密切参与的目标明确的更改；使用 **Autopilot** 处理范围清晰的任务。日常编辑可以选择响应更快的模型；复杂工作则可选择能力更强的模型。

上下文和基础设施同样重要。清晰说明要构建**什么**、**为什么**以及**如何**构建，会显著影响输出。

## 更多功能

您已完成核心工作流。还可以了解一些其他 CLI 功能：

- 使用 `/review` 请求代码审查代理分析更改；
- 使用 `/rubber-duck` 讨论问题并获得另一种观点；
- 使用 `/fleet` 并行协调互相独立的子任务；
- 使用 `/worktree` 隔离单独的任务；
- 使用 `/delegate` 将任务交给 Copilot 云端代理。

## 后续步骤

持续使用工具是提升技能的最佳方式。可以用它处理生产代码、个人项目，或者多年来一直想构建却没时间动手的小应用。与团队分享经验，也向团队成员学习。最后，别忘了探索文档。

如果想继续从终端扩展 Tailspin Toys，可以学习可选的 [Foundry Backer Concierge 系列][foundry]。若想比较其他工作环境，可以探索 [VS Code 研讨会][vscode]、[GitHub Copilot app 研讨会][app]或 [Copilot 云端代理研讨会][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI 管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
