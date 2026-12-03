---
title: "练习 2 - GitHub Copilot 云端代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义指令][previous-lesson] |
|:--|

几乎所有组织都会遇到技术债务，例如尚未解决的安全问题、需要更新的旧代码，或因缺少时间而长期搁置的功能请求。GitHub Copilot 云端代理可自主执行更新代码、添加功能等任务。代理完成工作后，会创建一个草稿拉取请求，供开发人员审查。这样可以将繁琐任务交给代理处理，加快开发流程，让开发人员专注于更重要的工作。

通过 Copilot 云端代理，您将了解：

- 如何自定义代码生成环境；
- 如何确保操作安全；
- 清晰界定议题范围的重要性；
- 如何将议题分配给 Copilot。

## 场景

Tailspin Toys 有一些技术债务需要处理。最初负责创建网站的承包商没有留下完善的文档，事实上，代码完全缺少文档。团队希望首先为应用程序中所有导出的函数添加 TSDoc 文档注释。

此外，设计团队准备改进游戏发现体验。他们希望每个游戏详情页都显示相关游戏，也就是同一类别中的其他游戏。暂时不需要完善的实现，只需要能够用于用户体验验收测试的功能。虽然这项工作目前受阻，但还有优先级更高的议题需要处理。

这两项任务都可能被不断推迟，适合分配给 Copilot 云端代理。它可以异步处理任务，让开发人员先处理其他工作，之后再回来审查 Copilot 的成果并确认一切符合预期。

## 了解 GitHub Copilot 云端代理

[GitHub Copilot 云端代理](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)可以像开发人员一样在后台执行任务。您可以通过多种方式启动任务，例如[将 GitHub 议题分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配后，Copilot 会创建草稿拉取请求来跟踪进度、设置工作环境并开始处理任务。您可以在会话进行期间或完成后查看详情。解决方案准备好供您审查时，Copilot 会在拉取请求中提及您。

## 明确指令范围的重要性

GitHub Copilot 并非魔法，您仍然需要思考和规划。即使看似简单的操作，也可能包含复杂细节，因此[应谨慎界定云端代理任务的范围][cloud-agent-best-practices]。请把它当作 AI 编程伙伴：分阶段工作、学习、试验并逐步调整。生成式 AI 不会改变软件开发的基本原则。

## 本存储库中的自定义指令

前面的练习介绍了自定义指令及其作用。如果您已完成自定义指令的练习，就已经见过 `.github/copilot-instructions.md` 的效果；如果还没有，现在可以快速查看。将工作分配给 Copilot 云端代理前，请先只读查看存储库中的指令文件，以便稍后观察它们的影响。

在 GitHub 网页界面中打开以下文件；如果已有运行中的 codespace，也可以在那里打开：

- `.github/copilot-instructions.md`：查看 **Code standards** 部分，尤其留意 TypeScript 规范和 TSDoc 文档注释要求。
- `.github/instructions/unit-tests.instructions.md`：注意其 `applyTo` frontmatter，它会将指令应用于 `**/*.test.ts` 文件。

下一部分会将 `Code lacks documentation` 议题分配给云端代理。留意随后创建的拉取请求是否遵循这些指令，例如是否包含 TSDoc 文档注释、TypeScript 规范和文件注释头。稍后的练习还会再次审查这些内容。

## 为 Copilot 云端代理设置开发环境

无论由谁编写代码，通常都需要特定环境和设置脚本，以确保环境准备就绪。将任务分配给 Copilot 也一样，它会像软件工程师一样完成任务。

云端代理使用 [GitHub Actions][github-actions] 提供工作环境。您可以通过 `.github/workflows/copilot-setup-steps.yml` 文件配置[专用设置工作流][setup-workflow]，在代理开始工作前运行，以便安装所需的开发工具和依赖项。为方便实验流程并提供学习机会，本实验已预先配置好此工作流。它会确保 Copilot 可以使用 Node.js、项目依赖项、端到端测试所需的浏览器二进制文件，以及为单体 Astro 应用迁移并填充数据的 SQLite 数据库：

```yaml
name: "Copilot Setup Steps"

# 允许从存储库的“Actions”选项卡测试设置步骤
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 将权限限制为步骤实际需要的最低权限。Copilot 会使用自己的令牌执行操作。
    permissions:
      # 如果要在设置步骤中克隆存储库（例如安装依赖项），需要 contents: read 权限。如果不在设置步骤中克隆，步骤完成后 Copilot 会自动克隆。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # 前端/应用设置 - Node.js（整个应用现为 Astro + Drizzle/libSQL）
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # 迁移并填充本地 SQLite 数据库，以便构建和测试时拥有数据。
      - name: Set up the database
        run: npm run db:setup
```

该文件看起来与其他 GitHub 工作流相同，但有几个关键点：

- 其中只有一个名为 `copilot-setup-steps` 的作业。Copilot 开始处理拉取请求前，GitHub Actions 会运行此作业。
- 注意 `workflow_dispatch` 触发器。它允许您从存储库的 **Actions** 选项卡手动运行工作流，以便测试其是否成功，而不必等待 Copilot 启动。

## 添加文档

大家都知道文档很重要，但多数项目的文档要么已经过时，要么完全缺失。这类技术债务往往长期得不到处理，降低团队效率，也让代码维护和新成员入职更加困难。Copilot 擅长生成文档，因此这是分配给 Copilot 云端代理的理想任务。它会在后台生成所需文档，您将在后续练习中审查其成果。

1. 在新的浏览器选项卡中打开 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新议题对话框。
4. 选择 **Blank issue** 创建空白议题。
5. 将 **Title** 设置为 `Code lacks documentation`。
6. 将 **Description** 设置为：

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. 选择 **Create** 创建议题。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

    ![将 Copilot 分配给议题](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。
10. 选择 **Pull Requests** 选项卡。
11. 打开新生成的拉取请求（PR），标题可能类似于 `[WIP]: Code lacks documentation`。如果列表中尚未显示新 PR，请稍等片刻并刷新浏览器窗口。
12. 几分钟后，您应该会看到 Copilot 创建的待办事项列表。

> [!NOTE]
> Copilot 可能需要几分钟才能在 PR 中显示待办事项列表。它需要先创建环境（运行前面介绍的工作流）、分析项目并确定最佳解决方案。

13. 查看待办事项列表和即将执行的任务。
14. 向下滚动 PR 时间线，查看 Copilot 已开始处理议题的更新。
15. 选择 **View session** 按钮。

    ![Copilot 会话视图](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 如未看到更新后的状态指示器，可能需要刷新窗口。

16. 浏览实时会话，观察 Copilot 如何解决问题，包括探索代码并了解当前状态、暂停思考并决定合适的计划，以及编写代码。

这可能需要几分钟。Copilot 云端代理的主要目标之一是异步执行任务，让我们能处理其他工作。接下来，我们会利用这一点：先为云端代理再分配一项任务，然后编写代码，为应用程序添加功能。

## 为游戏详情页添加相关游戏

如前所述，GitHub Copilot 云端代理的一大优点是可以拆分工作：您处理一组任务，代理处理另一组。即使为设计团队添加相关游戏部分不一定需要太长时间，也可以把时间用在其他任务上。现在就把这项工作分配给 Copilot 云端代理。

1. 返回 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新议题对话框。
4. 选择 **Blank issue** 使用空白模板。
5. 将 **Title** 设置为 `Show related games on the game details page`。
6. 将 **Description** 设置为：

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. 选择 **Create** 创建议题。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

    ![将 Copilot 分配给议题](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

很快，您应该会在议题的第一条评论中看到一组 👀，表示 Copilot 已开始处理。

![Copilot 使用 eyes 表情表示正在处理议题](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 正在处理第二项请求。它的工作方式类似软件工程师，因此您不必一直监控，等任务完成后再审查即可。现在可以开始了解如何创建和使用自定义代理。

## 总结和后续步骤

本课介绍了 [GitHub Copilot 云端代理][copilot-agents]。您可以将议题分配给云端代理，让它异步处理技术债务、开发新功能，或协助将代码迁移到其他框架。

您已了解以下内容：

- 自定义代码生成环境；
- 确保操作安全；
- 清晰界定议题范围的重要性；
- 将议题分配给 Copilot。

Copilot 云端代理正在后台处理任务。接下来，我们将了解如何创建和使用自定义代理。[Copilot 云端代理也可以使用 MCP 服务器][cloud-agent-mcp]，并可使用前面模块介绍的自定义指令。

## 资源

- [关于 Copilot 云端代理][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云端代理设置工作流的最佳实践][cloud-agent-best-practices]

| [下一课：自定义代理 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
