# 术语表

所有 OpenSpec 术语集中在一处，用平实的语言定义。浏览一遍，其余文档读起来会更快。

术语按主题分组，每组内按字母顺序排列。

## 核心名词

**Spec（规格）。** 描述系统某部分如何行为的文档。Specs 位于 `openspec/specs/`，按领域组织，由需求和场景构成。spec 是对"这个软件做什么？"这一问题的约定答案。参见 [概念](concepts.md#spec)。

**Source of truth（事实来源）。** 整个 `openspec/specs/` 目录。它保存你系统当前约定的行为。变更提出对它的编辑；归档则应用这些编辑。

**Change（变更）。** 一个工作单元，打包为 `openspec/changes/<name>/` 下的文件夹。变更包含关于该工作的所有内容：它的提案、设计、任务，以及它引入的 spec 编辑。一个变更，一个功能或修复。

**Artifact（产物）。** 变更中的一份文档。标准产物是提案、delta specs、设计和任务。它们按依赖顺序创建，并相互输入。

**Delta spec（增量规格）。** 变更中的一种 spec，只描述变化内容，使用 `ADDED`、`MODIFIED` 和 `REMOVED` 分节，而不是重述整个 spec。这正是 OpenSpec 能干净地编辑现有系统的原因。参见 [概念](concepts.md#delta-spec)。

**Domain（领域）。** specs 的逻辑分组，例如 `auth/`、`payments/` 或 `ui/`。你选择与自己对系统的思考方式相符的领域。

## Spec 内部

**Requirement（需求）。** 系统必须具备的单一行为，通常用 RFC 2119 关键词书写："The system SHALL expire sessions after 30 minutes."需求陈述的是*做什么*，而不是*怎么做*。

**Scenario（场景）。** 需求在实际运行中的具体、可测试的例子，通常采用 Given/When/Then 形式。场景让需求可验证：你可以据此写出自动化测试。

**RFC 2119 keywords（RFC 2119 关键词）。** MUST、SHALL、SHOULD 和 MAY 这些词，它们对需求的严格程度带有标准化含义。MUST 和 SHALL 是绝对的。SHOULD 是推荐，允许有例外。MAY 是可选的。这个名字来自定义它们的互联网标准文档。

## 产物

**Proposal（提案，`proposal.md`）。** 变更的*为什么*和*做什么*：它的意图、范围和高层方法。你创建的第一个产物。

**Design（设计，`design.md`）。** *怎么做*：技术方法、架构决策，以及你预计会触及的文件。对简单变更是可选的。

**Tasks（任务，`tasks.md`）。** 带复选框的实现清单。AI 在 `/opsx:apply` 期间逐项完成并勾选。

## 生命周期

**Archive（归档）。** 完成一个变更的动作。它的 delta specs 合并进主 specs，变更文件夹移动到 `openspec/changes/archive/YYYY-MM-DD-<name>/`。归档之后，你的 specs 描述新的现实。参见 [概念](concepts.md#archive)。

**Sync（同步）。** 把变更的 delta specs 合并进主 specs，而*不*归档该变更。通常是自动的（archive 会主动提出执行），但也可以单独作为 `/opsx:sync` 用于长期运行的变更。参见 [命令](commands.md#opsxsync)。

## 工作流与命令

**OPSX。** 当前标准的 OpenSpec 工作流，围绕流动的动作而非僵硬的阶段构建。它的斜杠命令都以 `/opsx:` 开头。参见 [OPSX 工作流](opsx.md)。

**Slash command（斜杠命令）。** 你在 AI 助手聊天中输入的命令，例如 `/opsx:propose`。斜杠命令驱动工作流。它们不是终端命令。参见 [命令如何工作](how-commands-work.md)。

**Explore（探索，`/opsx:explore`）。** 思考伙伴命令。它阅读你的代码库、比较选项，并把模糊的想法厘清为具体的计划。它从不写代码，也不会写其他任何东西，除非你要求它把探索记录为变更，或者它提议时你表示同意。只要你有问题但还没有计划，它就是推荐的起点。参见 [先探索](explore.md)。

**CLI。** 你在终端中运行的 `openspec` 程序。它设置项目、列出并校验变更、打开仪表盘，以及归档。它是 OpenSpec 的终端那一半。参见 [CLI](cli.md)。

**Skill。** 一个指令文件夹（`.../skills/openspec-*/SKILL.md`），你的 AI 助手会自动检测并遵循它。Skills 是把 OpenSpec 工作流交付给助手的、正在兴起的跨工具标准。

**Command file（命令文件）。** 按工具划分的斜杠命令文件（`.../commands/opsx-*`）。这是较早的交付机制，仍与 skills 一起受支持。你很少直接接触它们。

**Profile（配置）。** 你项目中安装的斜杠命令集合。**Core**（默认）是 `propose`、`explore`、`apply`、`update`、`sync`、`archive`。**扩展**集增加了 `new`、`continue`、`ff`、`verify`、`bulk-archive`、`onboard`。用 `openspec config profile` 更改。

**Delivery（交付方式）。** OpenSpec 为你的工具安装 skills、命令文件，还是两者都装。全局配置，并用 `openspec update` 应用。

## 自定义

**Schema。** 定义工作流有哪些产物以及它们如何相互依赖。内置默认是 `spec-driven`（proposal → specs → design → tasks）。你可以复制它或自己编写。参见 [自定义](customization.md#自定义-schema)。

**Template（模板）。** schema 中的 Markdown 文件，塑造 AI 为某个产物生成的内容。编辑模板会立即改变 AI 的输出，无需重新构建。

**Project config（项目配置，`openspec/config.yaml`）。** 按项目的设置：默认 schema、注入每个规划请求的 `context:`，以及按产物的 `rules:`。让 OpenSpec 了解你的技术栈和约定的最简单方式。参见 [自定义](customization.md#项目配置)。

**Context injection（上下文注入）。** 把项目背景放在 `config.yaml` 的 `context:` 字段中，使其自动添加到 AI 生成的每个产物里。这比指望 AI 去读一个单独的文件更可靠。

**Dependency graph（依赖图）。** 由产物的 `requires:` 关系构成的有向图。它是一个 DAG（有向无环图：箭头只向前指，绝不形成环），OpenSpec 用它来知道接下来可以创建什么。

**Enablers, not gates（是助推，不是关卡）。** 这一原则指产物依赖展示的是接下来*可能*做什么，而不是接下来*必须*做什么。你可以随时重新审视并编辑任何产物。参见 [核心概念一览](overview.md#助推器而非关卡)。

## 跨仓库协作（beta）

这些术语仅在你的规划跨越多个仓库时适用。它们处于 beta 阶段。大多数用户可以忽略。参见 [Stores 用户指南](stores-beta/user-guide.md)。

**Store。** 一个独立仓库，它的全部职责就是规划。它拥有你已经熟悉的 `openspec/` 结构（specs 和 changes），外加一个小型身份文件。你在自己的机器上按名称注册它一次，之后任何 OpenSpec 命令都可以从任何地方在其中工作。

**Reference（引用）。** 在代码仓库的 `openspec/config.yaml` 中声明该仓库所依赖的 store。引用是只读的：仓库保留自己的根，而 `openspec instructions` 会获得被引用 store 的 specs 索引，每项都带有获取它的确切命令。

**Working context（工作上下文）。** `openspec context` 为当前仓库组装的内容：它的 OpenSpec 根加上它引用的每个 store，以及各自的获取方式。这是对"我正在和什么一起工作？"的回答。

**Workset（工作集）。** 一组你一起打开的个人、本机文件夹（一个 store 加上你正在处理的代码仓库）。用 `openspec workset create` 显式创建；这些本地路径的任何信息都不会提交到共享的规划仓库。

## 另请参见

- [核心概念一览](overview.md)：五个理念，一页看完
- [概念](concepts.md)：长篇解释
- [命令如何工作](how-commands-work.md)：斜杠命令与 CLI 的区别
