# CLI 参考

OpenSpec CLI（`openspec`）提供用于项目初始化、校验、状态查看和管理的终端命令。这些命令与 [命令](commands.md) 中记录的 AI 斜杠命令（如 `/opsx:propose`）互为补充。

## 概览

| 类别 | 命令 | 用途 |
|----------|----------|---------|
| **初始化** | `init`, `update` | 在项目中初始化并更新 OpenSpec |
| **Store（独立的 OpenSpec 仓库）** | `store setup`, `store register`, `store unregister`, `store remove`, `store list`, `store doctor` | 管理 store —— 你已注册的独立 OpenSpec 仓库 |
| **健康检查** | `doctor` | 报告已解析根目录的关系健康状况 |
| **工作上下文** | `context` | 组装工作集（根目录 + 引用的 store） |
| **个人工作集** | `workset create`, `workset list`, `workset open`, `workset remove` | 在你的工具中保存并打开个人的本地工作视图 |
| **浏览** | `list`, `view`, `show` | 浏览 change 和 spec |
| **校验** | `validate` | 检查 change 和 spec 中的问题 |
| **生命周期** | `archive` | 完成已完成的 change |
| **工作流** | `new change`, `status`, `instructions`, `templates`, `schemas` | 产物驱动的工作流支持 |
| **Schema** | `schema init`, `schema fork`, `schema validate`, `schema which` | 创建和管理自定义工作流 |
| **配置** | `config` | 查看和修改设置 |
| **实用工具** | `feedback`, `completion` | 反馈与 shell 集成 |

---

## 人类命令与 Agent 命令

大多数 CLI 命令是为终端中的**人类使用**而设计的。部分命令还通过 JSON 输出支持 **agent/脚本使用**。

### 仅限人类的命令

这些命令是交互式的，专为终端使用而设计：

| 命令 | 用途 |
|---------|---------|
| `openspec init` | 初始化项目（交互式提示） |
| `openspec view` | 交互式仪表板 |
| `openspec workset open <name>` | 打开已保存的工作集（编辑器窗口或终端 agent 会话） |
| `openspec config edit` | 在编辑器中打开配置 |
| `openspec feedback` | 通过 GitHub 提交反馈 |
| `openspec completion install` | 安装 shell 补全 |

### 兼容 Agent 的命令

这些命令支持 `--json` 输出，供 AI agent 和脚本以编程方式使用：

| 命令 | 人类使用 | Agent 使用 |
|---------|-----------|-----------|
| `openspec list` | 浏览 change/spec | `--json` 获取结构化数据 |
| `openspec show <item>` | 读取内容 | `--json` 便于解析 |
| `openspec validate` | 检查问题 | `--all --json` 批量校验 |
| `openspec status` | 查看产物进度 | `--json` 获取结构化状态 |
| `openspec instructions` | 获取后续步骤 | `--json` 获取 agent 指令 |
| `openspec templates` | 查找模板路径 | `--json` 解析路径 |
| `openspec schemas` | 列出可用 schema | `--json` 发现 schema；`--store <id>` 选择已注册的根目录 |
| `openspec store setup <id>` | 创建并注册本地 store | `--json` 配合显式输入获取结构化初始化输出 |
| `openspec store register <path>` | 注册已有 store | `--json` 获取结构化注册输出 |
| `openspec store unregister <id>` | 忘记本地 store 注册 | `--json` 获取结构化清理输出 |
| `openspec store remove <id>` | 删除已注册的本地 store 文件夹 | `--yes --json` 非交互式删除 |
| `openspec store list` | 浏览已注册的 store | `--json` 获取结构化注册信息 |
| `openspec store doctor` | 检查本地 store 设置 | `--json` 获取结构化诊断 |
| `openspec new change <id>` | 创建仓库内的 change 脚手架 | `--json`，另加 `--store <id>` 将已注册的 store 用作 OpenSpec 根目录 |
| `openspec workset create [name]` | 组合个人工作视图 | `--member <path> --json` 非交互式组合 |
| `openspec workset list` | 浏览已保存的工作集 | `--json` 获取结构化视图 |
| `openspec workset remove <name>` | 删除已保存的视图 | `--yes --json` 非交互式移除 |

---

## 全局选项

这些选项适用于所有命令：

| 选项 | 描述 |
|--------|-------------|
| `--version`, `-V` | 显示版本号 |
| `--no-color` | 禁用彩色输出 |
| `--help`, `-h` | 显示命令帮助 |

---

## 初始化命令

### `openspec init`

在项目中初始化 OpenSpec。创建文件夹结构并配置 AI 工具集成。

默认行为使用全局配置默认值：profile 为 `core`，交付方式为 `both`，工作流为 `propose, explore, apply, update, sync, archive`。

```
openspec init [path] [options]
```

使用 `--language <language>` 为新项目的 `openspec/config.yaml` 添加语言指令。对于已有项目，请编辑配置的 `context` 字段，这样 OpenSpec 就永远不会覆盖项目特定的指引。

**参数：**

| 参数 | 必需 | 描述 |
|----------|----------|-------------|
| `path` | 否 | 目标目录（默认：当前目录） |

**选项：**

| 选项 | 描述 |
|--------|-------------|
| `--tools <list>` | 非交互式配置 AI 工具。使用 `all`、`none` 或逗号分隔的列表 |
| `--language <language>` | 创建新配置时以该语言写入产物 |
| `--force` | 无需提示自动清理旧版文件 |
| `--profile <profile>` | 为本次 init 运行覆盖全局 profile（`core` 或 `custom`） |
| `--no-animation` | 显示静态欢迎界面而非动画界面 |
| `--copilot-cloud` | 无需提示即设置 GitHub Copilot [云端编码 agent 文件](supported-tools.md#github-copilot-云端编码-agent) |
| `--no-copilot-cloud` | 无需提示即跳过 GitHub Copilot 云端编码 agent 文件 |

`--profile custom` 使用全局配置（`openspec config profile`）中当前选中的工作流。

当设置了 `OPENSPEC_NO_ANIMATION` 环境变量（任意值，包括空值）、`NO_COLOR` 设置为非空值，或操作系统启用了减少动态效果偏好（macOS 的"减弱动态效果"、GNOME 禁用动画）时，也会跳过欢迎动画。

**支持的工具 ID（`--tools`）** —— 也接受 `windsurf`，作为 `devin` 的别名：`amazon-q`, `antigravity`, `auggie`, `bob`, `claude`, `cline`, `command-code`, `codeartsagent`, `codex`, `devin`, `forgecode`, `codebuddy`, `continue`, `costrict`, `crush`, `cursor`, `factory`, `gemini`, `github-copilot`, `hermes`, `iflow`, `junie`, `kilocode`, `kimi`, `kiro`, `lingma`, `minimax-code`, `vibe`, `oh-my-pi`, `opencode`, `pi`, `codeassistant`, `qoder`, `qwen`, `rovodev`, `roocode`, `trae`, `zed`, `zcode`, `agents`

> 此列表与 `src/core/config.ts` 中的 `AI_TOOLS` 保持一致。各工具的 skill 和命令路径请参见[支持的工具](supported-tools.md)。

**示例：**

```bash
# Interactive initialization
openspec init

# Initialize in a specific directory
openspec init ./my-project

# Non-interactive: configure for Claude and Cursor
openspec init --tools claude,cursor

# Non-interactive: configure global MiniMax Code skills
openspec init --tools minimax-code

# Configure for all supported tools
openspec init --tools all

# Override profile for this run
openspec init --profile core

# Skip prompts and auto-cleanup legacy files
openspec init --force
```

**创建的内容：**

```
openspec/
├── specs/              # Your specifications (source of truth)
├── changes/            # Proposed changes
└── config.yaml         # Project configuration

.claude/skills/         # Claude Code skills (if claude selected)
.cursor/skills/         # Cursor skills (if cursor selected)
.cursor/commands/       # Cursor OPSX commands (if delivery includes commands)
.agents/skills/         # Shared skills for AGENTS.md-compatible tools (if agents selected)
... (other tool configs)
```

---

### `openspec update`

升级 CLI 后更新 OpenSpec 指令文件。使用你当前的全局 profile、选中的工作流和交付模式重新生成 AI 工具配置文件。

```
openspec update [path] [options]
```

**参数：**

| 参数 | 必需 | 描述 |
|----------|----------|-------------|
| `path` | 否 | 目标目录（默认：当前目录） |

**选项：**

| 选项 | 描述 |
|--------|-------------|
| `--force` | 即使文件已是最新也强制更新 |
| `--dry-run` | 报告更新会带来的变更，不写入任何内容 |
| `--json` | 与 `--dry-run` 一起使用时，以 JSON 打印计划中的变更 |

**示例：**

```bash
# Update instruction files after npm upgrade
npm install -g @fission-ai/openspec@latest
openspec update
```

**预览更新：**

`--dry-run` 报告更新会添加、修改或删除的文件，且不写入任何内容。路径相对于项目；项目之外的文件（主目录中的 skill）以 `~/` 前缀显示。

```bash
openspec update --dry-run --json
```

```json
{
  "changes": [
    { "path": ".claude/skills/openspec-explore/SKILL.md", "action": "update", "tool": "claude" },
    { "path": "~/.minimax/skills/openspec-propose/SKILL.md", "action": "add", "tool": "minimax-code" }
  ],
  "notes": [],
  "failures": []
}
```

该计划就是非交互式运行所做的事情，并列出它会触及的每个文件：从工具旧目录移出的文件、profile 出现之前安装所保存的全局配置、Copilot 云端 agent 文件，以及在使用 `--force` 时的旧版产物清理。属于 OpenSpec 本身而非某个工具的文件带有 `tool: "openspec"`。`notes` 标记终端用户会被询问的步骤，每项都有一个稳定的 `code`：`legacy-tool-directories`（列为已执行的移动）和 `legacy-artifacts`（不带 `--force` 时更新会保留的旧布局文件）。`failures` 列出真实更新会失败的工具，包括无法进行的写入（文件位置被目录占用、无写入权限）；对于该工具，计划会在更新会停止的地方停止，而一个损坏的工具不会让你失去计划的其余部分。对于普通刷新，两者都为空。
完整参考见 [openspec.dev/docs/cli](https://openspec.dev/docs/cli)。

`--dry-run --json` 失败时仍会打印恰好一个 JSON 文档，即空计划加上一个 `status` 数组，并以非零状态退出。

请先升级包。指令文件由已安装的 CLI 生成，因此针对过时的安装运行 `openspec update` 会报告一切已是最新，而不会添加新版本附带的工作流。

为了让这一点可见，`openspec update` 会询问 npm registry 是否已发布更新的 CLI。当你的版本落后时，它会提供升级：

```text
A newer OpenSpec CLI is available (v1.6.0 → v1.7.0).
  Running from: /usr/local/lib/node_modules/@fission-ai/openspec
? Upgrade to v1.7.0 now? (Y/n)
```

回答 yes 后，它会运行 `npm install -g @fission-ai/openspec@latest`，然后用新的 CLI 重新运行更新，使新工作流在同一条命令中落地。它通过询问已安装二进制的版本来确认升级，而不是信任 npm 的退出码，因此如果 `PATH` 中更靠前的另一个安装仍在响应，它会告知你而不是声称成功。回答 no 后，它会打印该命令并使用你现有的 CLI 进行更新。Ctrl-C 会停止该命令。

该提示仅出现在交互式终端中，且仅当 npm 拥有该安装时出现 —— 这是 `npm install -g` 真正能修复的唯一情况。其他所有情况都会得到与其安装方式相匹配的命令：

| OpenSpec 的安装方式 | 你会得到 |
|---------------------------|--------------|
| 全局 npm 安装 | 提示，并为你运行升级 —— 在交互式终端中；管道输出则得到打印的命令 |
| 全局 pnpm、bun、yarn 或 volta 安装 | 对应管理器自己的命令：`pnpm add -g …@latest`、`bun add -g …@latest`、`yarn global add …@latest` 或 `volta install …@latest` |
| 作为项目的依赖 | 一条更新该依赖的提示，因为其包管理器拥有 lockfile |
| `npx` / `dlx` 缓存 | `npx @fission-ai/openspec@latest update` —— 该命令本身就是更新，因此没有第二步 |
| git clone | 无 —— 你的版本就是分支所说的版本 |

每当打印任何内容时，都会指明正在运行的 CLI 是从哪个目录加载的 —— 当你确实升级了但过时的 shim 仍占据你的 `PATH` 时，这就是要检查的东西。

当 npm 导出 `npm_config_registry` 时，它会向该 registry 询问，否则询问 `https://registry.npmjs.org`。不会读取 `.npmrc`：让文件内容决定出站请求的去向是一种值得避免的流程，而且项目的 `.npmrc` 会随仓库一起传播。在私有镜像上，请导出 `npm_config_registry` —— 或设置 `OPENSPEC_NO_UPDATE_CHECK` 完全跳过检查。当 `CI` 设置为除显式关闭值（`false`、`0`、`no`、`off` 或空）之外的任何值时、在 `NODE_ENV=test` 下，以及每当设置了 `OPENSPEC_NO_UPDATE_CHECK`（任意值）、`DO_NOT_TRACK=1` 或 `OPENSPEC_TELEMETRY=0` 时，都会跳过该检查。它在更新之前运行，最多可延迟更新 1.5 秒 —— 超过该时间就会放弃，即使网络静默丢包，并且在 registry 不可达时保持安静。

**如何判定"已是最新"：** skill 文件会记录生成它们的版本，因此 OpenSpec 会将其与已安装的 CLI 进行比较。命令文件不带版本戳，因此对于有命令但没有 skill 的工具（交付方式为 `commands`），OpenSpec 会将文件内容与它现在会生成的内容进行比较 —— 对这些文件的编辑会被视为漂移并被覆盖。在交付方式为 `skills` 或 `both` 时，只检查记录的版本，因此版本仍然匹配的手工编辑文件会被保留；使用 `--force` 可重写它。无论哪种方式，生成的文件都归 OpenSpec 所有 —— 请将你自己的指令放在别处。

---

## Store（独立的 OpenSpec 仓库）

> **Beta。** Store 及基于它们构建的功能（引用、工作上下文、工作集）是新增的；命令名称、标志、文件格式和 JSON 输出可能在不同版本之间改变形态。以问题为先的演练请参见 [store 指南](stores-beta/user-guide.md)。

store 是你在本机上注册的独立 OpenSpec 仓库 —— 例如规划仓库或契约仓库。注册 store 后，普通命令（`list`、`show`、`status`、`validate`、`new change`、`archive` 等）可以通过传入 `--store <id>` 从任何位置作用于它。

### `openspec store setup`

创建并注册本地 store。在终端中不带参数时，OpenSpec 会引导用户完成设置。Agent 和脚本应传入显式输入并使用 `--json`。

```bash
openspec store setup [id] [options]
```

**选项：**

| 选项 | 描述 |
|--------|-------------|
| `--path <path>` | store 应存放的文件夹（例如 `~/openspec/<id>`） |
| `--remote <url>` | 在新 store 的 `store.yaml` 中记录规范远程地址 |
| `--init-git` | 初始化 Git 仓库并创建初始提交（默认） |
| `--no-init-git` | 跳过所有 Git 操作：不初始化、不创建初始提交 |
| `--json` | 输出 JSON |

非交互式运行（`--json`、脚本、agent）必须同时传入 store id 和 `--path`。在交互式终端中，设置会在一个可见的、用户拥有的位置（例如 `~/openspec/<id>`）提示位置并提供可编辑的建议；它绝不会默认使用 OpenSpec 的托管数据目录。

示例：

```bash
openspec store setup
openspec store setup team-context
openspec store setup team-context --path ~/openspec/team-context --no-init-git
openspec store setup team-context --path ~/openspec/team-context --no-init-git --json
```

### `openspec store register`

注册已有的本地 store 文件夹。在 store beta 期间，根目录可以在任何 change 存在、spec 被应用或 change 被归档之前注册；在这种情况下，`openspec/changes/`、`openspec/specs/` 和 `openspec/changes/archive/` 可能不存在，直到普通命令创建它们。声明了 `store: <id>` 的仅配置仓库仍然是指向另一个 store 的指针，除非该指针被移除，否则不会作为 store 根目录注册。

```bash
openspec store register [path] [options]
```

**选项：**

| 选项 | 描述 |
|--------|-------------|
| `--id <id>` | store id；默认为 store 元数据或文件夹名称 |
| `--yes` | 确认为健康的 OpenSpec 根目录创建 store 身份元数据 |
| `--json` | 输出 JSON |

### `openspec store unregister`

忘记本地 store 注册而不删除文件。

```bash
openspec store unregister <id> [--json]
```

当 store 被移动、克隆到别处，或不应再在本机上由 OpenSpec 显示时使用。

### `openspec store remove`

忘记本地 store 注册并删除其本地文件夹。

```bash
openspec store remove <id> [--yes] [--json]
```

`remove` 在交互式终端中会在删除前显示确切的文件夹。Agent、脚本和 JSON 调用方必须传入 `--yes` 以确认删除。OpenSpec 拒绝删除不包含匹配 store 元数据的文件夹。

### `openspec store list`

列出本地已注册的 store。

```bash
openspec store list [--json]
openspec store ls [--json]
```

### `openspec store doctor`

检查本地 store 注册、元数据和 Git 是否存在。

```bash
openspec store doctor [id] [--json]
```

Doctor 仅用于诊断；它报告缺失的根目录、元数据不匹配和无效的本地注册表状态，而不修改 store。

### 从项目引用 store

项目仓库可以在 `openspec/config.yaml` 中声明其工作所依赖的 store：

```yaml
schema: spec-driven
references:
  - team-context
```

此后，该仓库中 `openspec instructions` 的输出（包括按产物的界面和 `apply` 界面，JSON 与人类模式）会携带每个被引用 store 的 spec 索引 —— spec id、来自每个 spec 的 Purpose 部分的一行摘要，以及获取命令（`openspec show <spec-id> --type spec --store <id>`）。该索引在每次运行时从已注册的检出实时构建；spec 内容绝不会被复制到输出中。

引用是只读上下文。它们绝不会改变命令作用的位置：工作仍留在仓库自己的根目录中，写入被引用的 store 仍然是显式的 `--store` 操作。无法解析的引用（例如本机上未注册的 store）会降级为索引中的警告并附带确切的修复方法，指令仍会生成。`openspec doctor` 在一处报告引用健康状况。

### 记录 store 的克隆来源

store 可以在其提交的身份文件中记录其规范克隆源，这样入门流程就不会在"注册 store"处陷入死胡同：

```bash
openspec store setup team-context --path ~/openspec/team-context \
  --remote git@github.com:acme/team-context.git
```

远程地址会写入初始提交中的 `.openspec-store/store.yaml`，因此每个克隆一出生就知道它。对于已有的 store，请手动编辑 `store.yaml` 并提交。`store doctor` 会显示记录的远程地址（以及检出观察到的 Git origin）；setup/register 的共享指引会指明它；register 会将检出的 origin 记录到机器本地注册表中。

引用声明也可以携带克隆源，这样还没有该 store 的队友会得到完整、可粘贴的修复方法（`git clone <remote> <path> && openspec store register <path> --id <id>`）：

```yaml
references:
  - { id: team-context, remote: "git@github.com:acme/team-context.git" }
```

记录远程地址不是同步：OpenSpec 绝不会自行克隆、拉取或推送 store。

### 声明默认 store

规划完全外部化的仓库 —— 没有本地 `openspec/specs/` 或 `openspec/changes/` —— 可以声明一次其 store，而不必在每条命令上传递 `--store`：

```yaml
# openspec/config.yaml (the only file under openspec/)
store: team-context
```

普通命令随后会自动解析到声明的 store；根目录横幅和 JSON 的 `root` 块会报告 `source: "declared"` 及 store id，打印的提示仍带有 `--store <id>`。该声明是回退，绝不是覆盖：显式的 `--store` 始终优先，而带有真实规划文件夹的目录会忽略该指针（并给出警告）。要将指针仓库转换为本地 OpenSpec 根目录，请移除 `store:` 行并运行 `openspec init` —— 在声明存在时 init 拒绝创建脚手架。

机器级变体可一次性覆盖所有仓库：`openspec config set defaultStore <id>`（参见配置）。它仅在 `--store`、本地根目录和项目指针都解析失败后才会被考虑；根目录横幅和 JSON 的 `root` 块随后会报告 `source: "global_default"`。

## Doctor（关系健康）

一个只读问题，一个地方：OpenSpec 根目录是否健康，以及它引用的 store 在本机上是否可用？

```bash
openspec doctor [--store <id>] [--json]
```

报告将根目录健康、store 元数据健康（包括记录的远程地址与检出的 origin 不一致时的提示，以及 store 检出落后于其上次获取的上游跟踪引用时的提示）和引用健康（与 instructions 显示的相同诊断，并为未解析的引用提供克隆修复方法）分开。任何严重程度的健康发现都以 0 退出 —— agent 读取 `status` 数组；只有命令失败（无根目录、未知 store）才以 1 退出。Doctor 绝不会克隆、同步或修复。要获取组装后的集合本身而非其健康状况，请使用 `openspec context`。

## 工作上下文（组装后的集合）

通过 OpenSpec 声明与此工作相关的一切，都在一个工作集中：OpenSpec 根目录及其引用的 store。

```bash
openspec context [--store <id>] [--json] [--code-workspace <path> [--force]]
```

JSON 简报可供 agent 使用（每个可用的被引用 store 都带有其获取配方；未解析的成员带有与 instructions 和 doctor 显示的相同修复方法）。`--code-workspace` 还会写入一个 VS Code 工作区文件，包含根目录加上可用的被引用 store（`ref:<id>` 文件夹）—— 这是该命令执行的唯一写入，若文件已存在且未带 `--force` 则拒绝。不可用的成员会被报告，绝不会被猜测。

"工作上下文"是组装后的集合；`openspec/config.yaml` 中的 `context:` 字段是注入到指令中的项目背景 —— 这是两件不同的事。`openspec doctor` 回答该集合是否健康；`openspec context` 回答该集合是什么。

## 个人工作集

> **Beta。** 工作集是新的 beta 界面的一部分；命令、标志和文件格式可能在不同版本之间改变形态。演练请参见 [store 指南](stores-beta/user-guide.md#worksets重新打开你一起工作的文件夹)。

工作集是你一起工作的文件夹的个人命名视图 —— 一个规划根目录加上你选择的任何其他内容 —— 保存在你的机器上，并可在你的工具中按名称重新打开。它纯粹是本地性的：绝不提交、绝不共享、绝不从声明派生，移除一个工作集绝不会触及成员文件夹。

```bash
openspec workset create [name] [--member <path> | --member <name>=<path>]... [--tool <id>] [--json]
openspec workset list [--json]
openspec workset open <name> [--tool <id>]
openspec workset remove <name> [--yes] [--json]
```

`create` 运行一个简短的引导流程（或非交互式地接受 `--member` 标志；第一个成员是主成员 —— 会话从那里开始）。`open` 启动所选工具：编辑器（VS Code、Cursor）打开一个包含所有成员的窗口并返回；CLI agent（Claude Code、codex）接管此终端作为附加了所有成员的会话，且不预填提示，在你退出时结束。打开时缺失的成员文件夹会被跳过并给出提示；其余会打开。保存的工具偏好可在每次打开时用 `--tool` 覆盖。

支持新工具是配置而非代码。每个工具都是两种启动风格之一 —— `workspace-file`（使用生成的 `.code-workspace` 启动）或 `attach-dirs`（每个成员一个附加标志）—— 全局 `config.json` 中的 `openers` 键（用 `openspec config edit` 打开）可按字段添加工具或调整内置工具：

```json
{
  "openers": {
    "zed": { "style": "workspace-file" },
    "claude": { "attach_flag": "--dir" }
  }
}
```

所有工作集状态都位于全局数据目录的 `worksets/` 文件夹下（保存的视图加上生成的 `<name>.code-workspace` 文件，每次打开时重新生成）；删除该文件夹会移除所有痕迹。

---

## 浏览命令

### `openspec list`

列出项目中的 change 或 spec。

```
openspec list [options]
```

**选项：**

| 选项 | 描述 |
|--------|-------------|
| `--specs` | 列出 spec 而非 change |
| `--changes` | 列出 change（默认） |
| `--sort <order>` | 按 `recent`（默认）或 `name` 排序 |
| `--json` | 以 JSON 输出 |

**示例：**

```bash
# List all active changes
openspec list

# List all specs
openspec list --specs

# JSON output for scripts
openspec list --json
```

**输出（文本）：**

```
Changes:
  add-dark-mode     No tasks      just now
```

---

### `openspec view`

显示用于探索 spec 和 change 的交互式仪表板。

```
openspec view
```

打开一个基于终端的界面，用于导航项目的规范和 change。

---

### `openspec show`

显示 change 或 spec 的详细信息。

```
openspec show [item-name] [options]
```

**参数：**

| 参数 | 必需 | 描述 |
|----------|----------|-------------|
| `item-name` | 否 | change 或 spec 的名称（省略时会提示） |

**选项：**

| 选项 | 描述 |
|--------|-------------|
| `--type <type>` | 指定类型：`change` 或 `spec`（无歧义时自动检测） |
| `--json` | 以 JSON 输出 |
| `--no-interactive` | 禁用提示 |

**change 专用选项：**

| 选项 | 描述 |
|--------|-------------|
| `--deltas-only` | 仅显示 delta spec（JSON 模式） |

**spec 专用选项：**

| 选项 | 描述 |
|--------|-------------|
| `--requirements` | 仅显示需求，排除场景（JSON 模式） |
| `--no-scenarios` | 排除场景内容（JSON 模式） |
| `-r, --requirement <id>` | 按从 1 开始的索引显示特定需求（JSON 模式） |

**示例：**

```bash
# Interactive selection
openspec show

# Show a specific change
openspec show add-dark-mode

# Show a specific spec
openspec show auth --type spec

# JSON output for parsing
openspec show add-dark-mode --json
```

---

## 校验命令

### `openspec validate`

校验 change 和 spec 的结构问题，并检查 change 的 MODIFIED 需求与其将替换的主 spec 是否一致。

```
openspec validate [item-name] [options]
```

没有 spec delta 的 change 会校验失败，除非其 `.openspec.yaml` 声明了 `skip_specs: true`（用于纯重构、工具或文档工作 —— 参见[配方 5](examples.md#配方-5不改变行为的重构)）。

**参数：**

| 参数 | 必需 | 描述 |
|----------|----------|-------------|
| `item-name` | 否 | 要校验的特定项（省略时会提示） |

**选项：**

| 选项 | 描述 |
|--------|-------------|
| `--all` | 校验所有 change 和 spec |
| `--changes` | 校验所有 change |
| `--specs` | 校验所有 spec |
| `--archived` | 校验已归档的 change 是否所有任务都已完成（用于 pre-commit lint） |
| `--type <type>` | 名称有歧义时指定类型：`change` 或 `spec` |
| `--strict` | 启用严格校验模式 |
| `--json` | 以 JSON 输出 |
| `--concurrency <n>` | 最大并行校验数（默认：6，或 `OPENSPEC_CONCURRENCY` 环境变量） |
| `--no-interactive` | 禁用提示 |

`--archived` 是独立的作用域：它不校验 spec delta（归档时已应用），而是验证 `changes/archive/` 下的每个 change 的 `tasks.md` 复选框是否全部勾选，若有未勾选的则以非零状态退出。这能捕获带着未完成工作被归档的 change —— 在 pre-commit 钩子中很方便。

**示例：**

```bash
# Interactive validation
openspec validate

# Validate a specific change
openspec validate add-dark-mode

# Validate all changes
openspec validate --changes

# Validate everything with JSON output (for CI/scripts)
openspec validate --all --json

# Strict validation with increased parallelism
openspec validate --all --strict --concurrency 12

# Fail if any archived change still has unchecked tasks
openspec validate --archived
```

**输出（文本）：**

```
Validating add-dark-mode...
  ✓ proposal.md valid
  ✓ specs/ui/spec.md valid
  ⚠ design.md: missing "Technical Approach" section

1 warning found
```

**输出（JSON）：**

```json
{
  "version": "1.0.0",
  "results": {
    "changes": [
      {
        "name": "add-dark-mode",
        "valid": true,
        "warnings": ["design.md: missing 'Technical Approach' section"]
      }
    ]
  },
  "summary": {
    "total": 1,
    "valid": 1,
    "invalid": 0
  }
}
```

---

## 生命周期命令

### `openspec archive`

归档已完成的 change 并将 delta spec 合并到主 spec。

```
openspec archive [change-name] [options]
```

**参数：**

| 参数 | 必需 | 描述 |
|----------|----------|-------------|
| `change-name` | 否 | 要归档的 change（省略时会提示；当没有任何东西能回答提示时必需） |

**选项：**

| 选项 | 描述 |
|--------|-------------|
| `-y, --yes` | 跳过确认提示。当没有任何东西能回答它们时必需 —— AI agent、CI 任务或任何 stdin 关闭的运行 |
| `--skip-specs` | 为一次归档运行跳过 spec 更新。永久没有 spec delta 的 change 应在其 `.openspec.yaml` 中声明 `skip_specs: true` —— 这样无需标志即可归档 |
| `--no-validate` | 跳过校验（需要确认）。同时禁用能力退役 —— 没有校验器结论，就不会退役任何东西 |

**示例：**

```bash
# Interactive archive (asks which change, then confirms)
openspec archive

# Archive specific change
openspec archive add-dark-mode

# Archive without prompts (agents, CI, scripts)
openspec archive add-dark-mode --yes

# Archive a tooling change that doesn't affect specs
openspec archive update-ci-config --skip-specs
```

**退役能力：** 将退役标记添加到 change 元数据：

```yaml
# openspec/changes/retire-legacy/.openspec.yaml
schema: spec-driven
retire_capabilities: true
```

然后正常归档该 change：

```bash
openspec archive retire-legacy --yes
```

**保留你自己的元数据：** 以小写 `x-` 开头的顶层键归你所有。OpenSpec 绝不会读取、写入或报告它，因此 `openspec validate --strict` 在携带工具特定数据的 change 上仍保持通过：

```yaml
# openspec/changes/add-dark-mode/.openspec.yaml
schema: spec-driven
x-tracker: SB-5497
x-jiraKey: ABC-1
```

前缀之后的名称由你选择，任意大小写或拼写均可，只要非空且不含空白字符。有两个限制：前缀本身必须小写，因此 `X-Tracker` 仍会被报告；扩展只能位于顶层 —— `initiative:` 内的键无论叫什么都会被拒绝。任何其他无法识别的顶层键仍会被报告为没有效果。

当 change 移除了能力的最后一个需求时，OpenSpec 会删除其现存的 `spec.md`。同一 change 中的其他能力 delta 仍会更新其主 spec。没有该标记时，归档会在更改任何文件之前停止，并提示你添加它。

**它做什么：**

1. 校验 change（除非 `--no-validate`）
2. 提示确认（除非 `--yes`）
3. 在更改任何主 spec 之前认领归档目标位置
4. 校验并将活动 delta spec 合并到 `openspec/specs/` —— 其最后一个需求被该 change 移除的能力会被退役，其 spec 文件会被删除，但仅当该 change 的 `.openspec.yaml` 在其 `schema:` 旁声明了 `retire_capabilities: true` 时
5. 将 change 文件夹移动到 `openspec/changes/archive/YYYY-MM-DD-<name>/`
6. 如果在确保完整归档之前 spec 变更或最终移动失败，则恢复 spec，并将 change 留在或返回其活动路径
7. 如果经过验证的回退副本完成但暂存源清理失败，则保留完整归档和已提交的 spec 状态以供恢复

**没有终端时：** AI agent、CI 任务或任何 stdin 关闭的运行无法回答步骤 2，因此归档会在触及任何东西之前停止，以 1 退出，并指明要重新运行的命令 —— `openspec archive <name> --yes`，携带你传入的其他标志。请预先传入 `--yes`（以及 change 名称）以跳过这一往返。

---

## 工作流命令

这些命令支持产物驱动的 OPSX 工作流。它们对检查进度的人类和确定后续步骤的 agent 都很有用。

### `openspec new change`

在已解析的 OpenSpec 根目录中创建 change 目录和可选的签入元数据。

```bash
openspec new change <name> [options]
```

change 名称必须使用小写 kebab-case：小写字母、数字和单个连字符。它们不能包含空格、下划线、大写字母、连续连字符或首尾连字符。允许前导数字，因此你可以为 change 添加前缀以排序或分层，例如 `100-add-feature` 或 `00001-add-auth`。

**选项：**

| 选项 | 描述 |
|--------|-------------|
| `--description <text>` | 添加到 `README.md` 的描述 |
| `--goal <text>` | 随 change 存储的可选目标元数据 |
| `--schema <name>` | 要使用的工作流 schema |
| `--store <id>` | 用作 OpenSpec 根目录的 store id（store 是你已注册的独立 OpenSpec 仓库） |
| `--json` | 输出 JSON |

示例：

```bash
openspec new change add-billing-api
openspec new change add-billing-api --store team-context --json
```

### `openspec status`

显示 change 的产物完成状态。

```
openspec status [options]
```

**选项：**

| 选项 | 描述 |
|--------|-------------|
| `--change <id>` | change 名称（省略时会提示） |
| `--schema <name>` | schema 覆盖（从 change 的配置自动检测） |
| `--json` | 以 JSON 输出 |

**示例：**

```bash
# Interactive status check
openspec status

# Status for specific change
openspec status --change add-dark-mode

# JSON for agent use
openspec status --change add-dark-mode --json
```

**输出（文本）：**

```
Change: add-dark-mode
Schema: spec-driven
Progress: 2/4 artifacts complete

[x] proposal
[x] specs
[ ] design
[-] tasks (blocked by: design)
```

声明了 `skip_specs: true` 的 change 会将其 specs 阶段显示为 `[~] specs (skipped: change declares skip_specs)`，并将其排除在进度计数之外。

**输出（JSON）：**

```json
{
  "changeName": "add-dark-mode",
  "schemaName": "spec-driven",
  "isPlanningComplete": false,
  "isComplete": false,
  "applyRequires": ["tasks"],
  "artifacts": [
    {"id": "proposal", "outputPath": "proposal.md", "status": "done", "requires": []},
    {"id": "specs", "outputPath": "specs/**/*.md", "status": "done", "requires": ["proposal"]},
    {"id": "design", "outputPath": "design.md", "status": "ready", "requires": ["proposal"]},
    {"id": "tasks", "outputPath": "tasks.md", "status": "blocked", "requires": ["specs", "design"], "missingDeps": ["design"]}
  ]
}
```

`isPlanningComplete` 报告每个未跳过的规划产物是否存在；被跳过的产物视为已满足而无需创建。它不报告实现任务是否完成。`isComplete` 作为兼容性别名保留，值相同。

产物按依赖顺序列出 —— 依赖绝不会出现在需要它的东西之后 —— 同时变为就绪的产物（spec-driven 的 `specs` 和 `design` 都只需要 `proposal`）保持 schema 声明它们的顺序，而非字母顺序。因此第一个 `ready` 条目就是接下来要写的产物。

---

### `openspec instructions`

获取用于创建产物或应用任务的增强指令。AI agent 用它来理解接下来要创建什么。

```
openspec instructions [artifact] [options]
```

**参数：**

| 参数 | 必需 | 描述 |
|----------|----------|-------------|
| `artifact` | 否 | 产物 ID，或工作流输入界面：`apply` 或 `archive` |

**选项：**

| 选项 | 描述 |
|--------|-------------|
| `--change <id>` | change 名称（非交互模式下必需） |
| `--schema <name>` | schema 覆盖 |
| `--json` | 以 JSON 输出 |

**特殊情况：** 使用 `apply` 获取任务实现指令。使用 `archive` 为有效的 change 获取当前的只读归档输入（`context` 和 `operationGuidance`）；它不会归档或变更任何东西。

**示例：**

```bash
# Get instructions for next artifact
openspec instructions --change add-dark-mode

# Get specific artifact instructions
openspec instructions design --change add-dark-mode

# Get apply/implementation instructions
openspec instructions apply --change add-dark-mode

# Get current archive operation inputs without archiving
openspec instructions archive --change add-dark-mode --json

# JSON for agent consumption
openspec instructions design --change add-dark-mode --json
```

**输出包含：**

- 产物的模板内容
- 来自配置的项目上下文
- 来自依赖产物的内容
- 来自配置的按产物规则
- 用于 `apply`/`archive` 的当前项目上下文和匹配的操作指引

操作输入在每次调用时从已解析的仓库或选定的 store 读取。项目上下文是必需的提示级输入：agent 读取它并应用相关的项目事实、约定和约束。操作指引是可选的附加建议：agent 考虑每个条目，只遵循适用且与内置工作流兼容的条目。这两个字段都与显式用户选择、CLI 控制的状态、内置指令和产物规则保持分离。冲突的上下文会被报告；冲突或不适用的指引不会被遵循，并会解释原因。这些是生成 agent 的行为契约，而非可强制执行的 CLI 检查。`instructions archive` 仅返回选定的 change、可选输入和根目录元数据；它不包含静态归档工作流。

对于通过 `skip_specs: true` 跳过的产物，输出仅为警告（JSON 添加 `skipped`/`warning` 字段）—— 该产物不得被创建。

---

### `openspec templates`

显示 schema 中所有产物的已解析模板路径。

```
openspec templates [options]
```

**选项：**

| 选项 | 描述 |
|--------|-------------|
| `--schema <name>` | 要检查的 schema（默认：`spec-driven`） |
| `--json` | 以 JSON 输出 |

**示例：**

```bash
# Show template paths for default schema
openspec templates

# Show templates for custom schema
openspec templates --schema my-workflow

# JSON for programmatic use
openspec templates --json
```

**输出（文本）：**

```
Schema: spec-driven

Templates:
  proposal  → ~/.openspec/schemas/spec-driven/templates/proposal.md
  specs     → ~/.openspec/schemas/spec-driven/templates/specs.md
  design    → ~/.openspec/schemas/spec-driven/templates/design.md
  tasks     → ~/.openspec/schemas/spec-driven/templates/tasks.md
```

---

### `openspec schemas`

列出可用的工作流 schema 及其描述和产物流程。

```
openspec schemas [options]
```

**选项：**

| 选项 | 描述 |
|--------|-------------|
| `--json` | 以 JSON 输出 |
| `--store <id>` | 将已注册的 store 用作 OpenSpec 根目录 |

**示例：**

```bash
openspec schemas
```

**输出：**

```
Available schemas:

  spec-driven (package)
    The default spec-driven development workflow
    Flow: proposal → specs → design → tasks

  my-custom (project)
    Custom workflow for this project
    Flow: research → proposal → tasks
```

---

## Schema 命令

用于创建和管理自定义工作流 schema 的命令。

### `openspec schema init`

创建新的项目本地 schema。

```
openspec schema init <name> [options]
```

**参数：**

| 参数 | 必需 | 描述 |
|----------|----------|-------------|
| `name` | 是 | schema 名称（kebab-case） |

**选项：**

| 选项 | 描述 |
|--------|-------------|
| `--description <text>` | schema 描述 |
| `--artifacts <list>` | 逗号分隔的产物 ID（默认：`proposal,specs,design,tasks`） |
| `--default` | 设为项目默认 schema |
| `--no-default` | 不提示设为默认 |
| `--force` | 覆盖已有 schema |
| `--json` | 以 JSON 输出 |

**示例：**

```bash
# Interactive schema creation
openspec schema init research-first

# Non-interactive with specific artifacts
openspec schema init rapid \
  --description "Rapid iteration workflow" \
  --artifacts "proposal,tasks" \
  --default
```

**创建的内容：**

```
openspec/schemas/<name>/
├── schema.yaml           # Schema definition
└── templates/
    ├── proposal.md       # Template for each artifact
    ├── specs.md
    ├── design.md
    └── tasks.md
```

---

### `openspec schema fork`

将已有 schema 复制到你的项目以进行自定义。

```
openspec schema fork <source> [name] [options]
```

**参数：**

| 参数 | 必需 | 描述 |
|----------|----------|-------------|
| `source` | 是 | 要复制的 schema |
| `name` | 否 | 新 schema 名称（默认：`<source>-custom`） |

**选项：**

| 选项 | 描述 |
|--------|-------------|
| `--force` | 覆盖已有目标 |
| `--json` | 以 JSON 输出 |

**示例：**

```bash
# Fork the built-in spec-driven schema
openspec schema fork spec-driven my-workflow
```

---

### `openspec schema validate`

校验 schema 的结构和模板。

```
openspec schema validate [name] [options]
```

**参数：**

| 参数 | 必需 | 描述 |
|----------|----------|-------------|
| `name` | 否 | 要校验的 schema（省略时校验所有） |

**选项：**

| 选项 | 描述 |
|--------|-------------|
| `--verbose` | 显示详细的校验步骤 |
| `--json` | 以 JSON 输出 |

**示例：**

```bash
# Validate a specific schema
openspec schema validate my-workflow

# Validate all schemas
openspec schema validate
```

---

### `openspec schema which`

显示 schema 从何处解析（用于调试优先级）。

```
openspec schema which [name] [options]
```

**参数：**

| 参数 | 必需 | 描述 |
|----------|----------|-------------|
| `name` | 否 | schema 名称 |

**选项：**

| 选项 | 描述 |
|--------|-------------|
| `--all` | 列出所有 schema 及其来源 |
| `--json` | 以 JSON 输出 |

**示例：**

```bash
# Check where a schema comes from
openspec schema which spec-driven
```

**输出：**

```
spec-driven resolves from: package
  Source: /usr/local/lib/node_modules/@fission-ai/openspec/schemas/spec-driven
```

**Schema 优先级：**

1. 项目：`openspec/schemas/<name>/`
2. 用户：`~/.local/share/openspec/schemas/<name>/`
3. 包：内置 schema

---

## 配置命令

### `openspec config`

查看和修改全局 OpenSpec 配置。

```
openspec config <subcommand> [options]
```

**子命令：**

| 子命令 | 描述 |
|------------|-------------|
| `path` | 显示配置文件位置 |
| `list` | 显示所有当前设置 |
| `get <key>` | 获取特定值 |
| `set <key> <value>` | 设置值 |
| `unset <key>` | 移除键 |
| `reset` | 重置为默认值 |
| `edit` | 在 `$EDITOR` 中打开 |
| `profile [name]` | 交互式或按名称配置工作流 profile |

**示例：**

```bash
# Show config file path
openspec config path

# List all settings
openspec config list

# Get a specific value
openspec config get telemetry.enabled

# Set a value (disable anonymous usage telemetry)
openspec config set telemetry.enabled false

# Set a string value explicitly
openspec config set user.name "My Name" --string

# Remove a custom setting
openspec config unset user.name

# Set a machine-level default store (fallback root when no --store,
# local root, or project store: pointer resolves)
openspec config set defaultStore team-plans

# Reset all configuration
openspec config reset --all --yes

# Edit config in your editor
openspec config edit

# Configure profile with action-based wizard
openspec config profile

# Shortcut: switch workflows to core (keeps delivery mode)
openspec config profile core
```

**遥测退出：** 未设置时 `telemetry.enabled` 默认为开启（退出模型）。将其设为 `false` 可禁用匿名使用统计和 `openspec update` 版本检查。环境变量优先于配置：`OPENSPEC_TELEMETRY=0`、`DO_NOT_TRACK=1` 以及真值的 `CI` 值（例如 `true`/`1`/`yes`）无论配置值如何都会禁用遥测。

`openspec config profile` 以当前状态摘要开始，然后让你选择：
- 更改交付方式 + 工作流
- 仅更改交付方式
- 仅更改工作流
- 保留当前设置（退出）

如果保留当前设置，不会写入任何更改，也不会显示更新提示。
如果没有配置更改但当前项目文件与你的全局 profile/交付方式不同步，OpenSpec 会显示警告并建议运行 `openspec update`。
按 `Ctrl+C` 也会干净地取消流程（无堆栈跟踪）并以代码 `130` 退出。
在工作流清单中，`[x]` 表示该工作流在全局配置中被选中。要将这些选择应用到项目文件，请运行 `openspec update`（或在项目内被提示时选择 `Apply changes to this project now?`）。

**交互式示例：**

```bash
# Delivery-only update
openspec config profile
# choose: Change delivery only
# choose delivery: Skills only

# Workflows-only update
openspec config profile
# choose: Change workflows only
# toggle workflows in the checklist, then confirm
```

---

## 实用工具命令

### `openspec feedback`

提交关于 OpenSpec 的反馈。创建一个 GitHub issue。

```
openspec feedback <message> [options]
```

**参数：**

| 参数 | 必需 | 描述 |
|----------|----------|-------------|
| `message` | 是 | 反馈摘要；长文本在 issue 标题中会被缩短，并在正文中保留 |

**选项：**

| 选项 | 描述 |
|--------|-------------|
| `--body <text>` | 在摘要之后包含的额外细节 |

**要求：** 必须安装并认证 GitHub CLI（`gh`）。

**示例：**

```bash
openspec feedback "Add support for custom artifact types" \
  --body "I'd like to define my own artifact types beyond the built-in ones."
```

---

### `openspec completion`

管理 OpenSpec CLI 的 shell 补全。

```
openspec completion <subcommand> [shell]
```

**子命令：**

| 子命令 | 描述 |
|------------|-------------|
| `generate [shell]` | 将补全脚本输出到 stdout |
| `install [shell]` | 为你的 shell 安装补全 |
| `uninstall [shell]` | 移除已安装的补全 |

**支持的 shell：** `bash`, `zsh`, `fish`, `powershell`

**示例：**

```bash
# Install completions (auto-detects shell)
openspec completion install

# Install for specific shell
openspec completion install zsh

# Generate script for manual installation (bash)
openspec completion generate bash > ~/.bash_completion.d/openspec

# Uninstall
openspec completion uninstall
```

**Windows（PowerShell）：** 为当前 PowerShell 主机安装补全：

```powershell
$env:PROFILE = $PROFILE
openspec completion install powershell
. $PROFILE
```

`$env:PROFILE` 告诉 OpenSpec 在此会话中配置哪个 profile。安装程序会创建缺失的 profile 目录，并添加一个加载 `OpenSpecCompletion.ps1` 的托管块。重新加载 profile 会立即启用补全。

要从当前主机卸载，请运行：

```powershell
$env:PROFILE = $PROFILE
openspec completion uninstall powershell
```

卸载后重启 PowerShell 以从当前会话清除补全。

补全是可选的。CLI 会在你首次在交互式终端中运行命令时在 stderr 上提及一次，之后不再提及 —— 如果你已经安装了补全，它也会保持安静。设置 `OPENSPEC_NO_COMPLETIONS=1` 可完全抑制该提示。

---

## 退出码

| 代码 | 含义 |
|------|---------|
| `0` | 成功 |
| `1` | 错误（校验失败、文件缺失等） |

---

## 环境变量

| 变量 | 描述 |
|----------|-------------|
| `OPENSPEC_TELEMETRY` | 设为 `0` 以禁用遥测和 `openspec update` 版本检查（覆盖全局配置中的 `telemetry.enabled`） |
| `DO_NOT_TRACK` | 设为 `1` 以禁用遥测和 `openspec update` 版本检查（标准 DNT 信号；覆盖配置） |
| `OPENSPEC_CONCURRENCY` | 批量校验的默认并发数（默认：6） |
| `EDITOR` 或 `VISUAL` | 用于 `openspec config edit` 的编辑器 |
| `NO_COLOR` | 设置时禁用彩色输出 |
| `OPENSPEC_NO_ANIMATION` | 设置时禁用 `openspec init` 欢迎动画 |
| `OPENSPEC_NO_COMPLETIONS` | 设为 `1` 以抑制关于 shell 补全的一次性提示 |
| `OPENSPEC_NO_UPDATE_CHECK` | 设置时禁用 `openspec update` 对更新已发布 CLI 的检查（任意值，包括空值）。当设置了 `CI`（除非为 `false`/`0`/`no`/`off`）或 `NODE_ENV=test` 时也会跳过 |
| `npm_config_registry` | `openspec update` 版本检查询问的 registry。必须是 `http(s)` URL，否则回退到 `https://registry.npmjs.org`。不读取 `.npmrc` 文件 |

---

## 相关文档

- [命令](commands.md) - AI 斜杠命令（`/opsx:propose`、`/opsx:apply` 等）
- [工作流](workflows.md) - 常见模式以及何时使用每条命令
- [自定义](customization.md) - 创建自定义 schema 和模板
- [入门](getting-started.md) - 首次设置指南
