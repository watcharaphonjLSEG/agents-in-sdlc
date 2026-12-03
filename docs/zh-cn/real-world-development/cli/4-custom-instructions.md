---
title: "课程 4 - 使用自定义指令引导 Copilot"
description: "查看存储库指令，添加文档标准，并将其应用于筛选功能代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

使用生成式 AI 时，上下文至关重要。如果任务需要以特定方式完成，应确保 Copilot 可以获取相应指导。[指令文件][instruction-files]不仅说明您希望编写什么代码，也说明代码应如何组织。现在您已实现筛选功能，可以查看 Copilot 使用的指令，添加文档标准，并将其应用到代码中。

在本课程中，您将：

- 了解存储库指令和按路径应用的指令文件如何传递给代理；
- 更新指令文件，确保遵循编码标准；
- 查看指令文件对代码的影响。

## 场景

Tailspin Toys 和其他优秀的软件开发团队一样，制定了一系列开发规范和要求，包括：

- 注释应解释意图和不明显的决策，而不是复述代码；
- `db/` 和 `src/lib/` 中导出的函数应使用 TSDoc/JSDoc 说明用途、参数和返回值（如有可注入的 `db` 参数，也应予以说明）；
- 可复用的 Astro 组件应说明其 `Props` 接口，并在相关代码发生更改时及时更新注释；
- 保留现有格式和 lint 指引。

使用指令文件可以确保 Copilot 获得适当的信息，从而按照这些开发实践完成任务。

## 指令文件

自定义指令可以向 Copilot 提供上下文和偏好设置，帮助它更好地理解您的编码风格和要求。您可以指定首选编码规范、库，甚至喜欢的注释形式，从而引导 Copilot 提供更相关的建议和代码片段。您可以创建适用于整个存储库的指令，也可以为特定任务或文件类型创建指令。

指令文件有两种：

- `.github/copilot-instructions.md`：单个指令文件，会随该存储库的**每个**请求一起发送给 Copilot。此文件应包含与大多数请求相关的项目级指导。
- `.github/instructions/*.instructions.md`：为特定语言、文件类型或任务提供指引的文件。

> [!NOTE]
> 其他指令格式及其支持情况会因环境而异。使用特定格式前，请查阅[自定义指令支持参考][custom-instructions-support]。

## 查看本项目中的自定义指令文件

入门项目已附带一组指令文件。更改之前，先查看现有文件并了解其作用。

1. 返回 Codespace。
2. 在 Codespaces 编辑器（而不是终端）中打开 `.github/copilot-instructions.md`。
3. 查看文件中的项目简介和编码指引。这些指令适用于您在此存储库中与 Copilot 的所有交互。
4. 打开 `.github/instructions` 文件夹并浏览其中的文件。您会看到适用于 Astro 文件、Drizzle 数据层、测试等内容的指令。
5. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo` 字段，它设置了用于确定指令适用文件的 glob。
6. 打开 `.github/instructions/drizzle.instructions.md`，查看其中指向其他指令文件和项目现有文件的链接。这样可以将较大的指令集拆分成较小、可复用的文件，并为 Copilot 提供生成代码时可参考的示例。

## 更新指令文件以符合团队规范

现有文件是不错的起点，但仍有缺项。现在修改核心 `copilot-instructions.md` 文件，确保新生成的 TypeScript 代码包含 TSDoc 注释。

1. 在 `.github/copilot-instructions.md` 中找到 **Code formatting guidance** 部分，该部分应位于第 35 行附近。
2. 在该部分的最后添加以下项目符号：

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

文件会自动保存。

## 使用更新后的指导

Copilot CLI 会在启动对话时加载存储库指令。保存更新后的指令后，退出并恢复筛选对话，让 Copilot 在保留功能上下文的同时加载新指引。

1. 如果筛选对话仍处于打开状态，请输入 `/exit` 关闭。Copilot CLI 会自动保存对话。
2. 在存储库根目录的 `game-filters-cli` 分支中恢复已保存的对话：

   ```bash
   copilot --resume
   ```

   如果出现提示，请选择筛选对话，并确认当前检出的是 `game-filters-cli` 分支。
3. 请 Copilot 应用更新后的指引：

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. 输入 `/diff` 并查看更改的 TypeScript 文件。留意新增的 TSDoc 注释，并确认其准确说明了代码。

## 总结和后续步骤

您已了解 Copilot CLI 如何从指令文件中获取上下文，并将新的标准应用于功能代码。具体来说，您：

- 了解了存储库指令和按路径应用的指令文件如何传递给代理；
- 更新了指令文件，确保遵循编码标准；
- 查看了指令文件对代码的影响。

接下来，[自定义并运行可复用的 quality-checks 技能][next-lesson]，确保一致地运行 lint 和测试。

## 资源

- [为 Copilot CLI 添加自定义指令][instruction-files]
- [自定义指令支持][custom-instructions-support]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [Awesome Copilot — 指令文件及其他资源集合][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
