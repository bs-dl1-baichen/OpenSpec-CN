# 支持的工具

> OpenSpec 支持哪些 AI 编码工具，以及如何调用各自的技能。

矩阵中的每个工具都运行相同的 OpenSpec 工作流，以技能形式安装。较早的版本还会写入命令文件。[升级到 2.0](../help/upgrade-to-2.md) 涵盖了它们会发生什么。

## 技能放在哪里

新项目默认使用机器范围的技能。使用 `--scope project` 时，安装器写入 `.agents/skills/`，并为需要自己文件夹的工具提供每个技能的链接或副本。

一个为 Claude Code、Cursor 和 Codex 设置的项目：

```
my-project/
├── .agents/skills/
│   ├── .openspec-target           the tools set up here, one per line
│   └── openspec-propose/SKILL.md  the one copy every tool reads
└── .claude/
    └── skills/openspec-propose    link to ../../.agents/skills/openspec-propose
```

Cursor 和 Codex 自己读取 `.agents/skills/`，因此它们不需要其他东西。

项目安装不会动 `skills-lock.json`。

`.openspec-target` 是 `openspec update` 知道哪些工具已设置以及哪些属于 OpenSpec 的方式。每一行是以下之一：

| 行 | 含义 |
|---|---|
| `<tool>` | 在此项目中设置的工具，例如 `cursor`。 |
| `<tool> own-files` | OpenSpec 在该工具自己的文件夹中给了它链接，例如 `claude own-files`。删除该文件夹，`update` 就会移除该工具。 |

Vercel 的 `skills` 包把技能放在每个智能体读取的文件夹中。Windows 上的项目安装使用副本。运行 `openspec init --help` 获取完整列表，包括 AiderDesk（`aider-desk`）等工具。现有的 OpenSpec ID 仍然有效：Claude Code 使用 `claude`，Devin Desktop 使用 `windsurf`。

使用全局范围时，工具共享 `~/.agents/skills/` 或从自己的全局技能文件夹读取。Eve 和 PromptScript 需要项目范围。

对于安装器列表之外的工具，使用 `--tools agents` 或该工具现有的 OpenSpec ID。Veai 在任一范围都读取通用文件夹。GigaCode 记录了项目文件夹。对于 EasyCode，保留按技能的链接，或[把技能链接](#link-another-tool)到它自己的文件夹。

## 支持矩阵

调用方式以 apply 工作流为例。每个工作流遵循相同的形态。该 id 传给 `openspec init --tools <id>` 以跳过选择器（[CLI](cli.md)）。

| 工具 | `--tools` id | 技能 | 技能调用 |
|---|---|---|---|
| Amp | `amp` | `.agents/skills/` | `/openspec-apply-change` |
| Antigravity | `antigravity` | `.agents/skills/` | `/openspec-apply-change` |
| AtomCode | `atomcode` | `.agents/skills/` | `/openspec-apply-change` |
| Auggie (Augment CLI) | `auggie` | `.agents/skills/`（也在 `.augment/skills/`） | `/openspec-apply-change` |
| IBM Bob | `bob` | `.agents/skills/`（也在 `.bob/skills/`） | `/openspec-apply-change` |
| Claude Code | `claude` | `.agents/skills/`（也在 `.claude/skills/`） | `/openspec-apply-change` |
| Cline | `cline` | `.agents/skills/` | `/openspec-apply-change` |
| CodeArts | `codeartsagent` | `.agents/skills/`（也在 `.codeartsdoer/skills/`） | `/openspec-apply-change` |
| CodeBuddy Code (CLI) | `codebuddy` | `.agents/skills/`（也在 `.codebuddy/skills/`） | `/openspec-apply-change` |
| Code Studio | `codestudio` | `.agents/skills/`（也在 `.codestudio/skills/`） | `/openspec-apply-change` |
| Codex | `codex` | `.agents/skills/` | `$openspec-apply-change` |
| Continue | `continue` | `.agents/skills/`（也在 `.continue/skills/`） | `/openspec-apply-change` |
| CoStrict | `costrict` | `.agents/skills/` | `/openspec-apply-change` |
| Crush | `crush` | `.agents/skills/`（也在 `.crush/skills/`） | `/openspec-apply-change` |
| Cursor | `cursor` | `.agents/skills/` | `/openspec-apply-change` |
| DeepSeek Harness | `dsh` | `.agents/skills/` | `/openspec-apply-change` |
| Devin Desktop（原 Windsurf） | `devin` | `.agents/skills/`（也在 `.devin/skills/`） | `/openspec-apply-change` |
| EasyCode | `easycode` | `.agents/skills/` | `/openspec-apply-change` |
| Factory Droid | `factory` | `.agents/skills/` | `/openspec-apply-change` |
| ForgeCode | `forgecode` | `.agents/skills/`（也在 `.forge/skills/`） | `/openspec-apply-change` |
| Gemini CLI | `gemini` | `.agents/skills/` | `/openspec-apply-change` |
| GigaCode | `gigacode` | `.agents/skills/` | `/openspec-apply-change` |
| GitHub Copilot | `github-copilot` | `.agents/skills/` | `/openspec-apply-change` |
| Grok Build | `grok` | `.agents/skills/`（也在 `.grok/skills/`） | `/openspec-apply-change` |
| GSD | `gsd` | `.agents/skills/` | 请求 `openspec-apply-change` |
| Hermes Agent | `hermes` | `.agents/skills/`（也在 `.hermes/skills/`） | `/openspec-apply-change` |
| iFlow | `iflow` | `.agents/skills/`（也在 `.iflow/skills/`） | `/openspec-apply-change` |
| Junie | `junie` | `.agents/skills/`（也在 `.junie/skills/`） | `/openspec-apply-change` |
| Kilo Code | `kilocode` | `.agents/skills/` | `/openspec-apply-change` |
| Kimi Code | `kimi` | `.agents/skills/` | `/skill:openspec-apply-change` |
| Kiro | `kiro` | `.agents/skills/`（也在 `.kiro/skills/`） | `/openspec-apply-change` |
| Lingma | `lingma` | `.agents/skills/`（也在 `.lingma/skills/`） | `/openspec-apply-change` |
| MiniMax Code | `minimax-code` | `.agents/skills/`（也在 `.minimax/skills/`） | `/openspec-apply-change` |
| Mistral Vibe | `vibe` | `.agents/skills/`（也在 `.vibe/skills/`） | `/openspec-apply-change` |
| Oh My Pi | `oh-my-pi` | `.agents/skills/` | `/openspec-apply-change` |
| OpenCode | `opencode` | `.agents/skills/` | `/openspec-apply-change` |
| Pi | `pi` | `.agents/skills/` | `/openspec-apply-change` |
| Qoder | `qoder` | `.agents/skills/`（也在 `.qoder/skills/`） | `/openspec-apply-change` |
| Qwen Code | `qwen` | `.agents/skills/`（也在 `.qwen/skills/`） | `/openspec-apply-change` |
| Rovo Dev CLI | `rovodev` | `.agents/skills/`（也在 `.rovodev/skills/`） | 请求 `openspec-apply-change` |
| Trae | `trae` | `.agents/skills/`（也在 `.trae/skills/`） | `/openspec-apply-change` |
| [Veai](https://veai.ru/docs/veai/download) | `veai` | `.agents/skills/` | `/openspec-apply-change` |
| Warp | `warp` | `.agents/skills/` | `/openspec-apply-change` |
| ZCode | `zcode` | `.agents/skills/`（也在 `.zcode/skills/`） | `/openspec-apply-change` |
| Zoo Code | `roocode` | `.agents/skills/`（也在 `.roo/skills/`） | `/openspec-apply-change` |
| 其他 / 通用 | `agents` | `.agents/skills/` | `/openspec-apply-change` |

- **技能调用**：工具是否把技能注册为可输入的条目是工具自身的行为。该列显示 OpenSpec 在生成文件和 init 打印的提示中使用的拼写。如果输入后没有反应，请查看你工具的文档。

## 链接另一个工具

读取 `.agents/skills/` 的工具不需要任何东西：在 init 时选择 `agents`（[其他 / 通用](#other--universal-shared-agents-skills)）。只读取自己文件夹的工具可以通过一个链接指向共享副本。在你的终端中，从项目根目录：

```bash
mkdir -p .mytool
ln -s ../.agents/skills .mytool/skills
```

在 Windows 上，在命令提示符中：

```
mkdir .mytool
mklink /J .mytool\skills .agents\skills
```

使用全局技能时，改为在你的主文件夹中创建链接：`ln -s ~/.agents/skills ~/.mytool/skills`。

把 `.mytool` 替换为你工具的文件夹。如果该工具已经有自己的 `skills/` 文件夹，改为逐个链接技能：`ln -s ../../.agents/skills/openspec-propose .mytool/skills/openspec-propose`。

**提交链接**：Git 把链接存储为链接。Windows 上的队友应运行 `git config --global core.symlinks true`（或用 `git clone -c core.symlinks=true <url>` 克隆）并启用开发者模式，以便创建链接。否则每个链接会检出为一个小文本文件，`openspec update` 会用技能的普通副本替换它。用 `mklink /J` 创建的联接不会作为链接提交；请在每台机器上重新创建它。

## 各工具说明

此处未列出的工具的行为与其行所示完全一致。

### Amazon Q Developer（已退役）

OpenSpec 2.0 不再支持 Amazon Q Developer：它无法加载技能，且 AWS 正在退役它以支持 Kiro。`openspec init --tools amazon-q` 会以该消息停止。在为其设置的项目中，`openspec update` 会移除 OpenSpec 写入 `.amazonq/` 的提示和技能，并保留和列出你编辑过的内容。请改为设置 Kiro：`openspec init --tools kiro`。

### Antigravity

- **当前文件夹**：Antigravity v1.20.5 及更高版本从 `.agents/` 读取工作区技能和工作流。
- **旧文件夹**：在 OpenSpec 写入替换后，它会从 `.agent/` 移除等价的生成文件。自定义文件和已更改的生成文件留在 `.agent/` 供你评审。
- **共享技能**：Antigravity 读取与其他所有工具相同的 `.agents/skills/` 副本。OpenSpec 在 2.0 之前写入 `.agents/workflows/` 的工作流会在更新时移除。
- **全局技能**：对于[机器范围安装](../start/setup.md#install-the-skills-once-for-every-project)，`skills` 包把 Antigravity 的技能放在 `~/.gemini/config/skills/`，作为指向共享副本的链接或副本。`openspec update` 保持它们最新。

### Cline

技能是 `.agents/skills/` 中的共享副本。OpenSpec 在 2.0 之前写入 `.clinerules/workflows/` 的工作流会在更新时移除；你在那里的自有规则不受影响。

### Codex

- **CLI 和 IDE 扩展**：用你的想法提及 `$openspec-propose`，或运行 `/skills` 选择技能。Codex 不识别 `/openspec-propose`（[上游问题](https://github.com/openai/codex/issues/11817)）。
- **桌面应用**：在侧边栏打开 Skills 并选择 `openspec-propose`。[OpenAI 的技能文档](https://learn.chatgpt.com/docs/build-skills)描述了这两个界面。
- **共享文件夹**：Codex 读取与其他所有工具相同的 `.agents/skills/` 副本。技能按技能名称（`openspec-apply-change`）相互引用，Codex 以 `$openspec-apply-change` 调用它。
- **旧路径**：旧版本安装在 `.codex/skills/` 下的技能会在下一次 `openspec update` 时迁移。

### DeepSeek Harness

- **项目根目录**：DSH 使用最近的 `.git` 祖先，或在 Git 之外使用当前目录。在那里运行 `openspec init --tools dsh`。对于嵌套的 OpenSpec 项目，把其 `.agents/skills/` 目录的绝对路径添加到 DSH 的 `customSkillDirs`。如果名称重叠，Git 根目录的技能仍然优先（[上游发现规则](https://github.com/deepseek-ai/deepseek-harness/tree/master/packages/skill/skill-filesystem)）。
- **旧副本**：2.0 之前的 `.dsh/skills/` 副本会优先于 `.agents/skills/`。`openspec update` 会移除未改动的副本并报告你更改过的。

### Devin Desktop（原 Windsurf）

- **两个智能体**：Devin Desktop 和 Devin Local 都运行共享技能。OpenSpec 在 2.0 之前写入 `.devin/workflows/` 的工作流会在更新时移除。
- **重命名**：`--tools windsurf` 仍然解析为 `devin`。在旧 `.windsurf/` 文件夹中持有 OpenSpec 文件的项目会在下一次 `openspec update` 时被提供移动选项。

### GitHub Copilot

- **技能**：Copilot 加载 `.agents/skills/openspec-*/SKILL.md`。以 `/openspec-<skill>` 调用技能。在 CLI 中，如果技能消失但其文件仍存在，运行 `/skills reload`，然后运行 `/skills info openspec-propose` 确认发现。在 IDE 中，重启它。
- **旧提示文件**：OpenSpec 在 2.0 之前写入的 `.github/prompts/opsx-*.prompt.md` 文件会在更新时移除。

### GSD

- **项目技能**：GSD 从 [`.agents/skills/`](https://github.com/open-gsd/gsd-pi/blob/main/docs/user-docs/skills.md) 读取 OpenSpec 工作流。
- **调用**：请 GSD 使用 `openspec-<workflow>` 技能。GSD 也可以通过其技能发现设置选择匹配的技能。
- **无子智能体文件**：[`.gsd/agents/`](https://github.com/open-gsd/gsd-pi/blob/main/docs/user-docs/subagents.md) 包含 GSD 子智能体定义。OpenSpec 不会在那里写入工作流技能。

### Hermes Agent

OpenSpec 把每个技能链接到项目的 `.hermes/skills/` 文件夹。Hermes v2026.6.5 及更高版本在你信任该仓库后加载该文件夹：在项目内运行 `hermes skills trust`。在此之前，Hermes 会显示一条通知，说明它发现了项目技能但未加载它们。在较旧版本上，改为把项目的 `.hermes/skills/` 文件夹添加到 `~/.hermes/config.yaml` 中的 `skills.external_dirs`。init 在安装后会打印此提醒。

### MiniMax Code

项目安装使用 `.minimax/skills/`。全局安装使用 `~/.minimax/skills/`。

### Warp

- **OpenSpec 声明什么**：`.warp/` 中没有任何东西。不会创建或编辑 Warp 设置和 `WARP.md`。

### 其他 / 通用（共享 `.agents` 技能）

- **何时适用**：任何读取共享 `.agents/skills/` 文件夹的工具，包括矩阵中没有行的工具。当你的助手未列出时，这是要选的条目。init 选择器的搜索框可以通过 `universal`、`other`、`generic`、`custom`、`proprietary`、`unlisted`、`unsupported`、`vendor-neutral` 或 `agents.md` 找到它。
- **与其他工具并存**：每个工具读取这棵技能树。`.openspec-target` 列出项目中设置的工具。要移除一个工具，删除其文件夹（或对于没有自己文件夹的工具，删除其在 `.openspec-target` 中的行）。
- **自定义技能**：选择与 OpenSpec 内置技能不同的名称。更新会用运行中 CLI 版本的指令替换内置技能，并保留单独命名的技能。
- **`AGENTS.md`**：不创建也不编辑。目标是 `.agents/` 文件夹，而不是该文件。
