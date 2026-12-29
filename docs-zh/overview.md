# 核心概念一览

**OpenSpec 是你与 AI 之间的轻量级约定层。** 你写下某个 change 应该做什么，AI 起草细节，你们双方查看同一份计划，然后才写下代码。本页在一屏之内呈现完整的心智模型。想要长篇版本，请看[概念](concepts.md)。

整个理念用五个词概括：**先达成一致，再自信构建。**

## 五个核心思想

OpenSpec 中的一切都建立在五个概念之上。学会这些，其余都是细节。

**1. spec 就是事实。** spec 描述你的系统*当前*如何行为。它位于 `openspec/specs/`，按领域组织（`auth/`、`payments/`、`ui/`）。spec 由需求（"系统 SHALL 在 30 分钟后使会话过期"）和场景（具体的 given/when/then 示例）组成。把 spec 看作对"这个软件做什么？"这一问题的唯一公认答案。

**2. change 是一个工作单元。** 当你想添加、修改或移除行为时，你创建一个 change：`openspec/changes/` 中的一个文件夹，把关于这项工作的所有内容集中在一处。一份 proposal、一份 design、一份任务列表，以及 spec 编辑。一个 change，一个文件夹，一个功能。

**3. delta spec 描述正在变化的内容，而不是整个世界。** 在一个 change 内部，你不重写整个 spec。你写一个小的 delta：`ADDED` 这条需求，`MODIFIED` 那条，`REMOVED` 另一条。正是这个技巧让 OpenSpec 擅长编辑现有系统，而不仅仅是全新项目。你描述的是差异，而不是终点。

**4. 产物层层构建。** 一个 change 包含若干文档，按自然的顺序创建，每个都为下一个提供输入：

```text
proposal ──► specs ──► design ──► tasks ──► implement
   why        what       how       steps      do it
```

你可以随时重新审视其中任何一个。它们是助推器，而不是关卡。（下文会详细说明。）

**5. 归档把 change 折回事实。** 工作完成后，你归档这个 change。它的 delta spec 合并进你的主 spec，change 文件夹带着日期戳移动到 `changes/archive/`。现在你的 spec 描述了新的现实，你已准备好迎接下一个 change。循环闭合。

## 图示

```text
┌─────────────────────────────────────────────────────────────────┐
│                          openspec/                              │
│                                                                 │
│   ┌──────────────────┐         ┌──────────────────────────┐    │
│   │     specs/       │         │        changes/          │    │
│   │                  │ ◄─────  │                          │    │
│   │ source of truth  │  merge  │ one folder per change    │    │
│   │ how things work  │  on     │ proposal · design ·      │    │
│   │ today            │ archive │ tasks · delta specs      │    │
│   └──────────────────┘         └──────────────────────────┘    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

两个文件夹。`specs/` 是真实情况。`changes/` 是你正在提议的内容。归档把提议移入事实。

## 你实际会运行的循环

在默认设置下，你的一天是这样的。可选地先把它想清楚；然后一个命令起草计划，你阅读它，下一个命令构建它，最后一个把它归档。

```text
/opsx:explore                   →  (optional) think it through with the AI first
/opsx:propose add-dark-mode     →  AI drafts proposal, specs, design, tasks
        (you read and adjust the plan)
/opsx:apply                     →  AI builds it, checking off tasks
/opsx:archive                   →  specs updated, change archived
```

**拿不准时，从探索开始。** `/opsx:explore` 是一个无风险的思考伙伴：它阅读你的代码、列出各种选项，并在写下任何代码之前把一个模糊的想法变成具体的计划。它是应对"AI 会从模糊提示中构建出*某个东西*"的最佳解药。已经确切知道你想要什么？直接跳到 `/opsx:propose`。无论哪种方式，explore 都随默认 profile 一起提供，所以它始终可用。参见[探索指南](explore.md)。

这些是斜杠命令，在你的 AI 助手的聊天中输入。设置（`openspec init`）在你的终端中进行。如果这个分工对你来说很陌生，请先阅读[命令如何工作](how-commands-work.md)；这是最常见的困惑点。

## "助推器，而非关卡"

这个说法在 OpenSpec 中随处可见，所以这里用平实的语言解释它的含义。

老派的 spec 流程是瀑布式的：完成规划，*然后*才允许实现，而回退是痛苦的。OpenSpec 拒绝这种做法。`proposal → specs → design → tasks` 的顺序展示的是接下来*可能*发生什么，而不是你*被迫*接下来做什么。

在实现过程中发现 design 错了？编辑 `design.md` 然后继续。意识到范围应该缩小？更新 proposal。没有任何东西被锁定。依赖关系的存在只是为了让 AI 拥有它所需的上下文（没有作为基础的 spec，你就写不出好的任务），而不是为了把你框住。

这里的优势在于诚实：真实的工作是混乱且迭代的，OpenSpec 允许它如此。代价是纪律：因为没有任何东西强迫你前进，所以保持 change 聚焦、不让它蔓延，就取决于你自己。[工作流](workflows.md)指南提供了这方面的好习惯。

## 为什么这点小开销值得

说实话：OpenSpec 增加了一个步骤。你在构建之前写一份简短的计划。那么你得到了什么？

- **你在走错方向造成损失之前就发现它。** 在一段话的 proposal 中修正误解是免费的。在 AI 写了 400 行之后修正就不是了。
- **计划和代码留在同一个仓库中。** 六个月后，spec 会告诉你（以及下一个 AI 会话）系统为什么这样工作。
- **change 是可审查的。** 一个 change 文件夹是一个整洁的包：读 proposal、浏览 delta、检查任务。无需在聊天记录中做考古。
- **它适配现有代码库。** delta 意味着你可以为一个 50,000 行的应用指定一个 change，而无需先为整个应用编写文档。

以及诚实的权衡：对于一个真正微不足道的一行修复，这套仪式可能不划算，这没关系。OpenSpec 被设计为轻量的，但它并非免费。在约定重要的地方使用它——而当你与一个会自信地构建你模糊要求的任何东西的 AI 合作时，结果发现大多数时候约定都很重要。

## 接下来去哪里

- 新来的？[快速开始](getting-started.md)完整走查第一个 change。
- 还不确定要构建什么？[先探索](explore.md)是起点。
- 对命令在哪里运行感到困惑？[命令如何工作](how-commands-work.md)。
- 想要上面所有内容的深入版本？[概念](concepts.md)。
- 通过示例学习？[示例与配方](examples.md)。
- 需要某个术语的定义？[术语表](glossary.md)。
