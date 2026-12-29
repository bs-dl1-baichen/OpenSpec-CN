# 快速开始

> 在新项目或现有项目中的第一个变更，从想法到归档。

开始之前，你需要在机器上有 CLI（[安装](installation.md)），并在项目中初始化 OpenSpec（[设置你的项目](setup.md)）。

## 从空项目开始

你可以在没有选定技术栈或完整架构的情况下开始。在项目文件夹中初始化 OpenSpec，然后让智能体和你一起探索选项。在你的 AI 聊天中：

```text
Help me explore a task tracker from scratch. I have not picked a stack. Compare the options and help me choose the first behavior to build.
```

决定第一个变更需要什么，并把后续的架构选择留待以后。让智能体提出那一个变更，然后遵循下面的步骤。随着项目增长，你可以重新审视架构。

## 循环一览

每个变更都经历相同的五个步骤：你和智能体一起把想法想清楚，它起草计划，你在任何代码存在之前纠正计划，智能体据此构建，归档用已交付的内容更新你的规范。

```mermaid
flowchart LR
    explore["1 · 探索<br/>一起把它想清楚"] --> propose["2 · 提案<br/>智能体起草计划"]
    propose --> review["3 · 评审<br/>你纠正计划"]
    review --> apply["4 · 应用<br/>智能体逐个任务构建"]
    apply --> archive["5 · 归档<br/>规范吸收变更"]
    archive -. "下一个变更" .-> explore
```

下面的每个提示都放在你的 AI 聊天中，即你请求代码的同一个地方。示例使用平实的语言，以便跨工具工作。你也可以直接调用技能；语法因工具而异（[支持的工具](../reference/supported-tools.md)）。

## 不确定该问什么？从 `openspec` 开始

`openspec` 是路由器技能，是任何 OpenSpec 事务的单一入口。你不需要学习技能列表。调用它并说出你想要什么。它会检查你项目的真实状态，然后回答你或把工作交给为此构建的技能。一次请求多件事，它会按顺序完成，在需要你确认的步骤处停下。

当你不确定如何做某事、想知道变更进展如何，或想一起完成几个步骤时使用它。当你已经知道想要的技能时，直接调用该技能。

| 工具 | 调用方式 |
|---|---|
| Claude Code、Cursor、Gemini CLI、GitHub Copilot 及大多数其他工具 | `/openspec` |
| Codex | `$openspec` |
| Kimi Code | `/skill:openspec` |

```text
/openspec what should I do next on add-rate-limiting?
/openspec how do I make proposals always list what's out of scope?
/openspec finish the tasks on add-rate-limiting, then archive it
```

它随每个[配置档](../customize/profiles.md)安装。如果请求需要你尚未安装的技能，它会告诉你应添加哪个技能。

## 第 1 步：探索

在请求计划之前，和智能体一起把想法想清楚。在你的 AI 聊天中：

```text
Help me explore how rate limiting should work in this app.
```

探索是一种思考模式。智能体调查你的代码库，提出重要的问题，勾勒选项，并质疑假设。它从不写代码。除非你要求它记录你决定的内容，或当它提议时你说 yes，否则它不写任何其他东西。输出是一个更清晰的想法。

只要问题需要，就待在这里。当形态感觉对了，就交接：

```text
Propose the change we just discussed.
```

这一行会为你启动 propose，携带你敲定的一切。跳过第 2 步的第一个提示。

## 第 2 步：提案

Propose 把想法变成可评审的计划。从 explore 过来时，它已经在运行。冷启动时，当变更在你脑中已经清晰，直接请求。在你的 AI 聊天中：

```text
Propose a change to add rate limiting.
```

智能体询问它需要的内容，然后写一个变更文件夹：

```
openspec/changes/add-rate-limiting/
├── proposal.md    why, and what changes
├── specs/         what "done" means, as testable requirements
├── design.md      technical decisions (only when the change needs one)
└── tasks.md       the implementation checklist
```

还没有代码。Propose 停在计划处。

## 第 3 步：评审并纠正计划

趁计划还只是文字、什么都还没构建时修正它。按此顺序阅读：

- **`proposal.md`**：这是正确的问题吗，规模合适吗？
- **`specs/`**：价值最高的阅读。你会接受这些需求为已完成吗？
- **`tasks.md`**：任务覆盖了规范吗，且没有多余的吗？

要修正某些内容，两种方式都行：

- 自己编辑文件。产物是纯 Markdown，文件就是计划。
- 告诉智能体哪里不对（"规范缺少未认证的情况"）。它会修订产物。

## 第 4 步：应用

Apply 把计划变成代码。开始一个新的聊天会话，因为实现在干净的上下文窗口中进展更好。在你的 AI 聊天中：

```text
Apply the add-rate-limiting change.
```

智能体读取变更文件夹，然后处理 `tasks.md`，每完成一个任务就勾选它。

- **被中断，或上下文用尽？** 打开新会话并再次请求应用。它会从第一个未勾选的任务恢复。
- **计划结果不对？** 修正产物（第 3 步的任一方式），然后继续应用。
- **进度** 存在于 `tasks.md` 的复选框中。没有隐藏状态。

## 第 5 步：归档

归档做两件事：用变更的需求更新你的主规范，并把变更文件夹移到归档文件夹（在 `/openspec/changes/archive/*` 中）。

当 `tasks.md` 中的每个框都被勾选，在你的 AI 聊天中：

```text
Archive the add-rate-limiting change.
```

逐步了解归档做了什么：

```file-steps
## 已完成的变更
> 实现已完成。增量规范（此变更添加的内容）仍位于变更文件夹内；specs/ 还不知道 rate limiting。
  openspec/
  ├── specs/                                   (no rate-limiting spec yet)
  └── changes/
      └── add-rate-limiting/
          ├── proposal.md
          ├── tasks.md                         every box checked
          └── specs/
              └── rate-limiting/
                  └── spec.md                  the delta: ADDED requirements

## 需求落入 specs/
> 增量中的每个需求落入主规范：新增的追加，修改的替换其旧版本。新能力获得新的规范文件。
  openspec/
  ├── specs/
+ │   └── rate-limiting/
+ │       └── spec.md                          gains "Requirement: Rate limiting"
  └── changes/
      └── add-rate-limiting/
          └── specs/
              └── rate-limiting/
                  └── spec.md                  the delta, source of the merge

## 文件夹移到 archive/
> 整个变更文件夹（包括增量）以日期前缀移到归档中。不会删除任何内容。
  openspec/
  ├── specs/
  │   └── rate-limiting/
  │       └── spec.md
  └── changes/
-     └── add-rate-limiting/
+     └── archive/
+         └── 2026-08-08-add-rate-limiting/
+             ├── proposal.md
+             ├── tasks.md
+             └── specs/rate-limiting/spec.md

## 规范描述系统已建成的样子
> changes/ 已清空，为下一个变更做好准备。specs/ 是系统行为的真相来源；archive/ 是它如何到达那里的历史。
  openspec/
  ├── specs/
  │   └── rate-limiting/
  │       └── spec.md                          the spec as built
  └── changes/
      └── archive/
          └── 2026-08-08-add-rate-limiting/
```

Git 是另一回事。把变更文件夹和代码一起提交，工作流的其他方面不变。

### 保留或清理已归档的变更

`openspec/changes/archive/` 为每个已完成的变更保留提案、设计、任务和增量。在上面的归档流程中，增量已经更新了 `openspec/specs/`。

- **保留整个变更文件夹**，当你想要当前检出目录中一份自包含的记录时。
- **移除已归档变更的 `specs/` 文件夹**，当 Git 是你的规范历史时。先提交归档，然后删除 `openspec/changes/archive/<change>/specs/`。提案、设计和任务保留在检出目录中。`openspec validate --archived` 仍然有效，因为它检查任务完成情况，而不是已应用的增量。
- **移除整个变更文件夹**，仅当你不再需要其提案、设计或任务历史在检出目录中时。当前规范不会改变，但 `openspec validate --archived` 和对检出目录的搜索将不再包含该变更。

> [!WARNING]
> 如果你希望 Git 保留被删除的文件，请把归档提交保留在仓库历史中。把归档和清理提交压缩在一起会移除那个中间快照。

OpenSpec 不会自动清理已归档的变更，也不提供保留设置。

## 更进一步

- [增量规范](../reference/schemas/spec-driven/index.md#delta-specs-specmd)：如何在增量规范中编写行为变化。
- [配置档](../customize/profiles.md)：核心集合之外的可选工作流（归档前验证、增量规划）。

## 进阶指南

<!-- 计划中的页面，尚未撰写，也不在 README 页面映射中。列在这里以便快速开始在它们存在后路由到它们。 -->

尚未撰写；我们计划添加的指南：

- **先做原型**：在任何规范之前先对代码做原型验证，然后根据原型教给你的内容回填提案。
- **迭代构建**：一系列小变更，而不是一个大提案。
- **修订已实现的变更**：应用后计划需要再次调整，但变更尚未合并或归档。
