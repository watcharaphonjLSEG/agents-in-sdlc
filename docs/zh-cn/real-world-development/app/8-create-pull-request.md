---
title: "第 8 课 - 创建并合并功能 PR"
description: "一并审查筛选功能、指令、技能更新、QA 配置文件和测试，然后创建 PR 并使用 Agent Merge。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

筛选功能实现、指令更新、技能更新、质量保障（QA）配置文件和测试都已保存在同一个分支中。现在可以一起审查并创建拉取请求。星级评分拉取请求（PR）是您手动合并的；这次将让 **Agent Merge** 管理合并流程。

> [!NOTE]
> 在正常开发中，我们通常会将功能、指令更新、技能更新和 QA 代理拆分成几个独立的 PR。为了简化研讨会，您已在同一会话和分支中完成筛选和质量工作，并将所有更改放进这个 PR。

在本课程中，您将：

- 了解 Agent Merge 以及它如何自动管理 PR 合并生命周期；
- 检查完整的功能 PR 和验证证据；
- 仅在审查后授权 Agent Merge，并确认 PR 已合并。

## 场景

在整个筛选功能工作流中，您使用 Copilot 规划、实现并验证了功能。现在 Tailspin Toys 希望自动处理剩余 PR 工作，同时让开发人员保留合并授权权。

## 了解 Agent Merge

**Agent Merge** 会在 GitHub Copilot app 中自动处理合并拉取请求所需的剩余工作。启用后，应用会话会读取 PR 并处理阻塞项，包括修复失败的持续集成（CI）检查、回复审查评论，以及在需要时变基；GitHub 允许后会立即合并。该流程在后台运行，应用重启后仍会继续，并在 PR 合并后自动关闭。

之前都是您亲自选择 **Merge pull request**。Agent Merge 可以代为处理，但它编辑代码和合并的能力仍需要明确授权。授予合并权限前，请审查它获准执行的操作和已完成的工作。

## 使用 Agent Merge 管理 PR

所有代码都已创建并审查完毕，现在可以让 Agent Merge 管理 PR 流程。

1. 在代理选择器中选择 **Default agent**。
2. 选择 **Create PR** 旁的下拉菜单。
3. 选择 **Agent Merge**。按钮会更改为 **Agent Merge**。
4. 选择 **Agent Merge** 按钮，启动流程。只选择下拉菜单中的选项并不会启动该流程。

Agent Merge 随即开始工作，具体会：

- 创建包含标题和说明的拉取请求；
- 如果会话从议题启动，则在说明正文中引用相关议题；
- 对目标分支执行变基或处理潜在合并冲突；
- 监控 CI 流程，确保所有检查通过；
- 监控 PR 中其他开发人员或 Copilot 代码审查提供的反馈，并进行更新以解决这些意见；
- 可以选择在所有操作成功后自动合并 PR。

接下来，让 Agent Merge 在所有检查通过后合并 PR。

5. 授予合并权限前，审查 PR 差异和验证证据。
6. 选择 **Agent Merge** 旁的下拉菜单。
7. 确认 **Merge pull request** 旁有勾选标记。
8. 明确要求代理合并：

    ```plaintext
    Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
    ```

9. 跟进进度并处理报告的阻塞项。继续操作前，确认 PR 状态为 **Merged**；仅启用合并权限或代理仍在运行，并不代表已经成功合并。

> [!IMPORTANT]
> Agent Merge 不会绕过存储库保护规则，也不会弥补权限缺失。继续前，请先解决这些阻塞项。

## 总结和后续步骤

您已自动化开发流程中的多个部分，包括生成代码、测试和验证代码，以及处理拉取请求流程。在本课程中，您：

- 了解了 Agent Merge 以及它如何自动管理 PR 合并生命周期；
- 检查了完整的功能 PR 和验证证据；
- 仅在审查后授权 Agent Merge，并确认 PR 已合并。

接下来，[使用现有画布并创建分类画布][next-lesson]，探索使用代理检查、规划和可视化工作的更丰富方式。

## 资源

- [使用 GitHub Copilot app 管理议题和拉取请求][managing-issues-prs]
- [关于 GitHub Copilot app][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
