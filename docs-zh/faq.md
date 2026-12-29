# 常见问题

对人们最常问的问题的快速回答。如果你的问题其实是"有东西坏了"，[故障排查](troubleshooting.md) 是更合适的页面。如果你想查某个术语的定义，参见 [术语表](glossary.md)。

## 基础

### 用一句话说，OpenSpec 是什么？

一个轻量的层，让你和你的 AI 编程助手在写下任何代码之前，以书面形式就"要构建什么"达成一致。

### 我为什么会想要这个？

因为 AI 助手即使错了也很自信。当需求只存在于聊天记录中时，AI 会用猜测填补空白，而你要等代码写出来之后才发现。OpenSpec 把达成一致提前到错误还很容易修复的阶段。完整论证见 [核心概念一览](overview.md)。

### 我必须所有事都用它吗？

不用。在需要达成一致的地方用它，也就是大多数非琐碎的工作。改一个字符的拼写错误，这套仪式大概不值得，这也没问题。

### 我能在大型现有代码库上用吗，还是只能用于新项目？

现有代码库才是主战场。OpenSpec 以棕地优先：你不必预先为整个应用写文档。你只为每个变更触及的部分编写 specs，你的 specs 会随着你实际做的工作逐渐充实。有专门的指南：[在现有项目中使用 OpenSpec](existing-projects.md)。

### 它绑定某一个 AI 工具吗？

不。OpenSpec 支持 30 多个助手，包括 Claude Code、Cursor、Devin Desktop、GitHub Copilot、Gemini CLI、Codex 等。完整列表和各工具细节见 [支持的工具](supported-tools.md)。

## 运行命令

### 我在哪里输入 `/opsx:propose`？

在你的 AI 助手的聊天中，而不是终端。这是最常见的困惑点，所以它有专门的页面：[命令如何工作](how-commands-work.md)。简而言之：`openspec ...` 在终端运行，`/opsx:...` 在聊天中运行。

### 我怎么"启动交互模式"？

没有需要启动的单独模式。你像平常一样打开 AI 助手，在它的聊天中输入斜杠命令。斜杠命令就是你"进入"OpenSpec 的方式。（唯一真正交互式的终端功能是 `openspec view`，一个用于浏览 specs 和变更的仪表盘。）完整解释见 [命令如何工作](how-commands-work.md)。

### 我输入了斜杠命令但什么都没发生。为什么？

最可能是你在终端而不是 AI 聊天中输入了它，你用了工具不认识的拼写，或者命令还没安装。如果文件缺失——或者你从未设置过该工具——运行 `openspec init`；`openspec update` 只会刷新已存在的文件。然后重启你的助手，并使用 "Getting started" 下打印的形式——参见 [如何调用](supported-tools.md#如何调用)。[故障排查](troubleshooting.md#命令不显示) 有完整清单。

### 为什么在一个工具里语法是 `/opsx:propose`，在另一个里是 `/opsx-propose`？

每个 AI 工具呈现自定义命令的方式略有不同，OpenSpec 会按照你的工具加载它所写文件的方式来拼写。名为 `opsx-propose.md` 的命令文件输入为 `/opsx-propose`；放在 `commands/opsx/` 下的则输入为 `/opsx:propose`。使用 skills 而非 commands 的工具使用 skill 名称——Codex 需要 `$openspec-propose`，Kimi Code 是 `/skill:openspec-propose`。`openspec init` 的 "Getting started" 行已经为你选择的工具打印了正确的形式；完整表格见 [如何调用](supported-tools.md#如何调用)。

### skill 和 command 有什么区别？

两者都是 OpenSpec 写出的文件，让你的助手能运行工作流。Skills（`.../skills/openspec-*/SKILL.md`）是较新的跨工具标准；commands（`.../commands/opsx-*`）是较早的按工具划分的斜杠文件。你不需要选择。你只需输入斜杠命令，OpenSpec 会安装你的工具所用的那一种。

## 工作流

### 如果我不确定要构建什么，应该从哪里开始？

从 `/opsx:explore` 开始。它是一个没有风险的思考伙伴，会阅读你的代码库、列出选项，并把模糊的问题变成具体的计划，这一切都发生在写下任何代码之前。它在默认配置中，所以始终可用。当计划清晰后，它交接给 `/opsx:propose`。这是最值得养成的习惯，因为它能阻止急切的 AI 自信地构建错误的东西。参见 [先探索](explore.md)。

### 最简单的流程是什么？

```text
/opsx:explore (optional)   then   /opsx:propose <what you want>   then   /opsx:apply   then   /opsx:archive
```

探索来想清楚，提案来起草计划，apply 来构建，archive 来归档。当你已经确切知道要什么时，跳过探索。

### `/opsx:propose` 和 `/opsx:new` 有什么区别？

`/opsx:propose` 是默认的一步式命令：它创建变更并一次性起草所有规划产物。`/opsx:new` 属于扩展命令集，只搭建一个空变更，由你用 `/opsx:continue` 逐个创建产物（或用 `/opsx:ff` 一次性创建）。除非你想要逐步控制，否则用 propose。参见 [命令](commands.md)。

### `core` 和扩展配置是什么？

配置决定安装哪些斜杠命令。**Core**（默认）提供 `propose`、`explore`、`apply`、`update`、`sync`、`archive`。**扩展**集增加了 `new`、`continue`、`ff`、`verify`、`bulk-archive` 和 `onboard`，提供更细的控制。用 `openspec config profile` 切换，然后用 `openspec update` 应用。

### 我需要运行 `/opsx:sync` 吗？

通常不需要。Sync 会把变更的 delta specs 合并进你的主 specs，而 `/opsx:archive` 会主动提出替你做这件事。只有当你希望在归档之前就合并 specs 时才手动运行 sync，例如在一个长期运行的变更上。参见 [命令](commands.md#opsxsync)。

### 开始之后怎么编辑提案、spec 或 task？

直接编辑文件。每个产物都是 `openspec/changes/<name>/` 下的普通 Markdown，没有锁定的阶段或特殊的编辑模式。手动修改，或者让 AI 修订（"更新设计，改用队列"），然后继续。AI 始终基于当前文件内容工作。完整指南：[编辑与迭代变更](editing-changes.md)。

### 实现了一部分之后，我能回去改计划吗？

能，任何时候都可以。工作流是流动的，评审和编辑不是会被锁在外面的阶段。编辑产物，然后继续。如果你想要一个结构化的检查来确认代码仍与计划一致，运行 `/opsx:verify`。参见 [编辑与迭代变更](editing-changes.md#实现之后怎么回去做评审)。

### 我手动改了代码，怎么和 spec 对齐？

在归档之前把它们重新同步，因为归档会让你的 specs 成为正式记录的事实。如果代码现在是对的，更新 delta spec 以匹配你交付的内容；如果 spec 是对的，继续构建直到代码一致。`/opsx:verify` 会暴露不一致之处。参见 [编辑与迭代变更](editing-changes.md#我手动改了代码怎么和-openspec-对齐)。

### 什么时候应该更新现有变更，什么时候新建一个？

是同一件事的打磨就更新。意图根本改变或范围膨胀成另一件事就重新开始。[工作流](workflows.md#何时更新-vs-重新开始) 中有决策流程图和示例。

### 如果我的会话上下文用完了，或者需求在实现中途变了怎么办？

这正是 specs 发挥价值的地方。因为计划存在于文件中（而不只是聊天历史里），你可以清空上下文、开启新的 AI 会话，然后用 `/opsx:apply` 继续；它会读取产物并从第一个未勾选的任务恢复。如果需求变了，编辑产物以匹配新的现实并继续。保持干净的上下文窗口也能带来更好的结果；在实现之前清空它。

### 我应该把 `openspec/` 文件夹提交到 git 吗？

应该。你的 specs、活跃变更和 archive 都是项目历史的一部分。像提交其他源码一样提交它们。archive 尤其会成为一份持久的记录，说明你的系统为什么是现在这样工作的。

## Specs 与变更

### spec 和 design 里分别放什么？

spec 描述可观察的行为：系统做什么、它的输入、输出和错误条件。design 描述你将如何构建它：技术方法、架构决策、文件变更。如果实现可以改变而不改变外部可见行为，那它属于 design，而不是 spec。[概念](concepts.md#spec-是什么以及不是什么) 有更深入的说明。

### 什么是 delta spec？

一种只描述变化内容的 spec，使用 `ADDED`、`MODIFIED` 和 `REMOVED` 分节，而不是重述整个 spec。这是 OpenSpec 干净地处理对现有系统编辑的方式。参见 [概念](concepts.md#delta-spec)。

### 归档的变更去哪里了？

去 `openspec/changes/archive/YYYY-MM-DD-<name>/`，所有变更产物都会保留。该变更会从你的活跃列表中移出。显式声明 `retire_capabilities: true` 的变更在移除某个能力的最后一条需求时，也可以删除对应的主能力 spec。

## 配置与自定义

### 我怎么告诉 AI 我的技术栈？

把它写在 `openspec/config.yaml` 的 `context:` 下。那段文本会被注入到每个规划请求中，所以 AI 始终知道你的技术栈和约定。参见 [自定义](customization.md#项目配置)。

### 我可以用英语以外的语言生成 specs 吗？

可以。在配置的 `context:` 中添加语言指令。[多语言](multi-language.md) 提供了几种语言的可复制粘贴片段。

### 我能改变工作流本身吗？

可以，用自定义 schema。schema 定义存在哪些产物以及它们如何相互依赖。用 `openspec schema fork spec-driven my-workflow` 复制默认 schema，然后编辑它。参见 [自定义](customization.md#自定义-schema)。

## 模型、隐私与升级

### 我应该用哪个 AI 模型？

OpenSpec 在高推理能力的模型上效果最好。README 推荐在规划和实现时使用 Codex 5.5 和 Opus 4.7 之类的模型。同时保持上下文窗口干净：在实现之前清空它，以获得最佳结果。

### OpenSpec 会收集数据吗？

它会收集匿名使用统计：仅命令名称和版本。不包含参数、路径、内容或个人数据，并且在 CI 中自动关闭。用 `export OPENSPEC_TELEMETRY=0` 或 `export DO_NOT_TRACK=1` 退出。

### 我怎么升级？

两步。升级包（`npm install -g @fission-ai/openspec@latest`），然后在每个项目中运行 `openspec update` 来刷新生成的 skills 和 commands。

### 我怎么卸载 OpenSpec？

没有卸载命令，因为它只是一个全局包加上你项目中的文件。移除包（`npm uninstall -g @fission-ai/openspec`），并可选地删除 `openspec/` 目录和生成的工具文件。逐步说明（包括哪些可以安全保留）见 [安装：卸载](installation.md#卸载)。

## 获取帮助

### 我在哪里提问或报告 bug？

- **Discord：** [discord.gg/YctCnvvshC](https://discord.gg/YctCnvvshC)
- **GitHub Issues：** [github.com/Fission-AI/OpenSpec/issues](https://github.com/Fission-AI/OpenSpec/issues)
- **从终端：** `openspec feedback "your message"` 会替你打开一个 GitHub issue。

### 这些文档有错或令人困惑，我该怎么办？

告诉我们。提交一个 [docs issue](https://github.com/Fission-AI/OpenSpec/issues/new?template=docs.yml)，说明页面和问题所在——文档修复是我们收到的最有用的报告之一。
