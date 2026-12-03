---
title: "练习 5：迭代优化 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理代理][previous-lesson] |
|:--|

## 审查工作

在本实验中，您已与 GitHub Copilot 协作完成了多项改善用户体验和添加功能的任务。您要求 Copilot 为代码添加文档、实现供设计团队迭代的相关游戏功能，以及实现包括高对比度和浅色模式切换在内的无障碍功能。接下来，我们将查看代码更改，并在必要时向 Copilot 提供反馈，进一步改进成果。

### 场景

如前所述，生成式 AI 不会改变软件设计和 DevOps 的基本原则。我们始终需要审查生成的代码，并遵循正常的 DevOps 流程。接下来，在允许团队其他成员参与审查之前，先审查 GitHub Copilot 为添加文档、相关游戏功能和无障碍功能提出的更改。

## GitHub Copilot 云端代理的安全性

Copilot 云端代理会异步且无人监督地执行任务，因此我们设置了一些安全限制，以确保操作安全：

- Copilot 对存储库只有读取权限，并且仅对用于编写代码的分支具有写入权限。
- 云端代理在 GitHub Actions 中运行，并创建独立、临时的工作环境。
- 任何 GitHub Actions 工作流都必须经过人工批准才能运行。
- 默认情况下，[对外部资源的访问受到限制](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)，包括对 MCP 服务器的访问。

## 审查生成的文档

首先，查看 GitHub Copilot 云端代理创建的第一个拉取请求（PR）：为代码添加文档。我们将使用 GitHub.com 上的标准 PR 界面完成此操作。

> [!NOTE]
> 查看 PR 时，您可能会看到 GitHub Copilot 被防火墙阻止的警告。这是**正常现象**，因为 Copilot 默认只能有限访问外部资源，包括外部 MCP 服务器。如有需要，可以[自定义或禁用 Copilot 云端代理防火墙][agent-firewall]。

1. 返回 github.com 上的存储库。
2. 选择 **Pull Requests**，打开拉取请求列表。
3. 打开标题类似 **Add missing documentation** 的拉取请求；标题也可能更加具体。

> [!NOTE]
> 如果 Copilot 仍在处理任务，拉取请求标题中会显示 **[WIP]**。此时请等待 Copilot 完成工作，这可能需要几分钟。您可以休息片刻，或回顾目前学到的内容。

4. PR 准备就绪后，选择 **Files changed** 选项卡并审查更改。

    ![Files changed 选项卡](../../../_images/shared-pr-files-changed.png)

5. 查看新添加的 TSDoc 文档注释及其他文档。具体更改会有所不同。

    查看更改时，留意 TSDoc 文档注释、TypeScript 规范和文件注释头。这些内容来自您在练习 2 开始时查看的自定义指令文件。

6. 审查更新并确认符合预期后，返回 **Conversation** 选项卡并向下滚动。
7. 查看是否有工作流正在等待批准。
8. 如果有工作流等待批准，请选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. 您应该会看到工作流排入拉取请求检查队列。如果一切正常，单体 Astro 应用的项目检查就会通过。这可能需要几分钟。

## 向 GitHub Copilot 请求更改

与 Copilot 协作并非单向过程。您可以像在团队成员的拉取请求中那样，在 PR 评论或代码行内评论中提及 Copilot。Copilot 会读取评论，并启动新的会话来处理请求。由于结果具有非确定性，我们无法提供唯一、固定的提示文字。您可以请 Copilot：

- 为每个代码文件添加简短的文件注释头；
- 为 TypeScript 和 Astro 文件添加 TSDoc 文档注释；
- 创建 README，介绍 Astro 应用的结构。

1. 在评论中使用 **@copilot** 提及 Copilot，并请求它修改生成的文档。可以使用上面的建议，也可以提出其他希望为代码库补充的文档要求。
2. 选择 **View Session**，观察 Copilot 执行修改。注意它会启动新会话来完成更新。
3. 选择 **Back to pull request** 返回拉取请求。

    ![Back to pull request](../../../_images/ex7-back-to-pr.png)

4. Copilot 完成更改后，拉取请求中会出现新的提交。
5. 选择 **Files changed** 选项卡审查更改。

可以继续迭代，直到满意为止。完成后，可以将 PR 从草稿转换为准备审查状态，然后合并到 main 分支。

![将 PR 转为可审查状态](../../../_images/ex7-ready-for-review.png)

## 审查相关游戏功能

现在查看 Copilot 为解决“在游戏详情页显示相关游戏”议题而创建的 PR。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests** 选项卡。
3. 选择标题类似 **Show related games on the game details page** 的 PR，标题也可能更加具体。
4. 选择 **Files changed** 选项卡，审查生成的代码。
5. 审查更新并确认符合预期后，返回 **Conversation** 选项卡并向下滚动。
6. 查看是否有工作流正在等待批准。
7. 如果有工作流等待批准，请选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

8. 您应该会看到工作流排入拉取请求检查队列。如果一切正常，单体 Astro 应用的项目检查就会通过。这可能需要几分钟。
9. **可选：** 您也可以在 Codespace 中切换到该分支，手动测试相关游戏功能。打开 Codespace 终端并运行以下命令，将 `<branch-name>` 替换为 Copilot 创建的分支名称，例如 **copilot/fix-8**：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot 已实现相关游戏功能。与之前一样，可以继续迭代并要求云端代理更新，例如调整显示的相关游戏数量，或添加文件注释头和 TSDoc 文档注释（请记住，分配此任务时，您还没有更新自定义指令）。如要提出这些请求，可以在 **Conversation** 选项卡中添加评论，Copilot 会读取评论并启动新会话。

## 审查无障碍功能

最后，审查通过无障碍自定义代理实现的功能。此 PR 应同时包含练习 3 中要求的高对比度模式，以及在练习 4 的代理控制台中追加要求的浅色模式。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests** 选项卡。
3. 选择标题类似 **Add high contrast mode to website** 的 PR，标题也可能更加具体。

> [!NOTE]
> 如果 Copilot 仍在处理任务，拉取请求标题中会显示 **[WIP]**。此时请等待 Copilot 完成工作，这可能需要几分钟。

4. 选择 **Files changed** 选项卡，审查生成的代码。
5. 查看实现，特别留意：
   - 用于切换模式的 UI 组件；
   - 用于保存用户偏好的本地存储；
   - 高对比度和浅色模式的 CSS 或样式更改；
   - 无障碍属性（ARIA 标签、键盘导航等）；
   - 管理模式切换的 JavaScript/TypeScript 代码。

6. 审查更新并确认符合预期后，返回 **Conversation** 选项卡并向下滚动。
7. 查看是否有工作流正在等待批准。
8. 如果有工作流等待批准，请选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. 您应该会看到工作流排入拉取请求检查队列。如果一切正常，单体 Astro 应用的项目检查就会通过。这可能需要几分钟。
10. **可选：** 您可以在 Codespace 中切换到该分支，手动测试无障碍功能。打开终端并运行以下命令，将 `<branch-name>` 替换为 Copilot 创建的分支名称：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    随后启动应用程序，并在浏览器中测试高对比度和浅色模式切换，确认功能正常且在重新加载页面后仍会保留设置。

您可以看到，无障碍自定义代理帮助 Copilot 遵循无障碍最佳实践实现功能。如果发现任何无障碍问题或改进机会，可以像处理前面几个 PR 一样，在评论中提及 **@copilot** 并请求更新。

## 可选练习 — 继续委派任务

云端代理最适合处理真实的待办事项，让您可以先专注于其他工作。可以在自己的存储库中创建更多议题并分配给 Copilot，以养成这种协作习惯。以下是一些建议：

- 在游戏详情页创建支持者意向表单；
- 在游戏列表页实现分页；
- 为数据访问辅助函数添加输入验证和错误处理。

## 总结

您已完成云端代理实验环境。通过这些课程，您：

- **检查了存储库附带的自定义指令文件，** 以便之后观察它们对云端代理输出的影响；
- **将议题分配给 Copilot 云端代理，** 并观察它设置环境、制定计划并异步执行任务；
- **创建并使用自定义代理，** 实现高对比度和浅色模式切换；
- **使用 Copilot 代理页面作为控制台，** 监控并引导无障碍会话；
- **审查并迭代云端代理的拉取请求，** 使用 `@copilot` 请求更改并批准工作流。

## 回顾与后续步骤

您已完成云端代理实验环境。若想继续探索，其他实验环境可以补充练习不同的使用方式：

- 🖥️ **[VS Code 实验环境](../../vscode/)** — 在 IDE 中直接使用 Copilot Chat 代理模式并集成 MCP。
- 💻 **[CLI 实验环境](../../cli/)** — 在终端中完成两项经过审查的更改，使用 Plan 和 Autopilot 模式、代理技能、自定义 QA 代理、Playwright MCP、Agent Merge，以及可选的 `/delegate` 云端代理连接。

在自己的存储库中，可以尝试以下后续任务：

- 将重构或测试覆盖率议题分配给云端代理；
- 为其他领域创建自定义代理；
- 为不同技术栈设置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 代理][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云端代理设置工作流最佳实践][cloud-agent-best-practices]
- [配置 Copilot 云端代理防火墙][agent-firewall]

---

| [← 上一课：管理代理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
