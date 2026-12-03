---
title: "练习 5 - 监控和管理代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义代理][previous-lesson] |
|:--|

启用 GitHub Copilot 代理模式后，它会自主工作：探索代码库、提出更改、编辑文件并运行命令。由于这些工作实时发生在您的计算机上，VS Code 中的 Copilot Chat 会持续显示每次工具调用和文件编辑。您可以内联审查每项差异、接受或拒绝单个更改，并通过后续提示引导对话、完善或扩展工作，全程无需离开编辑器。

在本练习中，您将：

- 实时监控无障碍代理的工作；
- 审查并接受建议的文件编辑；
- 在会话进行期间引导代理添加浅色模式切换，并保留高对比度模式。

## 场景

[练习 4][previous-lesson] 中的无障碍自定义代理正在实现高对比度模式。工作进行期间，设计团队又提出了一项需求：他们也希望增加浅色模式切换，供觉得默认主题太暗的用户使用。您无需从头开始新对话，而是引导当前会话扩展工作。

## 监控 Copilot 的进度

Copilot Chat 视图会显示代理执行的每个步骤，包括探索的文件、运行的命令和提出的编辑。每项文件编辑都会在聊天中内联显示差异，并附有 **Keep** 和 **Undo** 控件。

1. 返回练习 4 中使用的 Copilot Chat 视图。
2. 代理工作时滚动聊天内容，查看每次工具调用。您会看到它读取文件、编辑文件，以及请求运行的终端命令。
3. 代理提出文件编辑时，差异会内联显示：
    - 选择 **Keep** 接受更改；
    - 选择 **Undo** 撤销更改，让代理再次尝试。
4. 也可以打开聊天顶部的 **Files changed** 指示器，查看该会话中代理修改的全部文件。

> [!NOTE]
> 如果工具调用请求权限（例如要运行终端命令），代理会暂停并显示 **Allow** 提示。只批准您信任的命令。

5. 等待代理完成高对比度模式。完成后应会看到总结更改内容的消息。

## 引导代理添加浅色模式

高对比度模式已实现，现在继续在同一对话中添加浅色模式切换。由于继续使用相同的聊天会话，代理会保留前面工作的所有上下文，包括修改的组件、使用的样式方案和本地存储模式。

1. 在 Copilot Chat 输入框中发送以下后续提示：

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. 代理会接着此前工作，探索已经完成的更改，并提出浅色模式相关的更新。
3. 与审查高对比度模式相同，逐项检查新编辑。使用 **Keep** 或 **Undo** 处理每项差异。
4. 如果代理偏离预期（例如尝试以您不喜欢的方式重构切换 UI），可以选择聊天输入框旁的 **Stop** 按钮停止它，然后发送澄清后的后续消息。

> [!TIP]
> 引导进行中的会话比从头开始更快。可以使用后续提示提出调整（例如“简化 CSS，改用 CSS 变量，不要重复选择器”）、纠正方向（例如“不要添加第三个切换项，把浅色模式整合进现有设置面板”）或扩展范围（例如“也为两个切换项添加键盘快捷键”）。

## 审查工作集

提交工作前，快速检查代理修改的全部内容。

1. 在 VS Code 中打开 **Source Control** 视图。
2. 查看所有更改的文件。您应该会看到 Astro 组件、样式和相关测试的更新。
3. 打开几个更改过的文件并查看差异。确认其中体现了无障碍自定义代理要求的模式，包括 ARIA 属性、键盘导航、语义化 HTML 和本地存储持久化。
4. 确认满意后，在 Source Control 面板中暂存并提交更改。下一课会发布这些更改。

## 总结和后续步骤

您使用 Copilot Chat 代理模式监控并引导正在进行的会话：查看陆续生成的文件编辑、接受或拒绝更改，并发送后续提示来扩展工作，同时保留现有上下文。

在本课程中，您了解了：

- 实时监控代理工作；
- 接受或拒绝单个文件编辑；
- 通过后续提示引导正在进行的会话。

在[下一课][next-lesson]中，您将把无障碍功能发布为拉取请求，并审查本实验中本地自定义代理生成的更改。

## 资源

- [VS Code 中的 Copilot Chat][copilot-chat-vscode]
- [使用代理模式][agent-mode]

---

| [← 上一课：自定义代理][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
