---
title: "课程 9 - GitHub Copilot CLI 中的斜杠命令"
description: "探索用于管理上下文、选择模型、共享会话和可选委派到云端的斜杠命令。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

和其他优秀的 CLI 工具一样，GitHub Copilot CLI 提供了许多斜杠命令。通过这些命令，可以使用高级功能、查看后台信息并设置其他配置选项。您已经使用过 `/diff`、`/mcp`、`/skills`、`/agent` 和 `/pr` 等命令。接下来了解一些其他实用命令。

在本课程中，您将：

- 使用 `/context` 和 `/compact` 查看 Copilot 如何管理对话上下文；
- 使用 `/model` 查看可用模型；
- 了解如何使用 `/share` 导出或共享会话；
- 探索用于并行工作、工作树和委派任务到云端代理的可选命令。

## 场景

CLI 核心工作流已完成。现在了解一些其他功能：管理上下文、切换模型、共享会话，以及可选地将工作委派给 [Copilot 云端代理][about-cloud-agent]。

## 探索 Copilot CLI 上下文

处理规模较大或更复杂的任务时，可能会接近模型上下文窗口的容量上限。Copilot CLI 会在需要时自动压缩对话，您也可以使用斜杠命令查看或手动压缩上下文。

1. 返回 Codespace。如果 Copilot CLI 尚未打开，请在存储库根目录启动。
2. 输入：

   ```plaintext
   /context
   ```

3. 查看模型、当前 token 用量，以及上下文在系统指令、工具、消息和可用空间之间的分布。
4. 压缩对话：

   ```plaintext
   /compact
   ```

5. 再次输入 `/context` 并比较结果。如果对话本来就很短，变化可能不明显。

> [!NOTE]
> Copilot CLI 会在上下文窗口接近容量上限时自动压缩上下文。想自行决定压缩时机时，可使用 `/compact`。如果要切换到无关任务并开始全新对话，则使用 `/clear` 或 `/new`。

## 选择模型

不同模型各有优势，不同开发人员也有各自偏好。Copilot CLI 允许您查看并选择要使用的模型。

1. 输入：

   ```plaintext
   /model
   ```

2. 查看可用模型和用量信息。
3. 保留当前模型、选择其他模型，或按 <kbd>Esc</kbd> 关闭列表。

## 共享会话

团队成员之间共享经验可以帮助大家更好地使用 AI 工具。`/share` 命令可以将会话导出为 Markdown 或 HTML 文件、创建可共享链接，或发布 GitHub gist。

1. 输入 `/help`，查看当前安装版本中 `/share` 命令的选项。
2. 如果想共享此会话，请选择合适的目标，例如使用 `/share file` 导出本地 Markdown 文件。
3. 发送给他人或发布前，请先检查导出的内容。会话导出可能包含提示、回复和项目信息。

发布链接或 gist 是可选操作。不要发布团队不打算共享的存储库或对话内容。

## 可选：扩展并行工作或委派任务

核心研讨会已完成。Copilot CLI 还为大型任务提供了以下命令：

- `/fleet` 可以将互相独立的子任务分配给子代理并行执行；
- `/worktree` 可以为单独的任务创建隔离的 Git 工作树；
- `/delegate` 可以将任务交给 Copilot 云端代理异步处理，代理可能会创建拉取请求。

这些命令是可选的，因为它们可能会创建额外工作树或远程任务。试用前，请先开始一个新的、范围明确的任务，并通过正常工作流审查结果。若要进一步了解异步代理工作，请继续学习[云端代理研讨会][cloud-workshop]。

## 总结和后续步骤

Copilot CLI 斜杠命令可以帮助您配置工具、共享会话并查看其内部运行情况。在本课程中，您：

- 使用 `/context` 和 `/compact` 查看 Copilot 如何管理对话上下文；
- 使用 `/model` 查看可用模型；
- 了解了如何使用 `/share` 导出或共享会话；
- 探索了用于并行工作、工作树和委派任务到云端代理的可选命令。

Copilot CLI 还提供了更多斜杠命令和值得探索的功能。接下来，[回顾所学内容][next-lesson]，并了解后续学习资源。

## 资源

- [Copilot CLI 命令参考][cli-reference]
- [Copilot CLI 中的上下文管理][context-management]
- [关于 Copilot 云端代理][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
