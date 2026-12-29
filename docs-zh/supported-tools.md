# 支持的工具

OpenSpec 可与许多 AI 编码助手配合使用。当你运行 `openspec init` 时，OpenSpec 会根据你当前选择的 profile/workflow 和交付模式来配置所选工具。

## 工作原理

对于每个选中的工具，OpenSpec 可以安装：

1. **Skills**（如果交付内容包含 skills）：`.../skills/openspec-*/SKILL.md`
2. **Commands**（如果交付内容包含 commands）：工具特定的 `opsx-*` 命令文件

Codex 仅支持 skills：即使交付模式设为 `commands`，OpenSpec 也会为 Codex 安装 `.agents/skills/openspec-*/SKILL.md`，并且不会生成 Codex 自定义 prompt 文件。位于旧版 `.codex/skills` 路径下、由 OpenSpec 管理的现有 skills 会在其替代文件写入后进行协调；自定义文件和存在差异的文件会被保留。

默认情况下，OpenSpec 使用 `core` profile，其中包含：
- `propose`
- `explore`
- `apply`
- `update`
- `sync`
- `archive`

你可以通过 `openspec config profile` 启用扩展工作流（`new`、`continue`、`ff`、`verify`、`bulk-archive`、`onboard`），然后运行 `openspec update`。

## 如何调用

这些文档使用 `/opsx:propose` 作为规范名称，但每个工具会按照它加载 OpenSpec 所写文件的方式来拼写。在下面的[工具目录参考](#工具目录参考)中找到你的工具的命令路径，然后在此处匹配其形式。

| OpenSpec 写入的命令文件 | 你输入的内容 | 工具 |
|------------------------------|----------|-------|
| `.../commands/opsx/<id>.*` — `opsx/` 文件夹为其提供命名空间 | `/opsx:<id>` | Claude Code、CodeBuddy、Crush、Gemini CLI、Lingma、Qoder、ZCode |
| `.../opsx-<id>.*` — 文件名即命令 | `/opsx-<id>` | 除 Amazon Q 和 Devin 之外的所有其他生成命令文件的工具 |
| `.devin/workflows/opsx-<id>.md` — 仅被 Devin 的两个 agent 之一读取 | Devin Desktop 上为 `/opsx-<id>`，Devin Local 上为 `/openspec-<skill>` | Devin Desktop\*\*\*\* |
| `.amazonq/prompts/opsx-<id>.md` — 是 prompt，不是命令 | `@opsx-<id>` | Amazon Q Developer |
| 无 — 仅 skills | `/openspec-<skill>` | CodeArts、ForgeCode、Hermes、MiniMax Code、Mistral Vibe、Zed Agent、共享 `.agents` |
| 无 — Kimi Code | `/skill:openspec-<skill>` | Kimi Code |
| 无 — Codex CLI | `$openspec-<skill>` | Codex（[不识别 `/openspec-<skill>`](https://github.com/openai/codex/issues/11817)） |

因此 `/opsx:propose` 在 Cursor 中是 `/opsx-propose`，在 Amazon Q 中是 `@opsx-propose`，在 Codex 中是 `$openspec-propose`。

有两件事独立变化，这就是为什么这些行不能合并：

- **名称。** 第 1–2 行仅在文件如何命名命令上不同，而 `opsx-<id>` / `opsx:<id>` 词干对于每个生成命令文件的工具都是相同的。
- **包装方式。** Amazon Q 将其文件加载到通过 `@` 调用的 prompt 库中。仅支持 skills 的工具完全不生成命令文件，因此它们的最后三行使用 *skill* 名称——列在[生成的 Skill 名称](#生成的-skill-名称)下——这些名称与命令 id 并非一一对应（`/opsx:apply` 对应 `openspec-apply-change` skill）。

上面的命令路径模式有意与扩展名无关（`.*`）：扩展名由工具决定（Gemini CLI 为 `.toml`，Continue 为 `.prompt`，Kiro 和 GitHub Copilot 为 `.prompt.md`），并且有些工具在选择器中会显示带扩展名的名称。匹配目录结构，而不是扩展名。

OpenSpec 生成的文件以及设置后打印的"Getting started"提示已经为你选择的工具使用了正确的形式——所以最快的答案是阅读该提示。

## 工具目录参考

| 工具（ID） | Skills 路径模式 | 命令路径模式 |
|-----------|---------------------|----------------------|
| Amazon Q Developer (`amazon-q`) | `.amazonq/skills/openspec-*/SKILL.md` | `.amazonq/prompts/opsx-<id>.md` |
| Antigravity (`antigravity`) | `.agent/skills/openspec-*/SKILL.md` | `.agent/workflows/opsx-<id>.md` |
| Auggie (`auggie`) | `.augment/skills/openspec-*/SKILL.md` | `.augment/commands/opsx-<id>.md` |
| IBM Bob Shell (`bob`) | `.bob/skills/openspec-*/SKILL.md` | `.bob/commands/opsx-<id>.md` |
| Claude Code (`claude`) | `.claude/skills/openspec-*/SKILL.md` | `.claude/commands/opsx/<id>.md` |
| Cline (`cline`) | `.cline/skills/openspec-*/SKILL.md` | `.clinerules/workflows/opsx-<id>.md` |
| Command Code (`command-code`) | `.commandcode/skills/openspec-*/SKILL.md` | `.commandcode/commands/opsx-<id>.md` |
| CodeArts (`codeartsagent`) | `.codeartsdoer/skills/openspec-*/SKILL.md` | 不生成（无命令适配器；使用基于 skill 的 `/openspec-*` 调用） |
| CodeBuddy (`codebuddy`) | `.codebuddy/skills/openspec-*/SKILL.md` | `.codebuddy/commands/opsx/<id>.md` |
| Codex (`codex`) | `.agents/skills/openspec-*/SKILL.md` | 不生成（仅 skills；使用 `$openspec-*`） |
| Devin Desktop，前身为 Windsurf (`devin`) | `.devin/skills/openspec-*/SKILL.md` | `.devin/workflows/opsx-<id>.md`\*\*\*\* |
| ForgeCode (`forgecode`) | `.forge/skills/openspec-*/SKILL.md` | 不生成（无命令适配器；使用基于 skill 的 `/openspec-*` 调用） |
| Continue (`continue`) | `.continue/skills/openspec-*/SKILL.md` | `.continue/prompts/opsx-<id>.prompt` |
| CoStrict (`costrict`) | `.cospec/skills/openspec-*/SKILL.md` | `.cospec/openspec/commands/opsx-<id>.md` |
| Crush (`crush`) | `.crush/skills/openspec-*/SKILL.md` | `.crush/commands/opsx/<id>.md` |
| Cursor (`cursor`) | `.cursor/skills/openspec-*/SKILL.md` | `.cursor/commands/opsx-<id>.md` |
| Factory Droid (`factory`) | `.factory/skills/openspec-*/SKILL.md` | `.factory/commands/opsx-<id>.md` |
| Gemini CLI (`gemini`) | `.gemini/skills/openspec-*/SKILL.md` | `.gemini/commands/opsx/<id>.toml` |
| GitHub Copilot (`github-copilot`) | `.github/skills/openspec-*/SKILL.md` | `.github/prompts/opsx-<id>.prompt.md`\*\* |
| Hermes Agent (`hermes`) | `.hermes/skills/openspec-*/SKILL.md`\*\*\* | 不生成（无命令适配器；使用基于 skill 的 `/openspec-*` 调用） |
| iFlow (`iflow`) | `.iflow/skills/openspec-*/SKILL.md` | `.iflow/commands/opsx-<id>.md` |
| Junie (`junie`) | `.junie/skills/openspec-*/SKILL.md` | `.junie/commands/opsx-<id>.md` |
| Kilo Code (`kilocode`) | `.kilocode/skills/openspec-*/SKILL.md` | `.kilo/command/opsx-<id>.md` |
| Kimi Code (`kimi`) | `.kimi-code/skills/openspec-*/SKILL.md` | 不生成（无命令适配器；使用基于 skill 的 `/skill:openspec-*` 调用） |
| Kiro (`kiro`) | `.kiro/skills/openspec-*/SKILL.md` | `.kiro/prompts/opsx-<id>.prompt.md` |
| Lingma (`lingma`) | `.lingma/skills/openspec-*/SKILL.md` | `.lingma/commands/opsx/<id>.md` |
| MiniMax Code (`minimax-code`) | `~/.minimax/skills/openspec-*/SKILL.md` | 不生成（无命令适配器；使用 MiniMax Code skills） |
| Mistral Vibe (`vibe`) | `.vibe/skills/openspec-*/SKILL.md` | 不生成（无命令适配器；使用基于 skill 的 `/openspec-*` 调用） |
| Oh My Pi (`oh-my-pi`) | `.omp/skills/openspec-*/SKILL.md` | `.omp/commands/opsx-<id>.md` |
| OpenCode (`opencode`) | `.opencode/skills/openspec-*/SKILL.md` | `.opencode/commands/opsx-<id>.md` |
| Pi (`pi`) | `.pi/skills/openspec-*/SKILL.md` | `.pi/prompts/opsx-<id>.md` |
| SourceCraft Code Assistant for VS Code (`codeassistant`) | `.codeassistant/skills/openspec-*/SKILL.md` | `.codeassistant/commands/opsx-<id>.md` |
| Qoder (`qoder`) | `.qoder/skills/openspec-*/SKILL.md` | `.qoder/commands/opsx/<id>.md` |
| Qwen Code (`qwen`) | `.qwen/skills/openspec-*/SKILL.md` | `.qwen/commands/opsx-<id>.md` |
| [Rovo Dev CLI](https://support.atlassian.com/rovo/docs/use-rovo-dev-cli/) (`rovodev`) | `.rovodev/skills/openspec-*/SKILL.md` | 不生成。Rovo 没有斜杠命令界面——它会自动匹配 skills 或通过 prompt 匹配（例如 "use the openspec-propose skill"）；`/skills` 仅用于管理它们。生成的内容按名称引用 skills，从不作为 `/openspec-*` 命令。 |
| [Zoo Code](https://github.com/Zoo-Code-Org/Zoo-Code) (`roocode`) | `.roo/skills/openspec-*/SKILL.md` | `.roo/commands/opsx-<id>.md` |
| Trae (`trae`) | `.trae/skills/openspec-*/SKILL.md` | `.trae/commands/opsx-<id>.md` |
| [Zed Agent](https://zed.dev/docs/ai/skills) (`zed`) | `.agents/skills/openspec-*/SKILL.md` | 不生成（仅 skills；使用 `/openspec-*` 或 `@openspec-*`） |
| ZCode (`zcode`) | `.zcode/skills/openspec-*/SKILL.md` | `.zcode/commands/opsx/<id>.md` |
| 共享 `.agents` skills (`agents`) | `.agents/skills/openspec-*/SKILL.md` | 不生成（无命令适配器；使用基于 skill 的 `/openspec-*` 调用） |

\*\* GitHub Copilot prompt 文件在 IDE 扩展（VS Code、JetBrains、Visual Studio）中被识别为自定义斜杠命令。Copilot CLI 目前不会直接使用 `.github/prompts/*.prompt.md`。选择 `github-copilot` 还可以设置 GitHub 托管的**云端编码 agent**——见下面的 [GitHub Copilot 云端编码 agent](#github-copilot-云端编码-agent)。

\*\*\* Hermes 默认从 `~/.hermes/skills/` 加载 skills。要使用项目本地的 OpenSpec skills，请将项目的 `.hermes/skills/` 目录添加到 `~/.hermes/config.yaml` 中的 `skills.external_dirs`；然后 Hermes 会以面向用户的斜杠调用（如 `/openspec-propose`）暴露 skills。

\*\*\*\* Windsurf 于 2026 年 6 月 2 日[更名为 Devin Desktop](https://docs.devin.ai/desktop/devin-desktop-faq)，其配置目录也随之迁移：`.devin/` 是首选的读写位置，`.windsurf/` 是旧版的只读回退位置。OpenSpec 跟随这一更名——工具 id 为 `devin`，而 `--tools windsurf` 仍会解析到它，以便现有设置脚本继续工作。如果项目仍在 `.windsurf/` 中保留 OpenSpec 文件，下一次 `openspec update` 会提示迁移；拒绝则保持原样，你自己编写的文件永远不会被触碰。工作流按文件名调用，因此 `.devin/workflows/opsx-apply.md` 就是 `/opsx-apply`。[Devin Local agent 不支持工作流](https://docs.devin.ai/desktop/devin-local)——仅支持 skills，且完全不读取 `.windsurf/`——因此每当 OpenSpec 写入 Devin skills 时，它会将其正文和入门提示保持在 `/openspec-*` skill 调用形式上，这在两个 agent 上都能工作。在仅 commands 交付模式下不会写入 skills，两者都回退到 `/opsx-*`。

SourceCraft Code Assistant 支持针对其 VS Code 扩展。其[自定义命令](https://sourcecraft.dev/portal/docs/en/code-assistant/operations/agent/slash-commands)和 [skills](https://sourcecraft.dev/portal/docs/ru/code-assistant/operations/agent/skills)仅在 VS Code 中可用。此集成不会配置 SourceCraft web 或 JetBrains。

在仅 skills 交付模式下，请让 Code Assistant 使用 `openspec-propose` skill 来处理你的想法。Skills 通过请求匹配激活；OpenSpec 不会为此工具生成 `/openspec-*` 命令。

MiniMax Code 是全局的仅 skills 集成。OpenSpec 仅在其 `~/.minimax/skills/` 下写入 `openspec-*` 目录；它不会创建仓库本地的 `.minimax` 或 `.mavis` 目录。仅 commands 交付模式会保持现有的全局 MiniMax Code skills 不变，这样一个项目的交付设置就不会移除另一个项目使用的 skills。

### GitHub Copilot 云端编码 agent

GitHub 的 [Copilot 编码 agent](https://docs.github.com/en/copilot/using-github-copilot/coding-agent) 在 GitHub 上的 GitHub Actions 环境中运行——与编辑器中的 Copilot 相互独立。OpenSpec 可以通过生成两个文件来设置它使用 OpenSpec CLI：

- `.github/workflows/copilot-setup-steps.yml` — 在 agent 的环境中安装 `@fission-ai/openspec`
- `.github/agents/openspec.agent.md` — 告诉 agent 如何驱动 OpenSpec

由于这会向你的仓库写入一个 GitHub Actions 工作流，因此它是**选择性启用**的：

| 方式 | 行为 |
|-----|----------|
| `openspec init`（交互式） | 询问是否设置云端文件。默认为**否**。 |
| `openspec init --copilot-cloud` | 无需提示即可设置（用于脚本/CI）。 |
| `openspec init --no-copilot-cloud` | 无需提示即可跳过，并移除之前生成的任何文件。 |
| `openspec update` | 从不提示。仅当你选择启用（或项目已有这些文件）时才刷新文件。如果你选择退出，它会移除 OpenSpec 管理的云端文件。 |

你的选择会保存在 `openspec/config.yaml` 中，形式为 `githubCopilot.cloudAgent: true|false`，因此非交互式更新会遵循它。OpenSpec 只会写入或移除由其生成内容的文件——如果你自定义了 `copilot-setup-steps.yml` 或 `openspec.agent.md`，或者已有自己的文件，它们会被保持原样（`init`/`update` 会告知你）。

### 何时选择共享的 `.agents` 目标

`agents` 是与厂商无关的选项：它将 skills 写入 `.agents/skills/`，这是许多 agent 工具读取的共享根目录，而不是工具特定的目录。

| 情况 | 选择 |
|-----------|------|
| 你的工具在上方有自己的行 | 它自己的 ID——你会获得该工具的集成，包括它支持时的斜杠命令 |
| 一个仓库上有多个 agent，都读取 `.agents/skills` | `agents`——一棵 skill 树，而不是每个工具一棵 |
| 你的工具尚未列出但读取 `.agents/skills` | `agents` |

将其与工具特定的 ID 一起选择是可以的；每个通常写入自己的根目录。Codex 和 Zed Agent 是例外，因为它们使用相同的规范 `.agents` 根目录。如果 Codex 与 Zed 或 `agents` 一起被选中，OpenSpec 会保留一棵由 Codex 主导的树。其交接同时为 Codex 命名 `$openspec-*`、为其他 agent 命名 `/openspec-*`，因此 `--tools all` 和现有的多 agent 设置可以继续工作，而不会有两个写入者覆盖相同的文件。一旦项目拥有 `.agents/skills/` 目录，OpenSpec 也会自动提供它——仅有 `.agents/` 是不够的，因为工具也会将该根目录用于规则和子 agent 定义。注意 `.agents` 不是 `.agent`：单数目录属于 Antigravity。

有两点需要知道：

- **仅 skills。** 不存在命令适配器，因此不会写入 `opsx-*` 命令文件；在包含 commands 的交付模式下，`openspec init` 会在 `Commands skipped for: … (no adapter)` 下报告的工具中列出 `agents`。按 skill 名称调用工作流——大多数读取 `.agents/skills` 的助手将其拼写为 `/openspec-propose`，这也是 OpenSpec 设置提示打印的形式。该目标与厂商无关，因此如果你的助手使用其他形式，请查阅其自己的文档。
- **不会创建或编辑 `AGENTS.md`。** 目标是 `.agents/` 目录。如果你的根 `AGENTS.md` 仍带有旧版本的 OpenSpec 标记块，`openspec update` 会将其剥离——见[迁移指南](migration-guide.md)。

此处的 Zed 支持针对内置的 Zed Agent。Zed External Agents 和 Terminal Threads 使用它们自己的集成。Agent Skills 需要 [Zed v1.4.2](https://github.com/zed-industries/zed/releases/tag/v1.4.2) 或更高版本。在未受信任的工作树中，项目本地的 skills 不可用，直到你[授予信任](https://zed.dev/docs/worktree-trust)。

由于 `.agents/skills/` 由 Codex、Zed Agent 和与厂商无关的目标共享，因此值得了解 OpenSpec 在那里声明了什么：它只为你所选工作流写入、刷新和移除 `openspec-*` skill 目录，外加一个 `.openspec-target` 标记，记录是 Codex、Zed Agent 还是与厂商无关的目标渲染了该共享树。该目录中的其他任何内容都不会被触碰。请将 `openspec-*` 名称和标记视为 OpenSpec 的——对其内部的编辑会在下一次 `openspec update` 时被替换，与其他所有工具相同。

对于没有标记的项目，OpenSpec 从受管理的 skill 引用推断所有权：`$openspec-*` 表示 Codex，`/openspec-*` 表示与厂商无关的目标。与旧版 `.codex/skills` 并存的通用规范树会被视为较旧的双目标安装，并合并到兼容的共享树中。

`openspec update` 也遵循这一所有权。如果项目将 `.agents` 作为与厂商无关的目标拥有，而仅从零散的 prompt 文件检测到残留的 Codex 安装，更新会保留已建立的 `agents` 树，而不是用 Codex 语法重写它，并保留那些旧 prompt 文件而不是删除它们。要将共享树交给 Codex，请显式运行 `openspec init --tools codex`。

## 非交互式设置

对于 CI/CD 或脚本化设置，使用 `--tools`（以及可选的 `--profile`）：

```bash
# Configure specific tools
openspec init --tools claude,cursor

# Configure all supported tools
openspec init --tools all

# Skip tool configuration
openspec init --tools none

# Override profile for this init run
openspec init --profile core
```

**可用的工具 ID（`--tools`）** — 也接受 `windsurf`，作为 `devin` 的别名：`amazon-q`、`antigravity`、`auggie`、`bob`、`claude`、`cline`、`command-code`、`codeartsagent`、`codex`、`devin`、`forgecode`、`codebuddy`、`continue`、`costrict`、`crush`、`cursor`、`factory`、`gemini`、`github-copilot`、`hermes`、`iflow`、`junie`、`kilocode`、`kimi`、`kiro`、`lingma`、`minimax-code`、`vibe`、`oh-my-pi`、`opencode`、`pi`、`qoder`、`qwen`、`roocode`、`codeassistant`、`trae`、`zed`、`zcode`、`agents`

## 依赖工作流的安装

OpenSpec 根据所选工作流安装工作流产出物：

- **Core profile（默认）：** `propose`、`explore`、`apply`、`update`、`sync`、`archive`
- **自定义选择：** 所有工作流 ID 的任意子集：
  `propose`、`explore`、`new`、`continue`、`apply`、`update`、`ff`、`sync`、`archive`、`bulk-archive`、`verify`、`onboard`

换句话说，skill/command 的数量取决于 profile 和交付模式，而不是固定的。

## 生成的 Skill 名称

当由 profile/workflow 配置选中时，OpenSpec 会生成这些 skills：

- `openspec-propose`
- `openspec-explore`
- `openspec-new-change`
- `openspec-continue-change`
- `openspec-apply-change`
- `openspec-update-change`
- `openspec-ff-change`
- `openspec-sync-specs`
- `openspec-archive-change`
- `openspec-bulk-archive-change`
- `openspec-verify-change`
- `openspec-onboard`

命令行为见[命令](commands.md)，`init`/`update` 选项见 [CLI](cli.md)。

## 相关

- [CLI 参考](cli.md) — 终端命令
- [命令](commands.md) — 斜杠命令和 skills
- [入门](getting-started.md) — 首次设置
