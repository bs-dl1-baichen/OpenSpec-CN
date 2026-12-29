# 命令如何工作

**只需知道一件事：OpenSpec 有两类命令，它们运行在两个不同的地方。**

- `openspec ...` 命令在你的**终端**中运行。（示例：`openspec init`。）
- `/opsx:...` 命令在你的 **AI 助手的聊天**中运行。（示例：`/opsx:propose`。）

如果你曾经在终端里输入 `/opsx:propose` 却什么也没发生，本页就是原因。你在跟 OpenSpec 的另一半说话。斜杠命令不是终端命令。它们是你给 AI 编码助手的指令，就在你平时输入"加一个登录表单"的同一个聊天框里。

这个区分是新用户最常见的绊脚石，所以我们把它讲得清清楚楚。

## 两半

OpenSpec 是一个项目戴着两顶帽子。

**CLI（终端那一半）。** 一个名为 `openspec` 的程序，你安装它并在 shell 中运行。它设置你的项目、列出并校验变更、显示仪表盘、归档已完成的工作。你在 iTerm、VS Code 终端、PowerShell 中输入这些命令，任何你运行 `git` 或 `npm` 的地方都行。

```bash
openspec init        # set up OpenSpec in this project
openspec list        # see active changes
openspec view        # open the interactive dashboard
```

**斜杠命令（聊天那一半）。** 像 `/opsx:propose` 和 `/opsx:apply` 这样的短命令，你输入到 AI 助手中。它们告诉 AI 遵循 OpenSpec 工作流：起草提案、编写 spec、按任务列表构建、完成后归档。你在 Claude Code、Cursor、Devin Desktop、Copilot 或你使用的任何助手中输入这些命令。

```text
/opsx:propose add-dark-mode    (typed in your AI chat)
/opsx:apply                    (typed in your AI chat)
/opsx:archive                  (typed in your AI chat)
```

一张图看懂心智模型：

```text
        YOUR TERMINAL                         YOUR AI ASSISTANT'S CHAT
   ┌──────────────────────┐               ┌──────────────────────────────┐
   │  $ openspec init     │   installs    │  /opsx:propose add-dark-mode  │
   │  $ openspec list     │  ──────────►  │  /opsx:apply                  │
   │  $ openspec view     │   commands    │  /opsx:archive                │
   └──────────────────────┘    & skills   └──────────────────────────────┘
        run openspec here                       run /opsx:* here
```

注意那个箭头。在终端中运行 `openspec init` 正是把斜杠命令*安装*到你的 AI 工具中的操作。终端那一半设置了聊天那一半。之后，日常操作主要发生在聊天中。

## "如何启动交互模式？"

**没有单独的交互模式需要启动。** 这个问题出现得很频繁，所以值得给一个直白的回答。

你不需要进入什么特殊的 OpenSpec 模式。你只需像往常一样打开 AI 编码助手，然后在聊天中输入斜杠命令。斜杠命令*就是*你"进入" OpenSpec 的方式。你的助手会识别它，加载匹配的 OpenSpec skill，并开始遵循工作流。

所以真正的操作步骤是：

1. 在你的项目中打开 AI 编码助手（Claude Code、Cursor、Devin Desktop 等）。
2. 在它的聊天中输入 `/opsx:propose`，就在你输入其他任何请求的同一个地方。
3. 观察自动补全：如果 OpenSpec 已安装，当你输入斜杠时，会看到 `/opsx:propose`、`/opsx:apply` 等出现。

就这样。没有模式要切换，没有守护进程要启动，没有单独的窗口。

有一件事*确实*是真正交互式的，它位于终端中：`openspec view`。它打开一个仪表盘，用于浏览你的 spec 和变更。但那是一个查看器，不是用来提案和构建的工具。构建是通过聊天中的斜杠命令完成的。

## 为什么存在这种拆分

这值得理解，因为它解释了为什么 OpenSpec 能与 30 多种不同的 AI 工具配合工作。

CLI 是**引擎**。它知道规则：变更文件夹长什么样、哪些产物依赖哪些、如何把 delta spec 合并到你的真相来源中。它在任何地方都一样。

斜杠命令是**方向盘**，而每个 AI 工具的方向盘都略有不同。Claude Code 称它们为 commands。Cursor 和 Devin Desktop 有各自的格式。有些工具称它们为 skills。当你运行 `openspec init` 时，OpenSpec 会为你选择的每个工具生成正确类型的文件，因此无论你偏好哪个助手，同样的 `/opsx:propose` 意图都能工作。

这种设计的优势：你学一次工作流，就能跨工具使用。代价：命令的确切语法在不同工具之间可能略有差异，这就是下一节的内容。

## 各工具的斜杠命令语法

意图在任何地方都相同。拼写取决于你的工具加载的文件。

| 你工具的命令文件 | 如何输入 | 示例工具 |
|--------------------------|-----------------|---------------|
| `.../commands/opsx/<id>.*` | `/opsx:propose` | Claude Code, Gemini CLI, Crush |
| `.../opsx-<id>.*` | `/opsx-propose` | Cursor, GitHub Copilot (IDE), Devin Desktop, Trae, Oh My Pi |
| `.amazonq/prompts/opsx-<id>.md` | `@opsx-propose` | Amazon Q Developer |
| 无 — 仅 skills | `/openspec-propose` | CodeArts, ForgeCode, Hermes, Mistral Vibe, Zed Agent, shared `.agents` |
| 无 — Kimi Code | `/skill:openspec-propose` | Kimi Code |
| 无 — Codex CLI | `$openspec-propose` | Codex |

Devin 是唯一横跨两行的工具。Devin Desktop 读取
`.devin/workflows/`，所以 `/opsx-propose` 在那里可用；[Devin Local 则
不可用](https://docs.devin.ai/desktop/devin-local)，所以在那个 agent 上请改用
`/openspec-propose` skill。OpenSpec 写入
`.devin/skills/` 的 skills 在两者上都能用，这就是为什么它们通过 skill
名称互相引用。

每个工具都列在 [如何调用](supported-tools.md#如何调用) 中——那张
表是权威的。有两行根本不是斜杠命令：Amazon Q
把它的文件加载到一个用 `@` 调用的提示词库中，最后三行
使用 *skill* 名称，而不是命令 id（`/opsx:apply` 是
`openspec-apply-change` skill）。

拿不准时，读一下 `openspec init` 打印的 "Getting started" 行：它已经
使用了你的工具注册的形式。输入斜杠并观察自动补全
也行，前提是该工具会显示斜杠命令。

## 命令是怎么来的：skills 与 commands

当你运行 `openspec init`（或 `openspec update`）时，OpenSpec 会向你的项目写入一些小文件，让你的 AI 工具能找到工作流。取决于你的工具和设置，这些是 **skills**、**commands**，或两者兼有。

- **Skills** 位于 `.claude/skills/openspec-*/SKILL.md` 之类的地方。它们是新兴的跨工具标准：一个包含指令的文件夹，你的助手会自动检测。
- **Commands** 位于 `.cursor/commands/opsx-<id>.md` 或 `.claude/commands/opsx/<id>.md` 之类的地方——布局由工具决定，它也决定你如何输入命令。它们是较旧的逐工具斜杠命令文件。Codex 不会生成命令文件；请使用 `.agents/skills/openspec-*`。

你不必关心你的工具用的是哪一种。你只需输入斜杠命令，它就能工作。但知道这些文件存在有助于排查问题：如果你的命令消失了，通常意味着这些文件缺失或过时，而 `openspec update` 会重新生成它们。

各工具的确切路径见 [支持的工具](supported-tools.md)，skills 如何取代旧的仅命令方式见 [迁移指南](migration-guide.md)。

## 确认已安装

快速检查，从最快的开始：

1. **在 AI 聊天中输入斜杠。** 开始输入 `/opsx` 并观察自动补全建议。如果出现了，你就没问题了。在仅 skills 的工具上（Codex、Kimi Code、CodeArts、ForgeCode、Hermes、Mistral Vibe、Zed Agent 或共享的 `.agents` 目标），即使安装正常，`/opsx` 也永远不会补全——请改试上表中的 skill 名称。
2. **查找文件。** 对于 Claude Code，检查 `.claude/skills/` 是否包含 `openspec-*` 文件夹。其他工具使用各自的目录（[支持的工具](supported-tools.md) 列出了它们）。
3. **重新运行设置。** 在项目根目录运行 `openspec update`。这会为你配置的任何工具重新生成 skill 和命令文件。
4. **重启你的助手。** 许多工具在启动时扫描 skills 和 commands，所以开一个新窗口可能就是缺失的那一步。

## 我到底有哪些命令？

默认情况下，OpenSpec 安装**核心**斜杠命令集：

- `/opsx:explore`：在确定一个变更之前，与 AI 一起梳理想法（不确定时很好的第一步）
- `/opsx:propose`：一步创建变更并起草其所有规划产物
- `/opsx:apply`：通过逐个完成任务来构建变更
- `/opsx:update`：修订变更的规划产物并保持其一致性
- `/opsx:sync`：把变更的 spec 更新合并到你的主 spec 中（通常是自动的）
- `/opsx:archive`：完成变更并将其归档

一个好的默认节奏：在琢磨要做什么时用 `explore`，然后 `propose`、`apply`、`archive`。[先探索](explore.md) 指南解释了为什么这个开场步骤很值得。

还有一个**扩展**命令集，适合想要更精细控制的人（`/opsx:new`、`/opsx:continue`、`/opsx:ff`、`/opsx:verify`、`/opsx:bulk-archive`、`/opsx:onboard`）。用 `openspec config profile` 开启，然后用 `openspec update` 应用。

对这一切都不熟悉？`/opsx:onboard`（在扩展集中）会在你自己的代码库上带你走完一个完整的变更，逐步讲解。它是最友好的入门方式。

每个命令的详细作用见 [命令](commands.md)。何时使用哪个见 [工作流](workflows.md)。

## 一次干净的首轮运行

综合起来，以下是完整流程，每一步都标注了发生的位置。

```text
TERMINAL   $ npm install -g @fission-ai/openspec@latest
TERMINAL   $ cd your-project
TERMINAL   $ openspec init
              (installs slash commands into your AI tool)

AI CHAT      /opsx:explore
              (optional: think the idea through with the AI first)

AI CHAT      /opsx:propose add-dark-mode
              (AI drafts proposal, specs, design, tasks)

AI CHAT      /opsx:apply
              (AI builds it, checking off tasks)

AI CHAT      /opsx:archive
              (change is merged into your specs and filed away)
```

两个终端步骤完成设置。然后你就生活在聊天中了。这就是节奏。

## 相关

- [入门](getting-started.md)：完整的首个变更演练
- [命令](commands.md)：每个斜杠命令的详细说明
- [CLI](cli.md)：每个终端命令的详细说明
- [支持的工具](supported-tools.md)：各工具的语法和文件位置
- [FAQ](faq.md)：更多快速解答
- [故障排查](troubleshooting.md)：命令不出现时的修复方法
