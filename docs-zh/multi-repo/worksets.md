# 工作集（beta）

> 在一个编辑器窗口中打开存储及使用它的仓库，让智能体同时看到两者。

使用存储时，智能体需要的上下文分散在多个文件夹中。规范和变更位于存储中，代码位于各个仓库中。在一个仓库中启动的智能体只能读取和搜索该仓库，因此它只能基于一半的信息工作。

工作集是 OpenSpec 为此提供的工具。工作集是一份已保存的、具名的文件夹列表，你可以一起打开它们。本页假设存储已经设置并在你的机器上注册。[存储（beta）](stores.md) 涵盖了这些内容。

## 工作原理

- **它是什么**：一份具名的文件夹列表，只保存在你的机器上。不会向成员文件夹写入任何内容，也不会提交任何内容。
- **打开时做什么**：OpenSpec 根据该列表生成一个 `.code-workspace` 文件，并在其上启动你的编辑器。每个成员文件夹都在同一个窗口中。
- **你得到什么**：编辑器的搜索以及你在该窗口中运行的任何智能体都能读取每个成员文件夹。智能体可以在一个会话中搜索存储的规范和仓库的代码。
- **它不改变什么**：命令使用哪个 `openspec/` 文件夹。这仍然遵循[产物创建位置](stores.md#where-artifacts-get-created-when-using-stores)。

## 设置

1. **保存工作集**（每台机器一次）。把仓库和存储列为成员，并指定用于打开它们的工具：

   ```bash
   # save a named list of folders you open together
   openspec workset create platform \
     --member ~/src/web-app \
     --member ~/openspec/team-plans \
     --tool code
   ```

   ```yaml
   Saved workset 'platform' (2 members) to your machine.
   Open it any time with: openspec workset open platform
   ```

2. **在开始工作时打开它**：

   ```bash
   # open every member in one VS Code window
   openspec workset open platform
   ```

`openspec workset list` 显示你保存的工作集，`openspec workset remove <name>` 删除工作集而不触碰成员文件夹：

```yaml
platform  (opens in VS Code)
  web-app     /Users/you/src/web-app
  team-plans  /Users/you/openspec/team-plans
```

## 使用：一个变更，两个文件夹

假设 `add-login` 变更位于 `team-plans` 存储中，而它的代码位于 `web-app` 中。打开 `platform` 工作集并让智能体实现该变更。在那一个会话中它可以：

- 读取 `team-plans/openspec/changes/add-login/` 及其旁边的规范
- 编辑 `web-app/` 中的代码
- 在 `web-app` 内运行 `openspec` 命令

没有工作集时，智能体只能看到它启动时所在的文件夹。

## 开箱即用的工具

- **VS Code**（`--tool code`）和 **Cursor**（`--tool cursor`）：内置。各自打开一个包含所有成员文件夹的窗口。
- **终端中的 Claude Code 和 Codex**：在该流程重构期间暂时禁用作为工作集打开器。`--tool claude` 或 `--tool codex` 会报错停止，说明这一点并指向 VS Code 或 Cursor。
- **其他编辑器**：在 [CLI 设置（config.json）](../reference/configuration/config-json.md) 的 `openers` 键下添加它们。
