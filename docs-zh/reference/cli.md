# CLI

> `openspec` 终端命令。

<!-- 安装、更新和卸载 CLI 本身见 installation.md。 -->

## 命令

**设置**

| 命令 | 作用 |
|---|---|
| [`openspec init`](#openspec-init) | 在项目中初始化 OpenSpec。 |
| [`openspec update`](#openspec-update) | 更新 OpenSpec 已安装的指令文件。 |
| [`openspec config`](#openspec-config) | 查看和更改全局配置。 |

**变更和规范**

| 命令 | 作用 |
|---|---|
| [`openspec list`](#openspec-list) | 列出变更，或用 `--specs` 列出规范。 |
| [`openspec show`](#openspec-show) | 以 markdown 或 JSON 打印变更或规范。 |
| [`openspec view`](#openspec-view) | 一屏仪表板，展示规范和变更。 |
| [`openspec validate`](#openspec-validate) | 检查变更和规范的结构问题。 |
| [`openspec archive`](#openspec-archive) | 把已完成的变更移到归档并更新主规范。 |

**工作流和模式**

你的智能体在工作流中运行其中大部分命令。

| 命令 | 作用 |
|---|---|
| [`openspec new`](#openspec-new) | 创建新的变更目录。 |
| [`openspec status`](#openspec-status) | 一个或每个活跃变更的产物完成状态。 |
| [`openspec instructions`](#openspec-instructions) | 创建产物或变更、应用或归档的指令。 |
| [`openspec lifecycle`](#openspec-lifecycle) | 列出每个钩子配置的生命周期动作。 |
| [`openspec templates`](#openspec-templates) | 模式产物的已解析模板路径。 |
| [`openspec schemas`](#openspec-schemas) | 列出可用的工作流模式。 |
| [`openspec schema`](#openspec-schema) | 检查、派生或创建模式（实验性）。 |
| [`openspec preset`](#openspec-preset) | 把预设链接到项目。 |

**多仓库（beta）**

| 命令 | 作用 |
|---|---|
| [`openspec store`](#openspec-store) | 创建和管理存储：在你机器上注册的独立 OpenSpec 仓库。 |
| [`openspec doctor`](#openspec-doctor) | 报告已解析 OpenSpec 根目录的关系健康状况。 |
| [`openspec context`](#openspec-context) | 打印已解析 OpenSpec 根目录的工作上下文。 |
| [`openspec workset`](#openspec-workset) | 组合、保留和打开个人工作视图。 |

**实用工具**

| 命令 | 作用 |
|---|---|
| [`openspec version`](#openspec-version) | 报告已安装的版本，并可选检查更新。 |
| [`openspec install`](#openspec-install) | 安装独立的 `openspec`，无需 Node.js 即可运行。 |
| [`openspec feedback`](#openspec-feedback) | 提交关于 OpenSpec 的反馈。 |
| [`openspec completion`](#openspec-completion) | 安装或生成 shell 补全。 |

**已弃用**

| 命令 | 作用 |
|---|---|
| [`openspec change`](#openspec-change) | 变更的 show、list 和 validate 的名词形式。CLI 会警告并指向动词优先的命令。 |
| [`openspec spec`](#openspec-spec) | 规范的 show、list 和 validate 的名词形式，同样的警告。 |

每个命令都接受 `-h, --help`。裸 `openspec` 命令还接受：

- `-V, --version`：打印 CLI 版本。
- `--no-color`：禁用彩色输出。

## openspec init

在项目中初始化 OpenSpec。

```bash
openspec init                        # current directory, interactive tool picker
openspec init --tools claude,cursor  # set up specific tools, no prompts
openspec init --tools none           # openspec/ structure only, no tool files
```

没有 `--tools` 时，init 在交互式终端中提示你选择工具。在终端之外，它设置它在项目中检测到的工具。没有检测到任何工具时，它以 1 退出并列出有效 id，除非已安装[全局技能](../start/setup.md#install-the-skills-once-for-every-project)：此时项目使用那些技能。

**store-only 仓库**

当 `openspec/config.yaml` 包含 `store:` 行且仓库没有本地规范或变更时，从仓库根目录运行 init：

```bash
# install Claude Code integration files in the code repo
openspec init --scope project --tools claude
```

- **集成文件**：写在代码仓库中。
- **`openspec/config.yaml`**：逐字节保留。
- **`openspec/specs/` 和 `openspec/changes/`**：不会在代码仓库中创建。

从子目录运行 init 会以 1 退出并提示你从仓库根目录运行。`--language` 也会以 1 退出，因为语言属于外部存储的配置。请在存储根目录运行 init 或直接编辑该配置。

**参数**

| 参数 | 是什么 |
|---|---|
| `path` | 要初始化的项目目录。默认：当前目录。不存在时创建。 |

**选项**

| 标志 | 作用 |
|---|---|
| `--tools <tools>` | 逗号分隔的[工具 id](supported-tools.md)、`all` 或 `none`。跳过提示。没有 `--force` 时，如果会丢弃全局技能编辑，init 以 1 退出。 |
| `--language <language>` | 向新项目配置添加语言指令。当仓库的 `store:` 行指向外部存储时被拒绝。 |
| `--force` | 清理旧文件并丢弃受影响的全局技能编辑，不询问。 |
| `--profile <profile>` | 为本次运行覆盖全局配置档：`core`（标准工作流集）或 `custom`（保存在全局配置中的工作流）。 |
| `--no-animation` | 显示静态欢迎屏幕而不是动画。 |
| `--copilot-cloud`、`--no-copilot-cloud` | 写入或不写入 GitHub 托管 Copilot 智能体所需的文件。它们需要项目中的技能。见 [GitHub Copilot](supported-tools.md#github-copilot)。 |
| `--scope <scope>` | 为此机器安装技能（`global`）或随仓库提交它们（`project`）。 |

已有自己技能的现有项目会保留它们，除非你指定 `--scope global`。

切换到全局技能时，OpenSpec 先安装它们，再移除你项目中的副本。

对于新项目，OpenSpec 按此顺序选择安装技能的位置。

1. `--scope`
2. `OPENSPEC_SKILLS_SCOPE`
3. 机器的 `skillsScope` 设置

默认情况下，技能全局安装，除非你的工具需要项目技能或你启用了托管 Copilot。

**输出**

技能在项目中（`--scope project`）时，OpenSpec 只写入一次，到 `.agents/skills/`。需要它们的工具在自己的文件夹中获得链接。Windows 使用副本。

```
▌ OpenSpec structure created
✔ Setup complete for Claude Code

OpenSpec Setup Complete

Created: Claude Code
7 skills in .agents/skills/ (also in .claude/skills/)
Config: openspec/config.yaml (schema: spec-driven)

Getting started:
  Start your first change: /openspec-propose "your idea"
```

技能在此机器上时，摘要行读作 `7 skills in ~/.agents/skills/ for every project on this machine`，项目只保留 `openspec/`。

`--tools none` 只创建 `openspec/` 文件夹，不设置任何工具。在已初始化的项目上，init 原地重写已安装的文件，摘要读作 `Refreshed: Claude Code`，配置为 `Config: openspec/config.yaml (exists)`。

**退出码**

- `0`：设置完成。
- `1`：无效的 `--tools`、`--profile` 或 `--scope` 值（或 `OPENSPEC_SKILLS_SCOPE`），非交互运行未检测到工具且没有 `--tools`，全局安装失败或所选工具都无法使用，或无效的 store-only 调用。

## openspec update

更新 OpenSpec 已安装的指令文件。

```bash
openspec update             # refresh tools whose files are older than the CLI
openspec update --force     # rewrite files even when they're current
openspec update --dry-run   # list what an update would change, and change nothing
```

**哪些技能会被更新**

update 安装与当前 CLI 版本匹配的技能。

| 你的技能安装在哪里 | 在哪里运行 `openspec update` |
|---|---|
| 在你的项目中 | 在该项目中 |
| 全局 | 在项目外，或在使用全局技能的项目中 |

更新项目技能不会改变全局技能，除非你选择切换。

**切换到全局技能**

使用此命令[把现有项目移到全局技能](../help/upgrade-to-2-1.md#switch-to-global)，即使已保存项目偏好。

```bash
openspec init --scope global
```

如果你的项目有自己的技能且你尚未保存偏好，`openspec update` 也会在终端中提供此选择。按回车把技能保留在项目中。自动化更新把技能留在原处。

**已编辑的全局技能**

OpenSpec 在替换或删除你编辑过的全局技能文件或它无法验证的文件之前会询问。

拒绝会使你的全局和项目技能都保持不变。使用 `--force` 丢弃这些编辑而不询问，包括在脚本中。

**参数**

| 参数 | 是什么 |
|---|---|
| `path` | 要更新的项目目录。默认：当前目录。 |

**选项**

| 标志 | 作用 |
|---|---|
| `--force` | 即使技能已是最新也重写它们。丢弃受影响的全局编辑而不切换范围。 |
| `--dry-run` | 显示会改变什么，不写文件也不提问。跳过 CLI 升级检查。 |
| `--json` | 以 JSON 打印 dry-run 结果。需要 `--dry-run`。 |

设置 `OPENSPEC_NO_UPDATE_CHECK=1` 以跳过 CLI 升级提示。

**预览更新**

查看 OpenSpec 会添加、更新或删除哪些文件。

```bash
openspec update --dry-run
```

```
2 file(s) would change:
  update  .agents/skills/openspec-propose/SKILL.md  (openspec)
  add     ~/.config/openspec/config.json  (openspec)
```

预览还会显示如果你选择切换可能改变的全局技能。使用 `--dry-run --force` 预览强制更新。

**JSON 输出**

`--dry-run --json` 把计划打印为一个 JSON 文档。

```json
{
  "changes": [
    { "path": ".agents/skills/openspec-propose/SKILL.md", "action": "update", "tool": "openspec" },
    { "path": "~/.config/openspec/config.json", "action": "add", "tool": "openspec" }
  ],
  "notes": [],
  "failures": [],
  "asks": false
}
```

| 字段 | 包含什么 |
|---|---|
| `changes[].path` | 项目相对路径。项目外的文件（如全局配置）使用 `~/...` 或主目录外的绝对路径。 |
| `changes[].action` | `add`、`update` 或 `delete`。新字节与旧字节相同的文件不列出。 |
| `changes[].tool` | 文件所属的已配置工具，例如 `claude`。不属于任何单一工具的文件为 `openspec`：`.agents/skills/` 中的共享技能、全局配置和旧产物清理。 |
| `globalSkills` | 仅当全局技能可能改变时出现。见下面的示例。 |
| `notes[]` | 提示和警告的 `{ code, message }`。普通刷新时为空。 |
| `failures[]` | OpenSpec 在写入前能检测到的每个问题的 `{ tool, error }`。其他工具仍会被计划。 |
| `asks` | 交互式更新是否会提示用户。使用 `--force` 时始终为 `false`。不包括 CLI 升级提示。 |

即使 `asks` 为 `false`，也要检查退出码和 `failures`。

**全局技能变更**

计划的这一部分显示可能替换已编辑全局技能的更新。

```json
{
  "globalSkills": {
    "write": "possible",
    "changes": [
      {
        "path": "~/.agents/skills/openspec-propose/SKILL.md",
        "action": "update",
        "edit": "edited"
      }
    ]
  }
}
```

| `globalSkills` 中的字段 | 包含什么 |
|---|---|
| `write` | 全局变更会自动发生还是需要选择。 |
| `changes[]` | 每个受影响文件的 `path`、`action` 和 `edit` 状态。 |
| `toolSelectionPending` | 当你尚未选择工具时为 `true`。只显示共享技能文件。 |

| `write` | 含义 |
|---|---|
| `definite` | OpenSpec 计划自动进行这些变更。 |
| `possible` | 变更取决于你对提示的回答。 |

| `edit` | 含义 |
|---|---|
| `clean` | 未检测到编辑，或文件是新的。 |
| `edited` | 文件与已知的已安装版本不同。 |
| `unknown` | OpenSpec 无法验证文件是否被编辑。 |

使用 `--force` 时，`edited` 和 `unknown` 文件都可以出现在 `definite` 更新中。

**错误**

规划前的失败仍打印一个 JSON 文档，包含空计划和 `status` 数组，其中有 `severity`、`code`（`update_error`）和 `message`。退出码为 1。

**输出**

当每个工具的文件都与 CLI 版本匹配时：

```
✓ All 1 tool(s) up to date (v1.7.0)
  Tools: claude

Use --force to refresh files anyway.
```

当工具的文件来自较旧的 CLI 时（或使用 `--force`，此时改为打印 `Force updating 1 tool(s): claude`）：

```
Updating 1 tool(s): claude (1.6.0 → 1.7.0)

✔ Updated Claude Code

✓ Updated: Claude Code (v1.7.0)
Tools: Claude Code
```

触及基于 IDE 的工具（如 Cursor 或 Kiro）的更新以 `Restart your IDE to refresh skills.` 结束。

没有 `openspec/` 目录或全局安装时，update 失败。

```
✖ Error: No OpenSpec directory found. Run 'openspec init' first.
```

**退出码**

| 退出码 | 含义 |
|---|---|
| `0` | 更新完成、无需更新，或已生成 dry-run 计划。 |
| `1` | 更新失败或无法生成 dry-run 计划。 |

如果你拒绝必需的替换或 OpenSpec 无法提示批准，更新以 `1` 退出。

dry run 可以以 `0` 退出，同时仍在 `failures` 中报告问题。

## openspec config

查看和更改全局配置。

```bash
openspec config list                  # see current settings
openspec config set profile core      # change one value
openspec config profile               # interactive workflow picker
```

| 子命令 | 作用 |
|---|---|
| `path` | 打印配置文件位置。 |
| `list` | 显示所有当前设置。 |
| `get <key>` | 打印一个值，原始且可脚本化。 |
| `set <key> <value>` | 设置一个值，强制转换其类型。 |
| `unset <key>` | 移除一个键，使其默认值生效。 |
| `reset` | 把所有配置重置为默认值。 |
| `edit` | 在 `$EDITOR` 中打开配置文件。 |
| `profile [name]` | 配置安装哪些工作流。 |

配置是机器全局的，以 JSON 存储在 `config path` 指向的位置：设置了 `$XDG_CONFIG_HOME` 时为 `$XDG_CONFIG_HOME/openspec/config.json`，否则为 `~/.config/openspec/config.json`（macOS、Linux）或 `%APPDATA%\openspec\config.json`（Windows）。每个子命令都接受 `--scope <scope>`，但目前只有 `global` 有效。任何其他范围以 1 退出并报 `Error: Project-local config is not yet implemented`。

### openspec config path

```bash
openspec config path
```

```
/Users/you/.config/openspec/config.json
```

### openspec config list

```bash
openspec config list          # readable settings plus profile summary
openspec config list --json   # raw config as JSON
```

**选项**

| 标志 | 作用 |
|---|---|
| `--json` | 以 JSON 打印配置对象。 |

**输出**

每个设置，然后是配置档摘要。它把配置档标记为显式或默认，并把 `delivery` 标记为已退役：

```
featureFlags: {}
profile: core
delivery: skills

Profile settings:
  profile: core (default)
  delivery: skills (retired in 2.0, ignored)
  workflows: propose, explore, apply, update, sync, archive (from core profile)
```

### openspec config get

```bash
openspec config get profile
```

**参数**

| 参数 | 是什么 |
|---|---|
| `key` | 要读取的键。点号可到达嵌套值（`featureFlags.workspaces`）。 |

**输出**

裸值，可直接用于脚本。对象打印为紧凑 JSON：

```
core
```

**退出码**

- `0`：已打印值。
- `1`：键没有值，且不打印任何内容。

### openspec config set

```bash
openspec config set profile core
openspec config set featureFlags.workspaces true
```

**参数**

| 参数 | 是什么 |
|---|---|
| `key` | 要写入的键，嵌套值用点号。 |
| `value` | 新值。`true`/`false` 变为布尔值，数字字符串变为数字。 |

**选项**

| 标志 | 作用 |
|---|---|
| `--string` | 把值存储为字符串，跳过类型强制转换。 |
| `--allow-unknown` | 允许模式不知道的键。 |

**输出**

```
Set featureFlags.workspaces = true
```

`delivery` 仍被接受，因此旧脚本继续工作，但它不再改变任何东西（[升级到 2.0](../help/upgrade-to-2.md)）：

```
Set delivery = "skills"
Note: delivery no longer changes anything; OpenSpec 2.0 installs skills only.
```

未知键和无效值在保存任何内容之前以 1 失败：

```
Error: Invalid configuration key "bogus.key". Unknown top-level key "bogus".
Use "openspec config list" to see available keys.
Pass --allow-unknown to bypass this check.
```

```
Error: Invalid configuration - profile: Invalid option: expected one of "core"|"custom"
```

如果配置文件存在但不持有 JSON 对象——无论是因为它根本不是有效 JSON，还是因为其根是 `null` 或数组之类的东西——`config set`、`config unset` 和 `config profile` 以 1 退出并保持文件不变。用 `openspec config edit` 修复它，或用 `openspec config reset --all` 替换它：

```
Error: /home/you/.config/openspec/config.json could not be parsed, so it was left unchanged.
Fix it with "openspec config edit", or reset it with "openspec config reset --all".
```

在修复之前，遥测和 `openspec update` 中的后台更新检查保持关闭。显式的 `openspec version --check` 仍会运行。

### openspec config unset

```bash
openspec config unset profile
```

移除该键，使默认值再次生效。有内置默认值的键始终算作已设置，因此即使你从未设置它们，这也会报告成功：

```
Unset profile (reverted to default)
```

完全没有值的键打印 `Key "featureFlags.nothere" was not set`。两种情况都以 0 退出。无法解析的配置文件改为以 1 退出，与 `config set` 相同。

### openspec config reset

```bash
openspec config reset --all      # asks for confirmation
openspec config reset --all -y   # no prompt
```

**选项**

| 标志 | 作用 |
|---|---|
| `--all` | 必需。重置一切。 |
| `-y, --yes` | 跳过确认提示。 |

**输出**

```
Configuration reset to defaults
```

没有 `--all` 时它以 1 退出并打印用法行。

**退出码**

- `0`：重置完成，或你在提示处回答否。
- `1`：缺少 `--all`。
- `130`：提示被 Ctrl-C 取消。

### openspec config edit

```bash
openspec config edit
```

在 `$EDITOR`（回退到 `$VISUAL`）中打开配置文件，缺失时先用默认值创建它。编辑器关闭后，文件会被校验。无效 JSON 或无效配置以 1 退出。

编辑器值可以携带参数和带引号的路径，例如 `code --wait` 或 `"/Applications/Sublime Text.app/Contents/SharedSupport/bin/subl" -w`。它不经过 shell 直接按词拆分，因此 `$VAR`、`~` 和 `;` 按字面传递。无法启动或以非零退出的编辑器会打印一行错误并以 1 退出。

没有配置编辑器时它以 1 退出：

```
Error: No editor configured
Set the EDITOR or VISUAL environment variable to your preferred editor
Example: export EDITOR=vim
```

### openspec config profile

```bash
openspec config profile        # interactive picker (needs a terminal)
openspec config profile core   # apply the core profile directly
```

**参数**

| 参数 | 是什么 |
|---|---|
| `name` | 可选的配置档名称。只有 `core` 存在。它选择核心工作流。 |

没有名称时，交互式选择器显示你当前的工作流，让你更改它们（复选框列表），打印差异，并在 OpenSpec 项目内提供为你运行 `openspec update` 的选项。在终端之外它以 1 退出：

```
Interactive mode required. Use `openspec config profile core` or set config via environment/flags.
```

**输出**

更改的配置在项目更新之前不会到达项目：

```
Config updated. Run `openspec update` in your projects to apply.
```

**退出码**

- `0`：配置档已保存，或你保留了当前设置。
- `1`：未知配置档、没有终端，或提供的 `openspec update` 失败。
- `130`：选择器被 Ctrl-C 取消。

## openspec list

列出变更，或用 `--specs` 列出规范。

```bash
openspec list                    # active changes, most recently modified first
openspec list --archived         # archived changes
openspec list --all              # active and archived changes
openspec list --specs            # specs with requirement counts
openspec list --json             # machine-readable, includes the resolved root
```

行来自已解析根目录下的 `openspec/changes/` 和 `openspec/specs/`。默认的变更列表跳过 `openspec/changes/archive/`。

**选项**

| 标志 | 作用 |
|---|---|
| `--specs` | 列出规范而不是变更。 |
| `--changes` | 列出变更。这是默认值。 |
| `--archived` | 只列出已归档的变更。不能与 `--specs` 组合。 |
| `--all` | 列出活跃和已归档的变更。不能与 `--specs` 组合。优先于 `--archived`。 |
| `--sort <order>` | `recent`（最后修改优先）或 `name`。默认：`recent`。规范始终按名称排序。 |
| `--json` | 打印 JSON 而不是表格。 |
| `--store <id>` | 使用已注册的存储作为 OpenSpec 根目录，而不是当前项目。 |

**输出**

每个变更一行：名称、任务状态、最后修改时间。状态列读作 `No tasks`、`2/5 tasks` 或 `✓ Complete`。

```
Changes:
  add-rate-limit     No tasks      just now
```

`--all` 把活跃和已归档的变更分组在单独的标题下。每组使用选定的排序顺序：

```
Changes:
  add-rate-limit     No tasks      just now

Archived Changes:
  2026-08-10-add-login     ✓ Complete    2d ago
```

```
Specs:
  api     requirements 1
```

`--json` 添加任务计数和 `status`，值为 `no-tasks`、`in-progress` 或 `complete`：

```json
{
  "changes": [
    {
      "name": "add-rate-limit",
      "completedTasks": 0,
      "totalTasks": 0,
      "lastModified": "2026-08-11T13:44:40.171Z",
      "status": "no-tasks"
    }
  ],
  "root": {
    "path": "/Users/you/projects/my-app",
    "source": "nearest"
  }
}
```

使用 `--archived` 或 `--all` 时，每个变更对象都包含一个 `archived` 布尔值。合并后的数组使用选定的排序顺序。已归档的变更在其跟踪的任务文件有未勾选任务时仍可能有 `in-progress` 状态。没有这两个标志时，JSON 形状保持不变。

空列表打印 `No active changes found.`、`No archived changes found.`、`No changes found.` 或 `No specs found.`，仍以 0 退出。

变更直接位于 `openspec/changes/` 下的目录。与规范不同，变更不能嵌套在命名空间文件夹中。像 `changes/mobile/` 这样只包裹一个变更（`changes/mobile/refresh-token/`）的文件夹会以状态 `not a change` 列出，随后是命名嵌套目录的警告。`--json` 用 `nested` 数组标记该条目，并添加顶层 `warnings` 数组。`show`、`status`、`validate` 和 `archive` 以相同消息拒绝该文件夹。要修复它，把变更上移并把命名空间并入其名称：

```bash
mv openspec/changes/mobile/refresh-token openspec/changes/mobile-refresh-token
rmdir openspec/changes/mobile
```

**退出码**

- `0`：列表已打印，即使为空。
- `1`：未找到 OpenSpec 根目录（在项目外且没有 `--store`）。

## openspec show

以 markdown 或 JSON 打印变更或规范。

```bash
openspec show add-rate-limit              # change: prints proposal.md
openspec show add-rate-limit --diff       # change: append requirement diffs
openspec show api                         # spec: prints spec.md
openspec show api --json --no-scenarios   # spec JSON without scenario text
```

没有名称时，show 询问是变更还是规范，然后列出条目供选择。在交互式终端之外，它以 1 退出并打印直接形式。

**参数**

| 参数 | 是什么 |
|---|---|
| `item-name` | 要显示的变更或规范，按文件夹名（`add-rate-limit`、`api`）。 |

**选项**

| 标志 | 作用 |
|---|---|
| `--json` | 打印结构化 JSON 而不是原始 markdown。 |
| `--type <change\|spec>` | 当变更和规范同名时选择类型。 |
| `--no-interactive` | 从不提示：缺少名称变为错误。 |
| `--deltas-only` | JSON，变更：把输出限制为增量。变更 JSON 本来就是仅增量，因此输出与普通 `--json` 相同。 |
| `--requirements-only` | `--deltas-only` 的已弃用别名。在 stderr 上警告。 |
| `--diff` | 变更：追加每个需求的增量差异。对规范忽略并警告。 |
| `--requirements` | JSON，规范：保留需求文本，清空 `scenarios` 数组。 |
| `--no-scenarios` | JSON，规范：与 `--requirements` 相同的输出。 |
| `-r, --requirement <id>` | JSON，规范：按从 1 开始的位置输出一个需求。不能与 `--requirements` 组合。 |
| `--store <id>` | 使用已注册的存储作为 OpenSpec 根目录，而不是当前项目。 |

不适用于已解析类型的标志被忽略，并在 stderr 上警告。

**输出**

文本模式是原始透传：变更打印其 `proposal.md`，规范打印其 `spec.md`。

```
# Add rate limiting

## Why
Unauthenticated clients can exhaust the API.

## What Changes
- Add per-client rate limiting to the public API.
```

对于变更，`--diff` 先打印提案，然后是 `Specifications Changed (diffs)` 部分。ADDED 需求包含其完整文本。REMOVED 需求保留编写的 Reason 和 Migration。RENAMED 需求显示 FROM 和 TO。MODIFIED 需求显示与匹配的主需求的统一差异。

如果 MODIFIED 标题仅在折叠大小写或空白后才匹配，输出包含差异和一条警告，说明归档匹配是精确的。如果主规范或需求缺失，输出警告并打印完整增量块。没有文本差异的 MODIFIED 块打印 `(no textual changes)`。

带 `--json` 的变更是增量形状：

```json
{
  "id": "add-rate-limit",
  "title": "Add rate limiting",
  "deltaCount": 1,
  "deltas": [
    {
      "spec": "api",
      "operation": "ADDED",
      "description": "Add requirement: The API SHALL limit each client to 100 requests per minute.",
      "requirement": {
        "name": "Rate limit",
        "text": "The API SHALL limit each client to 100 requests per minute.",
        "scenarios": [
          {
            "name": "Client exceeds the limit",
            "rawText": "- **WHEN** a client sends its 101st request within a minute\n- **THEN** the API responds 429"
          }
        ]
      },
      ...
    }
  ],
  "root": {
    "path": "/Users/you/projects/my-app",
    "source": "nearest"
  }
}
```

每个需求携带其 `name`，即 `Requirement:` 之后的标题文本。这是归档匹配 MODIFIED、REMOVED 和 RENAMED 条目时使用的名称。每个场景携带其 `name`，即 `Scenario:` 之后的标题文本。任一标题末尾的 `#` 串不属于名称。

`--json --diff` 保持此顶层形状。MODIFIED 增量获得 `diff` 字符串、`warning` 字符串或两者。其他操作不变。空的 `diff` 字符串表示主块和增量块在文本上相同。

带 `--json` 的规范列出其需求及场景。需求和场景携带与变更 JSON 相同的 `name` 字段：

```json
{
  "id": "api",
  "title": "api",
  "overview": "Public HTTP API behavior.",
  "requirementCount": 1,
  "requirements": [
    {
      "name": "Health endpoint",
      "text": "The API SHALL expose a health endpoint.",
      "scenarios": [
        {
          "name": "Health check succeeds",
          "rawText": "- **WHEN** a client requests GET /health\n- **THEN** the API responds 200"
        }
      ]
    }
  ],
  "metadata": {
    "version": "1.0.0",
    "format": "openspec"
  },
  "root": {
    "path": "/Users/you/projects/my-app",
    "source": "nearest"
  }
}
```

未知名称会建议近似匹配：`Unknown item 'does-not-exist'. Did you mean: add-rate-limit, api?`。同时匹配变更和规范的名称会报错并要求 `--type`。

**退出码**

- `0`：条目已打印。
- `1`：名称未知或有歧义、在终端外没有名称、`-r` 索引越界、`--requirements` 与 `-r` 组合，或 `--diff` 无法读取增量或主规范。

## openspec view

打印规范和变更的一屏仪表板。

```bash
openspec view   # project summary in one screen
```

view 打印一次仪表板然后退出。它不读取按键。变更按任务进度分组：Draft（尚无任务）、Active（任务进行中，带进度条和百分比）、Completed（每个任务都已勾选）。规范列出需求计数，最大的在前。

**选项**

| 标志 | 作用 |
|---|---|
| `--store <id>` | 使用已注册的存储作为 OpenSpec 根目录，而不是当前项目。 |

**输出**

```
OpenSpec Dashboard

════════════════════════════════════════════════════════════
Summary:
  ● Specifications: 1 specs, 1 requirements
  ● Draft Changes: 1
  ● Active Changes: 0 in progress
  ● Completed Changes: 0

Draft Changes
────────────────────────────────────────────────────────────
  ○ add-rate-limit

Specifications
────────────────────────────────────────────────────────────
  ▪ api                            1 requirement

════════════════════════════════════════════════════════════

Use openspec list --changes or openspec list --specs for detailed views
```

当任何变更的任务进行中时，会出现 `Task Progress` 摘要行。

每个活跃变更还在其任务进度条下方显示其模式和产物状态：

```text
    └─ [spec-driven] proposal✓ specs→ design→ tasks✓
```

| 标记 | 产物状态 |
|---|---|
| `✓` | 其输出存在。已存在的 tasks 产物即使清单未完成也算完成。 |
| `→` | 可以创建。 |
| 无标记 | 被缺失的依赖阻塞。 |
| `(skipped)` | 变更跳过它。 |

如果工作流无法加载，view 打印警告并保持该变更的任务进度可见。运行 `openspec status --change <name>` 单独检查工作流。在 `openspec view --store <id>` 之后，把相同的 `--store <id>` 传给 status。

**退出码**

- `0`：仪表板已打印。
- `1`：未找到 OpenSpec 根目录（在项目外且没有 `--store`）。

## openspec validate

检查变更和规范的结构问题。

```bash
openspec validate add-rate-limit   # one change or spec, by name
openspec validate --all            # every change and spec
```

没有名称也没有批量标志时，validate 提示你选择条目。在交互式终端之外，它以 1 退出并打印批量标志。

**参数**

| 参数 | 是什么 |
|---|---|
| `item-name` | 要校验的变更或规范，按文件夹名（`add-rate-limit`、`api`）。 |

**选项**

| 标志 | 作用 |
|---|---|
| `--all` | 校验每个变更和规范，以及 `openspec/config.yaml` 中的 `lifecycle:` 块（如果存在）。 |
| `--changes` | 校验每个变更。 |
| `--specs` | 校验每个规范。 |
| `--archived` | 检查已归档变更中的任务完成情况，不校验其已应用的规范增量。 |
| `--strict` | 把警告视为失败。 |
| `--type <change\|spec>` | 当变更和规范同名时选择类型。 |
| `--json` | 打印结构化报告而不是文本。 |
| `--report <mode>` | 批量输出：`full`（默认）或 `findings`。需要显式的批量范围。 |
| `--concurrency <n>` | 批量运行中的最大并行校验数。默认：`OPENSPEC_CONCURRENCY`，否则 6。 |
| `--no-interactive` | 从不提示：缺少或有歧义的名称变为错误。 |
| `--store <id>` | 使用已注册的存储作为 OpenSpec 根目录，而不是当前项目。 |

**输出**

批量运行每个条目打印一行状态，随后是任何发现，最后是总计：

```
✓ change/add-rate-limit
✓ spec/api
Totals: 2 passed, 0 failed (2 items)
```

使用 `--all` 且 config.yaml 中有 `lifecycle:` 块时，运行添加一个 `config/lifecycle` 条目。在 `--json` 中它有 `"id": "lifecycle"` 和 `"type": "config"`，且 `summary.byType` 增加一个 `config` 条目。失败的块列出每个问题并指向解释它的命令：

```
✓ change/add-rate-limit
✗ config/lifecycle
  ✗ [ERROR] lifecycle: lifecycle.triggers[1] sets 'policy', which is not supported yet. Remove it: triggers support 'mode' (suggest or auto) only.
Totals: 1 passed, 1 failed (2 items)
Details: openspec lifecycle actions
```

`--changes`、`--specs` 和单条目运行从不检查 `lifecycle:`。

**任务复选框发现**

进度只计数复选框，没有别的，因此写成普通项目符号的任务文件读作零任务：`openspec list` 和 `openspec status` 报告没有工作，`openspec archive` 没有可标记为未完成的内容。validate 在每个列出工作但没有复选框的跟踪任务文件上报告 `WARNING`：

```text
⚠ [WARNING] tasks.md: This change counts as 0 tasks: no line in its tracked task files is a checkbox, so "openspec list" and "openspec status" report no work and "openspec archive" has nothing to flag as incomplete. Write each task as "- [ ] 1.1 Description".
```

该警告仅在变更的整个跟踪集完全没有复选框时触发。真实清单旁边的一个散文文件不会被报告，而编写中的变更在存在单个复选框的那一刻就保留其进度。`--strict` 把警告变为失败。行号在 `--json` 报告中。

围栏块、HTML 注释、YAML front matter 和缩进代码不被扫描，因此粘贴的终端示例永远不会被误认为任务列表。

**归档合并发现**

对于变更，validate 对当前主规范运行归档的合并构建器而不写文件。它把合并冲突（例如缺失的 `MODIFIED` 目标或冲突的 `ADDED` 需求）报告为 `INFO`：

```text
ℹ [INFO] api/spec.md: Archive would refuse this delta: api MODIFIED failed for header "### Requirement: Rate limiting" - not found
```

这些发现即使在校验通过时也出现，在文本和 JSON 输出中都是。`INFO` 从不改变退出码，包括在 `--strict` 下：缺失的目标可能属于尚未归档的兄弟变更。已同步到主规范的增量遵循归档现有的合并规则。

此检查不运行归档后续的合并规范校验或退役检查。干净的报告不保证归档会成功。

如果合并预检无法启动，一条 `INFO` 发现解释原因。现有校验发现和退出码保持不变。

失败的条目列出每个问题和修复：

```
Change 'add-rate-limit' has issues
✗ [ERROR] api/spec.md: ADDED "Rate limiting" must include at least one scenario
Next steps:
  - Ensure change has deltas in specs/: use headers ## ADDED/MODIFIED/REMOVED/RENAMED Requirements
  - Each requirement MUST include at least one #### Scenario: block
  - Debug parsed deltas: openspec show add-rate-limit --json --deltas-only
```

`--json` 为运行打印一个报告：

```json
{
  "items": [
    {
      "id": "add-rate-limit",
      "type": "change",
      "valid": true,
      "issues": [],
      "durationMs": 2
    }
  ],
  "summary": {
    "totals": {
      "items": 1,
      "passed": 1,
      "failed": 0
    },
    "byType": {
      "change": {
        "items": 1,
        "passed": 1,
        "failed": 0
      }
    }
  },
  "version": "1.0",
  "root": {
    "path": "/Users/you/projects/my-app",
    "source": "nearest"
  }
}
```

`issues` 条目携带 `level`，值为 `ERROR`、`WARNING` 或 `INFO`。

**退出码**

- `0`：每个校验的条目都通过，包括空的批量范围。
- `1`：条目失败、报告请求无效、`openspec/config.yaml` 无法读取或不是有效 YAML，或运行失败（例如未知名称或没有 OpenSpec 根目录）。无法读取或解析的配置在任何条目被检查之前停止运行；使用 `--json` 时它被报告为单个 `status` 条目，代码为 `unreadable_config` 或 `unparseable_config`。

### --report full|findings

为显式的批量校验范围选择输出：

- **`full`**：每个条目。这是默认值。显式 `--report full` 保持现有输出形状，不添加报告元数据。
- **`findings`**：只包含有问题的条目，包括带警告或信息的通过条目。每个条目仍被校验。总计、严格模式行为和退出码不变。

```bash
openspec validate --all --report findings
openspec validate --archived --report findings --json
```

**范围**

| 标志 | Findings `report.scope` |
|---|---|
| `--all` | `all` |
| `--changes` | `changes` |
| `--specs` | `specs` |
| `--changes --specs`，或 `--all` 加任一标志 | `all` |
| `--archived` | `archived` |

两种显式报告模式都拒绝位置条目名称、缺少批量范围，或归档和活跃范围组合。

#### Findings 文本输出

**人类输出**：stdout 打印 `Scope: <scope> (<count> items)`，然后是总计。没有带问题的条目时：

```text
Scope: all (2 items)
No item findings.
Totals: 2 passed, 0 failed (2 items)
```

带问题的条目标签、严重性标签、路径和消息打印到 stderr。活跃范围的失败在总计后保留 `Details:` 重跑提示。现有的根横幅和进度输出可能出现在报告之前。

#### Findings JSON 输出

`--report findings --json` 打印一个文档。此示例有两个干净条目：

```json
{
  "report": {
    "kind": "validation-findings",
    "version": "1.0",
    "scope": "all",
    "returnedItems": 0,
    "totalItems": 2
  },
  "itemFindings": [],
  "summary": {
    "totals": { "items": 2, "passed": 2, "failed": 0 },
    "byType": {
      "change": { "items": 1, "passed": 1, "failed": 0 },
      "spec": { "items": 1, "passed": 1, "failed": 0 }
    }
  },
  "root": { "path": "/Users/you/projects/my-app", "source": "nearest" }
}
```

- **`report.kind` 和 `report.version`**：标识 `validation-findings` 形状，版本 `1.0`。没有顶层 `version` 或 `items`。
- **`report.returnedItems` 和 `report.totalItems`**：分别计数返回的记录和所有校验的条目。
- **`itemFindings`**：`issues` 数组非空的完整条目记录。包括 `ERROR`、`WARNING` 和 `INFO` 问题。每条记录保留 `id`、`type`、`valid`、`issues` 和 `durationMs`。已归档条目使用 `type: "change"`。
- **`summary`**：完整运行的总计和按类型计数，不是返回子集的计数。空范围总计为零并以 0 退出。
- **`root`**：与完整报告相同的已选根元数据。

**记录保留**：返回的条目保持其完整报告顺序以及条目或问题上的任何附加字段。过滤不重写消息或位置，包括可选的 `line` 和 `column` 字段。

**命令失败**：根选择或条目发现失败保留现有 `status` 诊断并以 1 退出。它们不返回已完成的 findings 报告或成功的空报告。

#### 无效的报告请求

两种显式报告模式在根选择或条目发现之前拒绝这些请求：

- 不支持的报告值，包括空字符串。
- 位置条目名称，即使带批量标志。
- 没有显式批量范围。
- `--archived` 与 `--all`、`--changes` 或 `--specs` 组合。

在 JSON 模式下，被拒绝的请求以 1 退出，只有单元素 `status` 数组。它没有 `root` 或报告负载：

```bash
openspec validate --all --report bogus --json
```

```json
{
  "status": [
    {
      "severity": "error",
      "code": "invalid_validation_report_request",
      "message": "Unknown validation report 'bogus'.",
      "fix": "Use --report full|findings with --all, --changes, --specs, or --archived, without an item name. Do not combine archived and active scopes."
    }
  ]
}
```

人类模式把错误打印到 stderr。没有值的裸 `--report` 是 stderr 上的 Commander 语法错误，包括带 `--json` 时；它不使用此诊断信封。

#### 在外部过滤完整报告

对于自定义 JSON 视图，用 `jq` 或 PowerShell 过滤完整报告。这些脚本示例保留校验退出码并保持命令错误文档不变。

在 Bash 中使用 `jq`：

```bash
if validation_json=$(openspec validate --all --json); then
  validation_exit=0
else
  validation_exit=$?
fi
printf '%s\n' "$validation_json" |
  jq 'if has("items") then .items |= map(select(.issues | length > 0)) else . end'
exit "$validation_exit"
```

在 PowerShell 中：

```powershell
$validationJson = openspec validate --all --json
$validationExit = $LASTEXITCODE
$validationReport = $validationJson | ConvertFrom-Json
if ($validationReport.PSObject.Properties.Name -contains 'items') {
  $validationReport.items = @($validationReport.items | Where-Object { $_.issues.Count -gt 0 })
}
$validationReport | ConvertTo-Json -Depth 100
exit $validationExit
```

这些自定义视图保留完整报告的键但省略干净条目。它们既不是完整的 full-v1 报告，也不是带版本的 `--report findings` 形状。

## openspec archive

把已完成的变更移到归档并更新主规范。

与 AI 智能体一起工作时，使用[归档技能](skills.md#openspec-archive-change)。CLI 应用固定的合并规则，可能拒绝技能能在上下文中调和的规范变更。

**维护模式：** 我们会修复确定性合并实现中的 bug，但不计划添加新的合并功能。现有 CLI 工作流仍受支持。我们打算替换合并实现，并会在做出破坏性变更之前为脚本和 CI 提供迁移路径。见 [#2033](https://github.com/Fission-AI/OpenSpec/issues/2033)。

```bash
openspec archive add-rate-limit -y                # archive one change, merge its deltas
openspec archive add-rate-limit -y --skip-specs   # archive without touching the specs
```

没有名称时，archive 提示你选择一个变更。在交互式终端之外，它以 1 退出并打印重跑命令。

**参数**

| 参数 | 是什么 |
|---|---|
| `change-name` | 要归档的变更，按文件夹名（`add-rate-limit`）。 |

**选项**

| 标志 | 作用 |
|---|---|
| `-y, --yes` | 对每个确认回答是：规范更新、未完成任务、跳过的校验。 |
| `--skip-specs` | 归档而不触及主规范（基础设施、工具或仅文档变更）。 |
| `--no-validate` | 跳过校验。archive 先要求你确认，`-y` 回答它。 |
| `--json` | 打印结构化结果而不是文本。需要 `--yes` 来确认规范更新。 |
| `--store <id>` | 使用已注册的存储作为 OpenSpec 根目录，而不是当前项目。 |

**输出**

成功的运行报告任务状态、预览规范更新、应用它们，并命名归档文件夹：

```
Task status: ✓ Complete

Specs to update:
  api: update
Applying changes to openspec/specs/api/spec.md:
  + 1 added
Totals: + 1, ~ 0, - 0, → 0
Specs updated successfully.
Change 'add-rate-limit' archived as '2026-08-11-add-rate-limit'.
```

变更文件夹整体移到 `openspec/changes/archive/2026-08-11-add-rate-limit/`，今天的日期作为其名称前缀。每个增量合并到其主规范：上面的 ADDED 需求被追加到 `openspec/specs/api/spec.md`。没有 `-y` 时，archive 显示预览并在更新前询问。拒绝仍会归档变更并保持规范不变。

使用 `--json --yes`：

```json
{
  "archive": {
    "change": "add-rate-limit",
    "archivedAs": "2026-08-11-add-rate-limit",
    "path": "/Users/you/projects/my-app/openspec/changes/archive/2026-08-11-add-rate-limit",
    "specsUpdated": true,
    "totals": {
      "added": 1,
      "modified": 0,
      "removed": 0,
      "renamed": 0
    }
  },
  "root": {
    "path": "/Users/you/projects/my-app",
    "source": "nearest"
  }
}
```

archive 先校验变更并拒绝失败的变更：

```
Validation errors in change delta specs:
  ✗ ADDED "Rate limiting" must include at least one scenario

Validation failed. Please fix the errors before archiving.
To skip validation (not recommended), use --no-validate flag.
```

未完成的任务警告但不阻塞。交互式 archive 询问是否继续，`-y` 自行继续：

```
Task status: 1/2 tasks
Warning: 1 incomplete task(s) found. Continuing due to --yes flag.
```

**退出码**

- `0`：变更已归档，无论是否更新规范。
- `1`：校验失败、变更名称未知，或需要确认但无法读取回答。

## openspec new

创建新的变更目录。

```bash
openspec new change add-caching                                # metadata only
openspec new change add-search --goal "Users can search docs"  # record a goal
```

`new` 有一个子命令，`new change <name>`。它创建 `openspec/changes/<name>/`，其中包含单个 [`.openspec.yaml` 元数据文件](configuration/change-metadata.md)：

```yaml
schema: spec-driven
created: 2026-08-11
```

在链接了[预设](../customize/presets.md)的项目中，该文件用 `preset` 代替 `schema`。

产物（proposal、specs、design、tasks）不在这里搭建。你稍后编写它们，`openspec status` 告诉你下一个是哪个。

**参数**

| 参数 | 是什么 |
|---|---|
| `name` | 变更的文件夹名（`add-caching`）。 |

**选项**

| 标志 | 作用 |
|---|---|
| `--description <text>` | 还在变更目录中创建包含此文本的 `README.md`。 |
| `--goal <text>` | 在 `.openspec.yaml` 中存储 `goal:` 行。 |
| `--preset <name>` | 变更的[预设](../customize/presets.md)。默认：`openspec/config.yaml` 中链接的第一个。 |
| `--schema <name>` | 变更的工作流模式，不使用预设。默认：`spec-driven`，唯一随附的模式。不能与 `--preset` 组合。 |
| `--json` | 以 JSON 打印创建的变更而不是文本。 |
| `--store <id>` | 使用已注册的存储作为 OpenSpec 根目录，而不是当前项目。 |

**输出**

```
Created change 'add-caching' at openspec/changes/add-caching/
Schema: spec-driven
Next: openspec status --change add-caching
```

如果变更使用预设，`Preset:` 行跟在 `Schema:` 之后，下面的 JSON 在 `change` 中有 `preset` 字段。

未找到 `openspec/` 目录时，`new change` 在你所在位置创建一个并说明：

```
Created change 'add-caching' at openspec/changes/add-caching/
Schema: spec-driven
Next: openspec status --change add-caching

Note: no OpenSpec root was found here, so one was created at openspec/.
Run `openspec init` to finish setting this project up, or delete that directory if you meant a different project.
```

该通知与其余人类输出一起进入 stdout，且从不与 `--json` 一起出现。

使用 `--json`，在已有 `openspec/` 的项目中：

```json
{
  "change": {
    "id": "add-caching",
    "path": "/Users/you/projects/my-app/openspec/changes/add-caching",
    "metadataPath": "/Users/you/projects/my-app/openspec/changes/add-caching/.openspec.yaml",
    "schema": "spec-driven"
  },
  "root": {
    "path": "/Users/you/projects/my-app",
    "source": "nearest"
  }
}
```

未找到 `openspec/` 目录且 `new change` 创建了一个时，JSON 形状相同。`root.path` 是你运行它的目录，`root.source` 读作 `implicit`：

```json
"root": {
  "path": "/Users/you/projects/my-app",
  "source": "implicit"
}
```

**退出码**

- `0`：变更已创建。
- `1`：变更已存在、模式未知、预设未链接，或 `--preset` 与 `--schema` 组合。

## openspec status

报告一个变更或每个活跃变更的产物完成状态。

```bash
openspec status --change add-rate-limit          # checklist view
openspec status --change add-rate-limit --json   # structured report
openspec status --all                            # every active change
openspec status --all --json                     # one batch report
```

存在活跃变更时，使用 `--change` 或 `--all` 中的恰好一个。两者都没有时，status 以 1 退出并列出可用变更，即使只有一个：

```text
✖ Error: Missing required option --change (or --all for every active change). Available changes:
  add-rate-limit
```

项目没有活跃变更时，status 打印 `No active changes. Create one with: openspec new change <name>` 并以 0 退出，即使两个标志都没有。使用 `--all --json` 时，相同的空状态是 `{ "changes": [], "message": "No active changes.", "root": ... }`。

**选项**

| 标志 | 作用 |
|---|---|
| `--change <id>` | 要报告的变更，按文件夹名。 |
| `--all` | 报告每个活跃变更，按名称排序。不能与 `--change` 组合。 |
| `--schema <name>` | 覆盖变更的模式。未知名称是错误。 |
| `--json` | 打印结构化报告而不是文本。 |
| `--store <id>` | 使用已注册的存储作为 OpenSpec 根目录，而不是当前项目。 |

**输出**

模式产物的清单：`[x]` 完成，`[ ]` 可以编写，`[-]` 被阻塞直到它依赖的产物存在。

```
Change: add-rate-limit
Schema: spec-driven
Change root: /Users/you/projects/my-app/openspec/changes/add-rate-limit
Progress: 2/4 artifacts complete

[x] proposal
[x] specs
[ ] design
[-] tasks (blocked by: design)

Next: openspec instructions design --change "add-rate-limit" --json
```

如果变更使用[预设](../customize/presets.md)，`Preset:` 行跟在 `Schema:` 之后，JSON 有 `preset` 字段。

`Next:` 行命名推动变更前进的那一个命令，因此 `openspec status` 足以在全新会话中重新拾起一个变更。它在规划未完成时命名下一个就绪产物，在每个规划产物都存在后命名 `openspec instructions apply`：

```
[x] proposal
[x] specs
[x] design
[x] tasks

All planning artifacts complete!
Next: openspec instructions apply --change "add-rate-limit" --json
```

当已解析根目录是存储时，它携带 `--store <id>`，并命名与 JSON `nextSteps` 句子相同的命令。

`--json` 添加每个产物的依赖、已解析文件路径和建议的下一步。节选：

```json
{
  "changeName": "add-rate-limit",
  "schemaName": "spec-driven",
  "isComplete": false,
  "nextSteps": [
    "Run openspec instructions design --change \"add-rate-limit\" --json before writing that artifact."
  ],
  "artifacts": [
    {
      "id": "proposal",
      "outputPath": "proposal.md",
      "status": "done",
      "requires": []
    },
    {
      "id": "design",
      "outputPath": "design.md",
      "status": "ready",
      "requires": [
        "proposal"
      ]
    },
    {
      "id": "tasks",
      "outputPath": "tasks.md",
      "status": "blocked",
      "requires": [
        "specs",
        "design"
      ],
      "missingDeps": [
        "design"
      ]
    }
  ]
}
```

使用 `--all --json` 时，`changes` 包含每个变更的相同状态对象，没有每个变更的 `root`。已选根在信封上出现一次。此示例节选了上面显示的每个变更状态字段：

```json
{
  "changes": [
    {
      "changeName": "add-rate-limit",
      "schemaName": "spec-driven",
      "artifacts": []
    }
  ],
  "root": {
    "path": "/Users/you/projects/my-app",
    "source": "nearest"
  }
}
```

如果一个变更无法加载，批次继续。其条目包含 `changeName` 和 `status` 诊断，而其他条目仍可用。命令以 1 退出，包括在 JSON 模式下，因此 CI 不会把不完整的报告当作成功。JSON 输出仍是一个可解析的文档。

**退出码**

- `0`：每个请求的状态已打印；空的 `--all` 报告也以 0 退出。
- `1`：请求的变更加载失败、缺少 `--change` 或 `--all`、两个标志组合、变更不存在，或模式覆盖未知。

## openspec instructions

打印创建产物或变更、应用或归档的指令。你的智能体在工作流中运行它来获取下一步的指令文本。

```bash
openspec instructions create                             # inputs for creating a new change
openspec instructions proposal --change add-rate-limit   # how to write one artifact
openspec instructions apply --change add-rate-limit      # how to implement the change
openspec instructions archive --change add-rate-limit    # inputs for archiving
```

**参数**

| 参数 | 是什么 |
|---|---|
| `artifact` | 模式中的产物 id（`spec-driven` 中的 `proposal`、`specs`、`design`、`tasks`），或保留字 `create`、`apply` 和 `archive`。带 `--change` 时，`create` 改为读取名为 `create` 的模式产物。 |

**选项**

| 标志 | 作用 |
|---|---|
| `--change <id>` | 要为其生成指令的变更。除 `create` 外必需。 |
| `--schema <name>` | 覆盖变更的模式。与 `create` 一起使用时，不使用预设。 |
| `--preset <name>` | 仅用于 `create`：变更将使用的[预设](../customize/presets.md)。默认：`openspec/config.yaml` 中链接的第一个。不能与 `--schema` 组合。 |
| `--json` | 打印结构化对象而不是文本。 |
| `--store <id>` | 使用已注册的存储作为 OpenSpec 根目录，而不是当前项目。 |

**输出**

产物形式打印一个指令块：任务、要写入的文件、如何编写、产物的模板，以及完成它解锁什么。

```
<artifact id="proposal" change="add-rate-limit" schema="spec-driven">

<task>
Create the proposal artifact for change "add-rate-limit".
Initial proposal document outlining the change
</task>

<output>
Write to: /Users/you/projects/my-app/openspec/changes/add-rate-limit/proposal.md
</output>

<instruction>
Create the proposal document that establishes WHY this change is needed.
...
```

`apply` 打印上下文文件、任务进度和工作指令：

```
## Apply: add-rate-limit
Schema: spec-driven

### Context Files
- proposal: /Users/you/projects/my-app/openspec/changes/add-rate-limit/proposal.md
- specs: /Users/you/projects/my-app/openspec/changes/add-rate-limit/specs/api/spec.md
- tasks: /Users/you/projects/my-app/openspec/changes/add-rate-limit/tasks.md

### Progress
1/3 complete

### Tasks
- [x] 1.1 Add rate limit middleware
- [ ] 1.2 Return 429 with Retry-After header
- [ ] 1.3 Add tests for burst traffic

### Instruction
Read context files, work through pending tasks, mark complete as you go.
Pause if you hit blockers or need clarification.

No project context or operation guidance configured.
```

如果变更使用[预设](../customize/presets.md)，每种形式都包含预设的设置。它还打印 `Preset:` 行，其 JSON 有 `preset` 字段。

当所需产物缺失时，`apply` 报告 `### ⚠️ Blocked` 并改为命名它们。`archive` 打印变更名称以及配置中的任何项目上下文和操作指导。没有配置时它如此说明，别无其他。

使用 `--json` 时，每种形式返回一个对象。产物形式开始于：

```json
{
  "changeName": "add-rate-limit",
  "artifactId": "proposal",
  "schemaName": "spec-driven",
  "changeDir": "/Users/you/projects/my-app/openspec/changes/add-rate-limit",
  ...
```

并继续包含 `outputPath`、`existingOutputPaths`、完整的 `instruction` 和 `template` 字符串、`dependencies`、`unlocks` 和 `root`。`apply` 形式携带 `contextFiles`、`progress`、`trackingFiles`、`tasks`（已弃用）、`taskTrackingConfigured`、`state`（`blocked`、`ready`、`all_done`）和 `instruction`。

`create` 不需要变更。它打印项目上下文，使用 `--json` 时返回 `context`（如果有）、`root` 和下面的生命周期字段。没有 OpenSpec 根目录时它以 1 退出，JSON 携带 `"root": null` 和 `status` 诊断。

`trackingFiles` 列出持有变更任务的每个文件的绝对路径。在那里读取并勾选任务，并从 `progress`（`total`、`complete`、`remaining`）获取计数。当模式不跟踪任务或尚无跟踪文件存在时，列表为空。

```json
"progress": { "total": 3, "complete": 1, "remaining": 2 },
"trackingFiles": [
  "/Users/you/projects/my-app/openspec/changes/add-rate-limit/tasks.md"
]
```

`tasks` 已弃用。它保持可用直到下一个主版本（[#2487](https://github.com/Fission-AI/OpenSpec/issues/2487)）；请改用 `trackingFiles` 和 `progress`。

每个 `tasks` 条目携带 `id`、`description`、`done`、`sourcePath` 和 `line`。`sourcePath` 是提供该任务的跟踪文件的绝对路径。`line` 是该文件中任务复选框的从 1 开始的行号。`description` 是任务的完整文本：换行成多行的任务返回为一行，并移除末尾的 `\` 换行。

`taskTrackingConfigured` 始终是布尔值：当模式设置了非空的 [`apply.tracks`](schemas/schema-yaml.md#tracks) 时为 `true`，即使没有文件匹配；否则为 `false`。如果匹配的跟踪文件无法读取，`unavailableTrackingFiles` 包含其绝对 `path` 和错误 `reason`，且该文件仍列在 `trackingFiles` 中。每个匹配文件都可读时省略 `unavailableTrackingFiles`。可读文件仍贡献 `tasks` 和 `progress`，但在每个匹配文件都被读取之前 `state` 不能是 `all_done`。

**生命周期字段**

当为该步骤的钩子配置了[生命周期动作](../customize/lifecycle-actions.md)时，`create`、`apply` 和 `archive` 添加可选的 `lifecycle` 字段：

| 字段 | 包含什么 |
|---|---|
| `before` | `change.<step>.before` 的动作，按触发器顺序。 |
| `completed` | `change.<step>.completed` 的动作，按触发器顺序。 |
| `handling` | 给智能体的指令：何时运行每个动作以及如何尊重其模式。措辞可能在版本之间变化。 |

每个动作携带 `id`、`mode`、`title`、`instructions`，以及设置时的 `description`。没有动作的检查点被省略，没有触发器匹配时省略 `lifecycle`。

```json
"lifecycle": {
  "before": [
    {
      "id": "check-requirements",
      "mode": "suggest",
      "title": "Check linked requirements before implementation",
      "description": "Flag missing or conflicting requirements from the linked issue.",
      "instructions": "Read the change's planning artifacts and its linked issue.\n..."
    }
  ],
  "handling": "..."
}
```

当 `lifecycle:` 块无效时，输出改为携带 `lifecycleError`，包含 `message`、`issues`（每个问题一个字符串）和 `fix`。其余输出不变，命令仍以 0 退出。文本输出在 `### Lifecycle Actions` 或 `### Lifecycle Config Error` 下打印相同信息。

**内置工作流如何使用这些字段**

- Create 钩子适用于所有五个创建者工作流：New、Propose、Fast-forward、确认的 Explore 捕获和 Onboard。创建失败跳过完成，恢复现有变更不重放 Create 动作。
- 被阻塞的 Apply 跳过两个检查点。暂停的 Apply 跳过完成。已完成的 Apply 只再次运行完成。
- Archive 取消或预检冲突跳过两个检查点。批量 Archive 分别处理每个变更。完成跟随成功移动，即使没有规范同步。
- 初始 Archive 或批量 Archive 的指令读取失败可以在没有动作的情况下继续，但返回的 `lifecycleError` 停止相关写入。
- 内置工作流使用初始操作的动作列表。

**退出码**

- `0`：指令已打印。
- `1`：未知产物、未知变更、未知模式、未链接的预设，或缺少 `--change`。每个错误列出有效值。未找到 OpenSpec 根目录时 `create` 以 1 退出。

## openspec lifecycle

检查 `openspec/config.yaml` 中 `lifecycle:` 下配置的[生命周期动作](../customize/lifecycle-actions.md)。它有一个子命令。

### openspec lifecycle actions

按钩子列出配置的动作。它不运行任何东西，也不启动智能体。

```bash
openspec lifecycle actions                                    # every hook with a trigger
openspec lifecycle actions --at change.apply.before           # one hook, with instructions
openspec lifecycle actions --at change.apply.before --json    # one hook, for skills and scripts
```

**选项**

| 标志 | 作用 |
|---|---|
| `--at <hook>` | 显示一个钩子的动作，按触发器顺序，带其指令。接受内置钩子或 `custom.` 钩子。 |
| `--json` | 打印结构化对象而不是文本。 |
| `--store <id>` | 使用已注册的存储作为 OpenSpec 根目录，而不是当前项目。 |

**输出**

没有 `--at` 时，每个有触发器的钩子，按其第一个触发器出现的顺序，动作按触发器顺序编号：

```text
Lifecycle actions (/Users/you/projects/my-app)

change.apply.before
  1. check-requirements (suggest): Check linked requirements before implementation
     Flag missing or conflicting requirements from the linked issue.

Show one hook with its instructions: openspec lifecycle actions --at <hook>
```

没有配置时它打印 `No lifecycle actions are configured.` 并以 0 退出。使用 `--json` 时它返回 `root` 和 `hooks`，即 `{ hook, actions }` 的列表。

使用 `--at` 时，文本形式把每个动作的指令添加为 `|` 行。没有触发器的有效钩子打印 `No lifecycle actions are configured for <hook>.` JSON 形式返回 `hook`、`root` 和 `actions`：

```json
{
  "hook": "change.apply.before",
  "root": {
    "path": "/Users/you/projects/my-app",
    "source": "nearest"
  },
  "actions": [
    {
      "id": "check-requirements",
      "mode": "suggest",
      "title": "Check linked requirements before implementation",
      "description": "Flag missing or conflicting requirements from the linked issue.",
      "instructions": "Read the change's planning artifacts and its linked issue.\n..."
    }
  ]
}
```

在链接了[预设](../customize/presets.md)的项目中，每个预设的动作跟在项目的动作之后，位于 `Preset:` 行下：

```text
Preset: strict-tdd

change.apply.completed
  1. verify-tests (auto): Run the whole test suite
```

使用 `--json` 时，`presets` 列表持有每个预设的 `name` 及其 `hooks`，或使用 `--at` 时的 `actions`。动作无法使用的预设改为有 `error`，命令仍以 0 退出。

对于没有触发器的有效钩子，`actions` 是 `[]`。没有 `title` 的动作返回其 id 作为标题。

无效的钩子名称或无效的 `lifecycle:` 块打印每个问题和修复：

```text
Error: lifecycle.triggers[1] sets 'policy', which is not supported yet. Remove it: triggers support 'mode' (suggest or auto) only.
Fix: Fix lifecycle: in /Users/you/projects/my-app/openspec/config.yaml, then check it with openspec lifecycle actions.
```

使用 `--json` 时，失败返回 `status` 列表而不是 `actions`。每个条目有 `code`。钩子错误使用 `invalid_lifecycle_hook`，配置错误使用 `invalid_lifecycle_config`。根选择错误使用自己的代码，例如没有本地根但存在已注册存储时的 `no_root_with_registered_stores`。

**退出码**

- `0`：动作已列出，包括空列表。
- `1`：无效的钩子名称、无效的 `lifecycle:` 块，或根选择错误。

## openspec templates

打印模式产物的已解析模板路径。

```bash
openspec templates          # default schema: spec-driven
openspec templates --json   # map of artifact ids to paths
```

**选项**

| 标志 | 作用 |
|---|---|
| `--schema <name>` | 要解析的模式。默认：`spec-driven`。 |
| `--json` | 打印产物 id 到模板路径的 JSON 映射。 |

**输出**

```
Schema: spec-driven
Source: package

proposal:
  /usr/local/lib/node_modules/@fission-ai/openspec/schemas/spec-driven/templates/proposal.md
specs:
  /usr/local/lib/node_modules/@fission-ai/openspec/schemas/spec-driven/templates/spec.md
design:
  /usr/local/lib/node_modules/@fission-ai/openspec/schemas/spec-driven/templates/design.md
tasks:
  /usr/local/lib/node_modules/@fission-ai/openspec/schemas/spec-driven/templates/tasks.md
```

`Source` 命名模式从何处解析：`project`（你项目中的 `openspec/schemas/`）、`user`（全局覆盖）或 `package`（内置于 CLI）。项目优先于用户，用户优先于包。

```json
{
  "proposal": {
    "path": "/usr/local/lib/node_modules/@fission-ai/openspec/schemas/spec-driven/templates/proposal.md",
    "source": "package"
  },
  "specs": {
    "path": "/usr/local/lib/node_modules/@fission-ai/openspec/schemas/spec-driven/templates/spec.md",
    "source": "package"
  },
  "design": {
    "path": "/usr/local/lib/node_modules/@fission-ai/openspec/schemas/spec-driven/templates/design.md",
    "source": "package"
  },
  "tasks": {
    "path": "/usr/local/lib/node_modules/@fission-ai/openspec/schemas/spec-driven/templates/tasks.md",
    "source": "package"
  }
}
```

**退出码**

- `0`：路径已打印。
- `1`：未知模式。错误列出可用模式。

## openspec schemas

列出可用的工作流模式。

```bash
openspec schemas          # names, descriptions, artifact order
openspec schemas --json   # machine-readable, for agent use
```

**选项**

| 标志 | 作用 |
|---|---|
| `--json` | 以 JSON 输出（供智能体使用）。 |

**输出**

```
Available schemas:

  spec-driven
    Default OpenSpec workflow - proposal → specs → design → tasks
    Artifacts: proposal → specs → design → tasks
```

来自你项目的模式标记为 `(project)`，全局覆盖标记为 `(user override)`。

```json
[
  {
    "name": "spec-driven",
    "description": "Default OpenSpec workflow - proposal → specs → design → tasks",
    "artifacts": [
      "proposal",
      "specs",
      "design",
      "tasks"
    ],
    "source": "package"
  }
]
```

**退出码**

- `0`：模式已列出。
- `1`：无法读取模式列表。

## openspec schema

检查、派生或创建模式（实验性）。每个子命令先在 stderr 上打印 `Note: Schema commands are experimental and may change.`。

```bash
openspec schema which spec-driven          # where a schema resolves from
openspec schema fork spec-driven my-flow   # copy a schema into the project
openspec schema init my-schema             # create a schema from scratch
```

| 子命令 | 作用 |
|---|---|
| `which` | 显示模式从何处解析。 |
| `validate` | 检查模式的结构和模板。 |
| `fork` | 把现有模式复制到项目中以自定义。 |
| `init` | 创建新的项目本地模式。 |

模式从三个位置解析。第一个匹配胜出：

| 来源 | 位置 |
|---|---|
| `project` | 当前项目中的 `openspec/schemas/`。 |
| `user` | `~/.local/share/openspec/schemas/`（尊重 `XDG_DATA_HOME` 和 Windows `%LOCALAPPDATA%`）。 |
| `package` | 随 CLI 提供的模式。`spec-driven` 位于此处。 |

### openspec schema which

显示 CLI 将使用模式的哪个副本。

```bash
openspec schema which spec-driven
openspec schema which --all        # every schema, grouped by source
```

**参数**

| 参数 | 是什么 |
|---|---|
| `name` | 要查找的模式。除非设置了 `--all`，否则必需。两者都没有时 which 以 1 退出。 |

**选项**

| 标志 | 作用 |
|---|---|
| `--all` | 列出每个模式及其解析来源。 |
| `--json` | 以 JSON 打印解析结果。 |

**输出**

```
Schema: spec-driven
Source: package
Path: /usr/local/lib/node_modules/@fission-ai/openspec/schemas/spec-driven
```

当更高优先级的副本隐藏另一个时，`Shadows:` 部分列出被隐藏的副本。使用 `--json`：

```json
{
  "name": "my-flow",
  "source": "project",
  "path": "/Users/you/projects/my-app/openspec/schemas/my-flow",
  "shadows": []
}
```

未知名称以 1 退出并列出可用模式。

### openspec schema validate

检查模式的结构和模板。

```bash
openspec schema validate spec-driven   # one schema, from any source
openspec schema validate               # every project-local schema
```

它验证 `schema.yaml` 存在且可解析、结构匹配模式格式、每个产物的模板文件存在于模式的 `templates/` 目录内，以及依赖图没有环或未知引用（包括 `apply.requires` 中）。`apply.tracks` 值如果不完全等于某个产物的 `generates` 值，会打印 `warning:` 行但不使校验失败，因为 OpenSpec 随后无法判断该文件属于哪个产物的进度。

**选项**

| 标志 | 作用 |
|---|---|
| `--json` | 打印结构化报告而不是文本。 |
| `--verbose` | 打印每个校验步骤。 |

**输出**

```
✓ Schema 'spec-driven' is valid
```

没有名称时，每个项目模式在 `Validation Results:` 标题下获得一行。失败的模式列出其问题，运行以 1 退出：

```
✗ Schema 'my-schema' has errors:
  error: Template file 'tasks.md' not found for artifact 'tasks'
```

### openspec schema fork

把现有模式复制到项目中以便你自定义。

```bash
openspec schema fork spec-driven my-flow
```

**参数**

| 参数 | 是什么 |
|---|---|
| `source` | 要复制的模式，来自任何来源位置。 |
| `name` | 副本的名称。kebab-case（`my-workflow`）。默认：`<source>-custom`。 |

**选项**

| 标志 | 作用 |
|---|---|
| `--force` | 覆盖已存在的目标模式。 |
| `--json` | 以 JSON 打印结果。 |

**输出**

```
✔ Forked 'spec-driven' to 'my-flow'

Source: /usr/local/lib/node_modules/@fission-ai/openspec/schemas/spec-driven (package)
Destination: /Users/you/projects/my-app/openspec/schemas/my-flow
```

派生落在 `openspec/schemas/`，其 `schema.yaml` 中的 `name:` 字段被重写为新名称：

```
openspec/schemas/my-flow/
├── schema.yaml
└── templates/
    ├── design.md
    ├── proposal.md
    ├── spec.md
    └── tasks.md
```

已存在的目标是错误，除非你传入 `--force`。保留源名称的派生会遮蔽原始模式。

### openspec schema init

创建带起始模板的新项目本地模式。

```bash
openspec schema init my-schema --description "Lightweight flow" --artifacts proposal,tasks
```

在交互式终端中没有 `--description` 也没有 `--artifacts` 时，init 提示输入描述、产物清单，以及是否把模式设为项目默认。在终端之外它使用下面的默认值。

**参数**

| 参数 | 是什么 |
|---|---|
| `name` | 新模式名称。kebab-case（`my-workflow`）。 |

**选项**

| 标志 | 作用 |
|---|---|
| `--description <text>` | 模式描述。默认：`Custom workflow schema for <name>`。 |
| `--artifacts <list>` | 逗号分隔的产物 ID，来自 `proposal`、`specs`、`design`、`tasks`。默认：全部四个。 |
| `--default` | 把 `schema: <name>` 写入现有的 `openspec/config.yaml` 或 `openspec/config.yml`。两者都不存在时创建 `openspec/config.yaml`。新变更使用此模式。 |
| `--no-default` | 跳过关于默认的提示。 |
| `--force` | 覆盖同名已存在的模式。 |
| `--json` | 以 JSON 打印结果。 |

模式创建和 `--default` 配置更新是一个操作。如果 OpenSpec 无法校验或写入配置，它保持配置和任何现有模式不变。

**输出**

```
✔ Created schema 'my-schema'

Schema created at: /Users/you/projects/my-app/openspec/schemas/my-schema

Artifacts: proposal, tasks
```

磁盘上的布局：

```
openspec/schemas/my-schema/
├── schema.yaml
└── templates/
    ├── proposal.md
    └── tasks.md
```

`schema.yaml` 用其依赖连接选定的产物。包含 `tasks` 时它还获得跟踪 `tasks.md` 的 `apply` 阶段。使用 `openspec new --schema my-schema` 使用该模式。

## openspec preset

把[预设](../customize/presets.md)链接到项目。

```bash
openspec preset add strict-tdd https://github.com/acme/openspec-presets   # link a preset
openspec preset update                                                    # move to the latest version
openspec preset extract strict-tdd ../openspec-presets                    # make a preset from your project
```

| 子命令 | 作用 |
|---|---|
| `add <preset...> <repo-or-path>` | 从仓库或本地文件夹链接预设。 |
| `update [repo]` | 把已链接的预设移到其仓库的最新提交。 |
| `extract <preset> <path>` | 把项目的设置移入新预设。 |

在通过 `store:` 选择存储的仓库中，这些命令更改存储的配置。

### openspec preset add

在 `openspec/config.yaml` 中链接预设。

```bash
openspec preset add strict-tdd lightweight-tdd https://github.com/acme/openspec-presets
```

**参数**

| 参数 | 是什么 |
|---|---|
| `preset` | 预设的名称。给出一个或多个。 |
| `repo-or-path` | 预设集合：git 仓库的 URL，或你机器上文件夹的路径。 |

仓库链接在其默认分支的最新提交。如果项目已链接该仓库，其提交保持不变。要链接比该提交更新的预设，先运行 [`openspec preset update`](#openspec-preset-update)。

文件夹按你给出的路径类型链接。相对路径保存为从持有 `config.yaml` 的文件夹到该文件夹的路径，绝对路径按原样保存。

如果预设已从本地文件夹链接，从仓库添加它会替换该链接。否则，链接第二个同名预设是错误。

**输出**

```
Linked strict-tdd, lightweight-tdd from https://github.com/acme/openspec-presets at 3f9c2e1a7b5d4c0e9f8a1b2c3d4e5f6a7b8c9d0e.
New changes now use the preset strict-tdd instead of the schema spec-driven.
```

**退出码**

- `0`：预设已链接。
- `1`：预设无法下载或使用，或其名称已被占用。`config.yaml` 不变。

### openspec preset update

把已链接的预设移到其仓库默认分支的最新提交。

```bash
openspec preset update                                          # every linked repo
openspec preset update https://github.com/acme/openspec-presets # one repo
```

从本地文件夹链接的预设保持不变。[`openspec update`](#openspec-update) 不更新预设。

**输出**

已链接预设及其模式中改变了什么，以 Markdown 呈现。标题只命名改变的预设：

````
Updated https://github.com/acme/openspec-presets
from 3f9c2e1a7b5d4c0e9f8a1b2c3d4e5f6a7b8c9d0e
to b7d1f0c25e8a4936d0c1b2a3f4e5d6c7b8a90123

Changes to strict-tdd:

```diff
diff --git old/presets/strict-tdd.yaml new/presets/strict-tdd.yaml
index 0b9d9f4..0f1c7aa 100644
--- old/presets/strict-tdd.yaml
+++ new/presets/strict-tdd.yaml
@@ -2,4 +2,4 @@ schema: spec-driven
 
 rules:
   tasks:
-    - Write a failing test first
+    - Write a failing test before each implementation task
```
````

**退出码**

- `0`：预设已是最新。
- `1`：仓库无法访问，或其最新版本的预设无法使用。`config.yaml` 不变。

### openspec preset extract

把项目的设置移入新预设，并链接该预设。

```bash
openspec preset extract strict-tdd ../openspec-presets
```

**参数**

| 参数 | 是什么 |
|---|---|
| `preset` | 预设的名称，kebab-case。 |
| `path` | 预设集合的文件夹。不存在时 OpenSpec 创建它。 |

| 设置的部分 | 发生什么 |
|---|---|
| `rules`、`operations`、`lifecycle` | 移到预设。 |
| 默认模式 | 如果在 `openspec/schemas/` 中则移到预设集合，如果在你的机器级文件夹中则复制。 |
| `context`、其他模式 | 留在项目中。 |
| 进行中的变更 | 使用默认模式的变更切换到预设。 |

**输出**

```
Created the preset strict-tdd: /Users/you/openspec-presets/presets/strict-tdd.yaml
Changes that now use it: add-login

The preset is linked by its path, which works only on this machine. Once you push /Users/you/openspec-presets to a git repo, link it from there:
  openspec preset add strict-tdd <repo>
```

不切换的变更失去被移动的设置。OpenSpec 在警告中列出它们。

**退出码**

- `0`：预设已创建并链接。
- `1`：预设的名称或模式已被占用，或项目的配置无效。什么都不改变。

## openspec store

创建和管理存储：在你机器上注册的独立 OpenSpec 仓库。

```bash
openspec store setup team-context --path ~/openspec/team-context   # create and register
openspec store register ~/stores/design-system                     # register an existing checkout
openspec store list                                                # see what's registered
```

注册信息位于每台机器的注册表：`~/.local/share/openspec/stores/registry.yaml`，设置了 `XDG_DATA_HOME` 时为 `$XDG_DATA_HOME/openspec/stores/registry.yaml`。每个子命令都接受 `--json` 以打印结构化报告而不是文本。缺少或未知子命令时运行 `openspec store` 以 1 退出并列出子命令。

| 子命令 | 作用 |
|---|---|
| `setup [id]` | 创建存储文件夹并注册它。 |
| `register [path]` | 注册现有存储文件夹。 |
| `unregister <id>` | 忘记注册。文件夹留在磁盘上。 |
| `bind <path>` | 把存储检出绑定到此项目。 |
| `unbind` | 解绑存储检出而不删除文件。 |
| `remove <id>` | 忘记注册并删除文件夹。 |
| `list`（别名 `ls`） | 列出已注册的存储。 |
| `doctor [id]` | 检查已注册存储的注册、元数据和 Git 状态。 |

### openspec store setup

创建存储文件夹并注册它。

```bash
openspec store setup team-context --path ~/openspec/team-context
```

在交互式终端中，setup 提示缺失的名称和位置，并在创建任何东西之前确认。在终端之外，缺少名称或 `--path` 以 1 退出并给出要传入的标志。对已注册的存储重跑 setup 报告 `Registry: already registered`。

当 `--path` 位于另一个 Git 仓库内时，setup 以 `store_setup_inside_git_repo` 退出 1，因为在那里初始化存储会把一个仓库嵌套在另一个中。`--no-init-git` 不创建仓库，因此跳过该检查。当你的主目录本身是 Git 仓库（例如 dotfiles 仓库）时，用它把存储保留在 `~/openspec/<id>`。

**参数**

| 参数 | 是什么 |
|---|---|
| `id` | 存储名称。它成为你传给 `--store` 的 id。 |

**选项**

| 标志 | 作用 |
|---|---|
| `--path <path>` | 存储应位于的文件夹（`~` 展开）。 |
| `--init-git` | 初始化带初始提交的 Git 仓库。默认。 |
| `--no-init-git` | 跳过每个 Git 动作：不初始化，不初始提交。 |
| `--remote <url>` | 记录在 `store.yaml` 中的规范克隆源。 |

**输出**

```
Store ready: team-context
Location: /Users/you/stores/team-context
OpenSpec root: ready
Registry: registered

Next: run normal OpenSpec commands against this store, for example:
  openspec new change <change-id> --store team-context
Share this store by committing and pushing it like any Git repo.
```

`--json` 报告创建了什么以及在哪里注册：

```json
{
  "store": {
    "id": "design-system",
    "root": "/Users/you/stores/design-system",
    "metadata_path": "/Users/you/stores/design-system/.openspec-store/store.yaml"
  },
  "registry": {
    "path": "/Users/you/.local/share/openspec/stores/registry.yaml",
    "registered": true,
    "already_registered": false
  },
  "git": {
    "is_repository": true,
    "initialized": true,
    "committed": true
  },
  "created_files": [
    "openspec/",
    "openspec/specs/",
    "openspec/changes/",
    "openspec/changes/archive/",
    "openspec/config.yaml",
    "openspec/specs/.gitkeep",
    "openspec/changes/archive/.gitkeep",
    ".openspec-store/store.yaml"
  ],
  "status": []
}
```

### openspec store register

注册现有存储文件夹，例如你克隆的队友的存储。

```bash
openspec store register ~/stores/design-system
```

文件夹必须包含健康的 `openspec/` 根目录。存在 `.openspec-store/store.yaml` 时，register 复用记录的 id。没有它时，register 在创建该元数据之前询问。在交互式终端之外，改为传入 `--yes`。一台机器可以为每个存储 id 注册一个检出。同一 id 下的第二个路径，或第二个 id 下的同一路径，以 1 退出。

**参数**

| 参数 | 是什么 |
|---|---|
| `path` | 要注册的存储文件夹（`~` 展开）。必需。 |

**选项**

| 标志 | 作用 |
|---|---|
| `--id <id>` | 存储 id。默认：元数据或文件夹名。 |
| `--yes` | 确认为健康的 OpenSpec 根目录创建存储身份元数据。 |

**输出**

```
Store registered: design-system
Location: /Users/you/stores/design-system
OpenSpec root: ready
Registry: registered
```

`--json` 打印与 `store setup --json` 相同的文档形状。

### openspec store unregister

忘记注册。文件夹留在磁盘上。

```bash
openspec store unregister design-system
```

```
Unregistered store: design-system
Files kept at: /Users/you/stores/design-system
```

### openspec store bind

记录此项目目录使用的存储检出。

```bash
openspec store bind openspec/.local/team-plans
```

项目的 `openspec/config.yaml` 必须用 [`checkout: dedicated`](configuration/config-yaml.md#store) 声明存储。从项目根目录或任何子文件夹运行它。

**参数**

| 参数 | 含义 |
|---|---|
| `path` | 已声明存储的检出。相对路径从当前目录解析。 |

**选项**

| 标志 | 作用 |
|---|---|
| `--json` | 以 JSON 打印结果。 |

绑定本地存储在 `openspec/.local/store-checkout.yaml`。

**输出**

```
Bound store 'team-plans' for /Users/you/work/web-app to /Users/you/work/web-app/openspec/.local/team-plans
Binding file: /Users/you/work/web-app/openspec/.local/store-checkout.yaml
```

```json
{
  "store": "team-plans",
  "project": "/Users/you/work/web-app",
  "path": "/Users/you/work/web-app/openspec/.local/team-plans",
  "binding": "/Users/you/work/web-app/openspec/.local/store-checkout.yaml",
  "changed": true,
  "status": []
}
```

再次绑定相同路径以 0 退出，`"changed": false`。

**失败**

每个失败以 1 退出且不写绑定。

| 代码 | 原因 |
|---|---|
| `store_bind_no_project` | 当前目录之上没有 `openspec/` 项目。 |
| `store_bind_not_dedicated` | 项目没有用 `checkout: dedicated` 声明存储。 |
| `store_bind_not_a_pointer_project` | 项目有自己的 `specs/` 或 `changes/` 文件夹。 |
| `store_bind_not_a_checkout` | `path` 不存在，或不是健康的 OpenSpec 根目录，其 `.openspec-store/store.yaml` 未命名已声明的存储。 |
| `store_bind_registered_checkout` | `path` 是该存储的已注册检出。 |
| `store_bind_already_bound` | 项目已绑定到另一个路径，或绑定无法读取。先运行 `openspec store unbind`。 |
| `store_checkout_project_mismatch` | 命令在嵌套于项目内的 Git 检出中运行。 |

### openspec store unbind

从此项目解绑存储检出而不删除任何文件。

```bash
openspec store unbind
```

**选项**

| 标志 | 作用 |
|---|---|
| `--json` | 以 JSON 打印结果。 |

**输出**

```
Removed the store checkout binding for /Users/you/work/web-app. The checkout at /Users/you/work/web-app/openspec/.local/team-plans was not deleted.
```

```json
{
  "project": "/Users/you/work/web-app",
  "path": "/Users/you/work/web-app/openspec/.local/team-plans",
  "removed": true,
  "status": []
}
```

没有绑定时，它以 0 退出并打印 `No store checkout binding for <project>.`。

### openspec store remove

忘记注册并删除文件夹。

```bash
openspec store remove design-system --yes
```

交互式地，remove 在删除前询问。使用 `--json` 或在交互式终端之外时，删除需要 `--yes`：

```
Error: Pass --yes to delete store files non-interactively.
Fix: openspec store remove design-system --yes
```

当文件夹缺少匹配的存储元数据，或包含另一个已注册存储（例如作为 Git 子模块引入的存储）时，remove 以 1 退出且不删除任何东西。此时错误是 `store_remove_contains_registered_store`：先运行 `openspec store unregister <nested-id>`，或运行 `openspec store unregister <id>` 忘记存储而不删除文件。

**选项**

| 标志 | 作用 |
|---|---|
| `--yes` | 确认本地存储文件夹删除。 |

**输出**

```
Removed store: design-system
Deleted: /Users/you/stores/design-system
```

### openspec store list

列出已注册的存储。`ls` 是别名。

```bash
openspec store list
```

```
OpenSpec stores (2)

ID              Location
design-system   /Users/you/stores/design-system
team-context    /Users/you/stores/team-context
```

没有注册时，list 打印 `No stores registered.` 以及接下来要运行的 setup 和 register 命令。

### openspec store doctor

检查已注册存储的注册、元数据和 Git 状态。

```bash
openspec store doctor                # every registered store
openspec store doctor team-context  # one store
```

**输出**

```
Store doctor

team-context
  Location: /Users/you/stores/team-context
  OpenSpec root: ok
  Metadata: ok
  Git: repository detected (commits: yes, uncommitted changes: no, remote: none)
  Issues: none
```

**退出码**

- `0`：报告已打印，即使存储报告问题。
- `1`：报告无法运行（例如未知存储 id）。

## openspec doctor

报告已解析 OpenSpec 根目录的关系健康状况。

```bash
openspec doctor                       # nearest openspec/ root above your cwd
openspec doctor --store team-context  # a registered store as the root
```

doctor 是只读的：它从不克隆、同步或修复。它报告根目录是否健康，以及 `openspec/config.yaml` 中声明的每个引用是否在此机器上解析。当前目录之上没有根且没有 `--store` 时，它以 1 退出并命名你已注册的存储。

**选项**

| 标志 | 作用 |
|---|---|
| `--store <id>` | 使用已注册的存储作为 OpenSpec 根目录，而不是当前项目。 |
| `--json` | 以 JSON 打印健康报告。 |

**输出**

```
Doctor

Root
  Location: /Users/you/projects/my-app
  OpenSpec root: ok

References
  - team-context: ok (/Users/you/stores/team-context)
```

使用 `--store` 时，根是存储，报告添加一行存储：

```
Using OpenSpec root: team-context (/Users/you/stores/team-context)
Doctor

Root
  Location: /Users/you/stores/team-context
  OpenSpec root: ok
  Store: team-context (metadata ok)

References
  (none declared)
```

```json
{
  "root": {
    "path": "/Users/you/projects/my-app",
    "source": "nearest",
    "healthy": true,
    "status": []
  },
  "store": null,
  "references": [
    {
      "store_id": "team-context",
      "root": "/Users/you/stores/team-context",
      "status": []
    }
  ],
  "status": []
}
```

在带[专用存储检出](../multi-repo/stores.md#using-stores-with-git-worktrees)的项目中，`doctor` 显示检出和绑定文件。JSON `root` 包含 `binding`：

```
Root
  Location: /Users/you/work/web-app/openspec/.local/team-plans
  OpenSpec root: ok
  Store: team-plans (metadata ok)
  Bound checkout: /Users/you/work/web-app/openspec/.local/team-plans
  Binding file: /Users/you/work/web-app/openspec/.local/store-checkout.yaml
```

**退出码**

- `0`：报告已打印，包括列出问题时。
- `1`：没有解析到根（当前目录之上没有 `openspec/` 且没有 `--store`）、未知的 `--store` id，或专用项目没有可用的绑定。

## openspec context

打印已解析 OpenSpec 根目录的工作上下文：根目录加上 `openspec/config.yaml` 中声明的每个引用存储，每个都带获取命令。

```bash
openspec context                       # nearest openspec/ root above your cwd
openspec context --store team-context  # a registered store as the root
openspec context --json                # agent brief
```

在此机器上无法解析的引用落入 `Not available on this machine` 部分，每个都带修复方法。

**选项**

| 标志 | 作用 |
|---|---|
| `--store <id>` | 使用已注册的存储作为 OpenSpec 根目录，而不是当前项目。 |
| `--json` | 以 JSON 打印智能体简报。 |
| `--code-workspace <path>` | 还为该集合写入 VS Code 工作区文件。 |
| `--force` | 覆盖已存在的 `--code-workspace` 文件。 |

**输出**

```
Working context for my-app (/Users/you/projects/my-app)

OpenSpec root
  my-app  /Users/you/projects/my-app

Referenced stores
  team-context  /Users/you/stores/team-context
    Fetch: openspec show <spec-id> --type spec --store team-context
```

使用 `--store` 时，存储是整个集合：

```
Using OpenSpec root: team-context (/Users/you/stores/team-context)
Working context for team-context (/Users/you/stores/team-context)

OpenSpec root
  team-context  /Users/you/stores/team-context

No references declared; the working set is this root alone.
```

```json
{
  "root": {
    "path": "/Users/you/projects/my-app",
    "source": "nearest",
    "role": "openspec_root"
  },
  "members": [
    {
      "role": "referenced_store",
      "id": "team-context",
      "path": "/Users/you/stores/team-context",
      "fetch": "openspec show <spec-id> --type spec --store team-context",
      "status": []
    }
  ],
  "status": []
}
```

**写入工作区文件**

`--code-workspace` 在你给出的路径写入 VS Code 工作区文件：根目录一个文件夹，每个可用引用存储一个 `ref:<id>` 文件夹。不可用的引用被跳过并在摘要行中命名，`Wrote /Users/you/projects/my-app/openspec.code-workspace (2 folders)`。摘要打印到 stderr，因此 `--json` 的 stdout 保持一个 JSON 文档。已存在的文件以 1 退出，除非你传入 `--force`。

```json
{
  "folders": [
    {
      "name": "my-app",
      "path": "/Users/you/projects/my-app"
    },
    {
      "name": "ref:team-context",
      "path": "/Users/you/stores/team-context"
    }
  ]
}
```

**退出码**

- `0`：报告已打印。
- `1`：没有解析到根（当前目录之上没有 `openspec/` 且没有 `--store`），或 `--code-workspace` 写入被拒绝。

## openspec workset

组合、保留和打开个人工作视图。工作集是保存的、命名的文件夹列表，你一起跨它们工作。

```bash
openspec workset create checkout --member ~/projects/checkout-api --member web=~/projects/checkout-web
openspec workset list
openspec workset remove checkout --yes
```

| 子命令 | 作用 |
|---|---|
| `create [name]` | 组合并保存你选择的文件夹的命名工作视图。 |
| `list`、`ls` | 显示已保存的工作集及其成员。 |
| `open <name>` | 在你的工具中打开已保存的工作集（编辑器窗口或智能体会话）。 |
| `remove <name>` | 删除已保存的工作集（成员文件夹从不被触及）。 |

工作集纯粹是本地：

- 其状态位于一个文件夹：`~/.local/share/openspec/worksets/`（设置时为 `$XDG_DATA_HOME/openspec/worksets/`；Windows 上为 `%LOCALAPPDATA%\openspec\worksets\`）。
- 不向成员文件夹写入任何东西，也不提交或共享任何东西。
- 删除那一个文件夹就移除所有痕迹。

### openspec workset create

保存文件夹的命名工作视图。

```bash
openspec workset create checkout \
  --member ~/projects/checkout-api \
  --member web=~/projects/checkout-web
```

在交互式终端中，create 提示标志未提供的任何内容：名称、逐个文件夹、工具，然后提供立即打开工作集的选项。在终端之外，缺少名称或成员是错误。已保存的名称始终是错误。先移除它。

**参数**

| 参数 | 是什么 |
|---|---|
| `name` | 工作集名称。kebab-case：小写字母、数字、单个连字符。在交互式终端之外必需。 |

**选项**

| 标志 | 作用 |
|---|---|
| `--member <member>` | 成员文件夹，形式为 `<path>` 或 `<name>=<path>`，可重复。第一个是主成员。路径必须是现有文件夹，标签默认为文件夹自身的名称。 |
| `--tool <id>` | 打开此工作集的首选工具。内置 id：`code`（VS Code）、`cursor`（Cursor）。`claude` 和 `codex` 暂时禁用。 |
| `--json` | 以 JSON 打印保存的工作集。 |

**输出**

```
Saved workset 'checkout' (2 members) to your machine.
Open it any time with: openspec workset open checkout
```

### openspec workset list

显示已保存的工作集及其成员，按名称排序。

```bash
openspec workset list   # alias: ls
```

**选项**

| 标志 | 作用 |
|---|---|
| `--json` | 以 JSON 打印工作集。 |

**输出**

每个工作集一个块：名称、其工具（如果有），然后每个成员一行 `name  path`。没有保存时，list 打印 `No worksets saved. Create one with: openspec workset create`。

```
checkout
  checkout-api  /Users/you/projects/checkout-api
  web           /Users/you/projects/checkout-web
checkout-tool  (opens in VS Code)
  checkout-api  /Users/you/projects/checkout-api
```

使用 `--json`：

```json
{
  "worksets": [
    {
      "name": "checkout",
      "members": [
        {
          "name": "checkout-api",
          "path": "/Users/you/projects/checkout-api"
        },
        {
          "name": "web",
          "path": "/Users/you/projects/checkout-web"
        }
      ]
    }
  ],
  "status": []
}
```

### openspec workset open

在你的工具中打开已保存的工作集。编辑器工具（`code`、`cursor`）获得生成的 `.code-workspace` 文件。窗口打开，命令返回。CLI 智能体工具（`claude`、`codex`）会接管此终端并附加每个成员。在重新设计该流程期间它们暂时禁用，因此工作集目前只在 IDE 中打开。

```bash
openspec workset open checkout                # saved tool, or a prompt
openspec workset open checkout --tool cursor  # this tool just this once
```

**参数**

| 参数 | 是什么 |
|---|---|
| `name` | 要打开的工作集。 |

**选项**

| 标志 | 作用 |
|---|---|
| `--tool <id>` | 仅这一次用此工具打开。 |

没有 `--tool` 也没有保存的工具时，open 提示你选择已安装的工具。在交互式终端之外它改为以 1 退出。

- 不再存在的成员文件夹被跳过并警告。主成员缺失时，下一个存活的成员成为本次打开的主成员。没有成员文件夹存在时，打开失败。
- `--json` 被拒绝：open 把终端交给工具，没有 JSON 模式。
- 启动失败时，错误以手动途径结束：工作区文件的路径和成员列表。

**退出码**

- 镜像工具：命令以工具自己的退出码退出，信号变为 `128+n`（Ctrl-C 后为 `130`）。
- `1`：未知工作集、没有可用成员文件夹，或没有可用工具。

### openspec workset remove

删除已保存的工作集及其生成的 `.code-workspace` 文件。成员文件夹从不被触及。

```bash
openspec workset remove checkout --yes
```

在交互式终端中，remove 显示工作集并要求你确认。使用 `--json` 或在终端之外时，它需要 `--yes`，没有则以 1 退出。

**选项**

| 标志 | 作用 |
|---|---|
| `--yes` | 非交互地确认移除。 |
| `--json` | 以 JSON 打印移除。 |

**输出**

```
Removed workset 'checkout'. Member folders were not touched.
```

## openspec version

报告正在运行的 OpenSpec 版本以及此副本是如何安装的。

```bash
openspec version                 # local version and install details
openspec version --json          # structured local report
openspec version --check         # also check for an update
openspec version --check --json  # structured local and update report
```

没有 `--check` 时，此命令是本地命令，不发起网络请求。它在 OpenSpec 项目之外也能工作。现有的 `openspec --version` 标志仍是最短形式，只打印裸版本号。

**选项**

| 标志 | 作用 |
|---|---|
| `--json` | 打印一个带版本的 JSON 文档而不是文本。 |
| `--check` | 检查更新的发布。npm、项目和源码安装询问配置的 npm 注册表。独立安装改为询问 GitHub releases（见下文）。 |

**输出**

对于全局 npm 安装：

```text
OpenSpec 1.13.2 (npm, global)
```

安装范围是 `global`、`project`、`temporary`（用于 npx 之类的临时运行器）、`source`（用于检出）或 `standalone`（用于[独立安装](../start/installation.md#install)）。OpenSpec 省略它无法识别的细节而不是猜测。

`--json` 把未知细节保留为显式 `null` 值：

```json
{
  "schemaVersion": 1,
  "version": "1.13.2",
  "install": {
    "location": "/opt/homebrew/lib/node_modules/@fission-ai/openspec",
    "packageManager": "npm",
    "scope": "global"
  }
}
```

使用 `--check` 时，可用更新添加最新版本和命令（当 OpenSpec 能为该安装识别安全命令时）：

```text
OpenSpec 1.13.2 (npm, global)
Update available: 1.14.0
  npm install -g @fission-ai/openspec@latest
```

```json
{
  "schemaVersion": 1,
  "version": "1.13.2",
  "install": {
    "location": "/opt/homebrew/lib/node_modules/@fission-ai/openspec",
    "packageManager": "npm",
    "scope": "global"
  },
  "update": {
    "status": "available",
    "latest": "1.14.0",
    "command": "npm install -g @fission-ai/openspec@latest",
    "canSelfUpgrade": true
  }
}
```

更新状态值：

| 状态 | 含义 |
|---|---|
| `available` | 可以安装比正在运行的版本更新的安全版本。 |
| `current` | 检查完成且未发现更新版本。 |
| `disabled` | 设置了 `OPENSPEC_NO_UPDATE_CHECK`，或（仅 npm 安装）注册表覆盖被拒绝。`latest` 为 `null`。 |
| `offline` | 注册表或 GitHub 不可用、拒绝请求（例如速率限制），或返回不可用的响应。`latest` 为 `null`。 |

对于独立安装，更新命令是 `openspec install`，检查匹配该命令能获取的内容：GitHub 上附有 `SHA256SUMS` 的最新稳定发布。几分钟前发布但文件尚未附加的发布不会被提供。npm 注册表设置不适用于此检查。

因为 `--check` 是显式请求，即使遥测关闭（`DO_NOT_TRACK`、`OPENSPEC_TELEMETRY=0`、`telemetry.enabled: false`）且在 CI 中它也会运行。只有 `OPENSPEC_NO_UPDATE_CHECK`，或（对于 npm 安装）被拒绝的非 HTTPS 注册表覆盖会关闭它。`openspec update` 中的后台检查仍对所有这些保持关闭。禁用和离线的检查仍以 0 退出，因为更新可用性只是建议性的。此命令从不升级 OpenSpec；`canSelfUpgrade` 只报告现有 `openspec update` 路径是否能安全升级此副本。

**退出码**

- `0`：本地报告已打印，包括禁用或离线的更新检查。
- `1`：命令语法无效，例如不支持的 `--upgrade` 选项。

## openspec install

安装独立的 `openspec`。从 npm 或 Homebrew 安装运行它以切换，或从独立安装运行它以原地升级。

```bash
openspec install          # newest release
openspec install 1.15.0   # a specific release
```

它运行[安装脚本](../start/installation.md#install)，该脚本选择文件全部附加的最新发布和适合你机器的文件，并用该发布的 `SHA256SUMS` 校验它：

- **从包管理器**：安装到 `~/.local/bin`（Windows：`%LOCALAPPDATA%\Programs\openspec`）并打印移除旧副本的命令，例如 `npm uninstall -g @fission-ai/openspec`。它从不自己移除该副本。
- **从独立安装**：在其所在位置以自身名称替换正在运行的文件。

之后它说明 `openspec` 现在运行哪个副本，因为 PATH 上更早的包管理器副本会继续运行直到你移除它。

**参数**

| 参数 | 是什么 |
|---|---|
| `version` | 要安装的发布，如 `1.15.0`。可选；默认最新。 |

`OPENSPEC_INSTALL_DIR` 和 `OPENSPEC_INSTALL_NAME` 选择另一个文件夹或文件名。

**退出码**

- `0`：已安装。
- `1`：版本不是发布版本，或下载或安装失败。你当前的副本保持原样。

## openspec feedback

提交关于 OpenSpec 的反馈。

```bash
openspec feedback "Validate output is hard to scan"
openspec feedback "Archive fails on Windows" --body "Steps: init, propose, archive. Error: EPERM."
```

CLI 通过你的 `gh` CLI 把你的消息作为 GitHub issue 提交到 `Fission-AI/OpenSpec` 仓库。标题变为 `Feedback: <message>`。正文使用 bug 表单的标题：你的消息在 `What happened` 下，你的 `--body` 文本在 `Details` 下，以及一个 `Minimal steps to reproduce` 部分要求你添加步骤，因为 CLI 无法填写这些。页脚添加 CLI 版本、平台和时间戳。issue 获得 `feedback` 标签。如果仓库未定义该标签，CLI 不带它重试并说明。

**参数**

| 参数 | 是什么 |
|---|---|
| `message` | 单行摘要。成为 issue 标题。必需。 |

**选项**

| 标志 | 作用 |
|---|---|
| `--body <text>` | 添加到 issue 正文的较长描述。 |

**输出**

成功时：

```
✓ Feedback submitted successfully!
Issue URL: https://github.com/Fission-AI/OpenSpec/issues/1234
```

未安装 `gh` 或 `gh` 未登录时，不提交任何东西。CLI 在 `--- FORMATTED FEEDBACK ---` 标记之间打印你格式化的反馈，然后是一个链接，打开 bug 报告表单并填入标题、发生了什么（你的消息和 `--body` 文本）、CLI 版本和环境（平台和 Node 版本）。你在浏览器中完成表单的其余部分。未登录路径添加 `To auto-submit in the future: gh auth login`。

**退出码**

- `0`：issue 已创建，或手动提交回退已运行（没有 `gh`，或 `gh` 未登录）。
- `1`：未给出消息。
- `gh` 自己的代码：`gh` 在认证后失败（网络、速率限制、issues 被禁用）。CLI 先重印你的反馈和手动提交 URL。

## openspec completion

安装或生成 shell 补全。

```bash
openspec completion install        # detect your shell, install, wire up config
openspec completion generate zsh   # print the script to stdout
```

支持的 shell：`zsh`、`bash`、`fish`、`powershell`。每个子命令接受可选的 shell 参数。省略它时 CLI 从环境检测你的 shell。

| 子命令 | 作用 |
|---|---|
| `generate [shell]` | 把补全脚本打印到 stdout。 |
| `install [shell]` | 写入脚本并配置你的 shell 启动文件。 |
| `uninstall [shell]` | 移除脚本和配置块。 |

通过 Nix 安装时，补全已就位：flake 包在标准位置提供 Bash、Fish 和 Zsh 脚本，因此不需要 `install`（[安装](../start/installation.md#nix)）。

### openspec completion generate

打印脚本，不写任何东西。

```
#compdef openspec

# Zsh completion script for OpenSpec CLI
# Auto-generated - do not edit manually

_openspec() {
  local context state line
  typeset -A opt_args
...
```

### openspec completion install

写入脚本并编辑你的 shell 配置。配置编辑位于 `# OPENSPEC:START` 和 `# OPENSPEC:END` 标记之间。现有脚本先备份（`.backup-<timestamp>` 副本）。

| Shell | 脚本位置 | 编辑的配置 |
|---|---|---|
| zsh | `~/.zsh/completions/_openspec` | `$ZDOTDIR/.zshrc`（当 `ZDOTDIR` 是绝对路径时），否则 `~/.zshrc` |
| bash | `~/.local/share/bash-completion/completions/openspec` | `~/.bashrc` |
| fish | `~/.config/fish/completions/openspec.fish` | 无：fish 自动加载它。 |
| powershell | 你的 profile 旁的 `OpenSpecCompletion.ps1` | `$PROFILE` |

安装了 Oh My Zsh 时，脚本改为落在 `$ZSH_CUSTOM/completions/_openspec`（默认 `~/.oh-my-zsh/custom/completions/_openspec`）。

相对或 `~` 前缀的 `ZDOTDIR` 被忽略，改为编辑 `~/.zshrc`。脚本已是最新时再次运行 install 仍会把块添加到 zsh 读取的 `.zshrc`。

**选项**

| 标志 | 作用 |
|---|---|
| `--verbose` | 还打印安装路径、任何备份路径，以及编辑了哪个配置文件。 |

**输出**

```
✓ Completion script installed and .zshrc configured successfully

Restart your shell or run: exec zsh
```

### openspec completion uninstall

移除脚本和标记的配置块。它在触及你的配置之前询问（默认：否）。

对于 zsh，它清理 install 编辑的 `.zshrc`，以及当旧安装因 `ZDOTDIR` 在那里留下块时的 `~/.zshrc`。如果块无法移除，uninstall 命名该文件并以 1 退出。

**选项**

| 标志 | 作用 |
|---|---|
| `-y, --yes` | 跳过确认提示。 |

**输出**

```
✓ Completion script removed from /Users/you/.zsh/completions/_openspec. Removed OpenSpec configuration from ~/.zshrc
```

**退出码**

- `0`：脚本已生成、安装或移除。取消的 uninstall 也以 0 退出。
- `1`：shell 不受支持或未检测到，或安装或卸载步骤失败。

## openspec change

`show`、`list` 和 `validate` 的已弃用名词形式。每次运行都警告并指向动词优先的命令，然后仍运行：

```
Warning: The "openspec change ..." commands are deprecated. Prefer verb-first commands (e.g., "openspec list", "openspec validate --changes").
Warning: "openspec change list" is deprecated. Use "openspec list".
add-rate-limit
```

| 已弃用 | 改用 |
|---|---|
| `openspec change show <name>` | `openspec show <name>` |
| `openspec change list` | `openspec list` |
| `openspec change validate <name>` | `openspec validate <name>`（所有变更：`openspec validate --changes`） |

动词优先的部分记录这些标志。

## openspec spec

`show`、`list` 和 `validate` 的已弃用名词形式。每次运行都警告并指向动词优先的命令，然后仍运行：

```
Warning: The "openspec spec ..." commands are deprecated. Prefer verb-first commands (e.g., "openspec show", "openspec validate --specs").
api
```

| 已弃用 | 改用 |
|---|---|
| `openspec spec show <id>` | `openspec show <id>` |
| `openspec spec list` | `openspec list --specs` |
| `openspec spec validate <id>` | `openspec validate <id>`（所有规范：`openspec validate --specs`） |

动词优先的部分记录这些标志。
