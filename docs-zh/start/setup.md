# 设置你的项目

> 把 OpenSpec 添加到项目：运行 init、查看它写了什么，并进行调整。

## 选择 OpenSpec 存放位置

- **在你的仓库中（默认）**：规范和变更与它们描述的代码放在一起，并随代码一起版本化。本页其余部分遵循这条路径。
- **在存储中**：一个独立的规划仓库，由使用它的仓库共享，用于多仓库设置或完全把规划移出仓库。[存储（beta）](../multi-repo/stores.md) 涵盖了何时值得这样做以及如何设置。

## 初始化你的项目

安装 CLI 后（[安装](installation.md)），在项目根目录运行 init。在终端中：

```bash
cd <your-project>
openspec init
```

如果提示，选择你使用的编码工具。OpenSpec 会安装它们需要的技能。

**对设置脚本的破坏性变更。** 在 2.0 中，`openspec init --tools claude` 会把技能文件写入新仓库。现在它默认安装到机器上。如果你的脚本为队友或 CI 提交技能，请使用 `openspec init --scope project --tools claude`。

技能安装在本机上（默认）时：

```
OpenSpec Setup Complete

Created: Claude Code
7 skills in ~/.agents/skills/ for every project on this machine
Config: openspec/config.yaml (schema: spec-driven)
```

要把技能保留在仓库中，请改为运行 `openspec init --scope project`。以下是 Claude Code 的示例。

```
OpenSpec Setup Complete

Created: Claude Code
7 skills in .agents/skills/ (also in .claude/skills/)
Config: openspec/config.yaml (schema: spec-driven)
```

如果你的工具在 IDE 中运行，请重启它以便加载新技能。

重新运行 init 是安全的：

- 技能在项目中时，你已经设置过的工具会打印 `Refreshed` 而不是 `Created`。
- 选择新工具再次运行 init 会添加该工具。
- `--tools` 标志跳过选择器（[CLI 参考](../reference/cli.md)）。

### 迁移已有的 `project.md`

Init 不会把旧的 `openspec/project.md` 复制到 `config.yaml`。它会保留该文件并打印一个 AI 辅助的迁移请求。

在你的 AI 聊天中：

```
Review openspec/project.md and migrate its useful content to openspec/config.yaml.
Keep context concise: include only project-wide facts needed during artifact creation, apply, and archive.
Move artifact-specific guidance into rules for the matching artifacts.
Move guidance for apply or archive into the matching operations entry.
Leave out generic, outdated, or verbose material. Do not delete project.md.
```

检查 `config.yaml`，然后在准备好时删除 `project.md`。

## init 安装什么

每个项目在仓库根目录获得一个 `openspec/` 文件夹。技能的去向取决于你做的选择：

| | 在本机上 | 在此项目中 |
|---|---|---|
| 技能 | 主目录中的 `~/.agents/skills/` | 项目中的 `.agents/skills/` |
| 为读取自己文件夹的工具创建的链接 | 例如 `~/.claude/skills/` | 例如 `.claude/skills/` |
| 你提交什么 | `openspec/` | `openspec/`、技能和工具条目 |

本节其余部分描述项目安装。[为每个项目安装一次技能](#install-the-skills-once-for-every-project) 涵盖机器范围的安装。

Init 还会移除较早版本生成的命令文件，并保留你编辑过的任何文件。在 1.0 之前设置的项目还有更旧的遗留物：像 `.claude/commands/openspec/` 这样的文件夹，以及 `CLAUDE.md` 和 `AGENTS.md` 等文件中的 OpenSpec 标记块。交互式 init 会在移除前询问。使用 `--force`、`--tools` 或非交互式运行时，init 会直接移除而不询问，包括这些块内的任何修改，所以请先备份。

### `openspec/` 文件夹

每个 OpenSpec 产物都位于这里，在你项目的根目录。它看起来像这样：

```
openspec/
├── config.yaml     project settings and context for the AI
├── specs/          your specs (empty for now)
└── changes/        in-motion changes (empty for now)
    └── archive/    completed changes move here
```

[项目配置](../customize/project-config.md) 涵盖了 `config.yaml`。

### 工作流文件（技能）

这些是 OpenSpec 工作流，即你在工作中会使用的动作。以下是它们作为已安装技能的样子，位于共享的 `.agents/skills/` 文件夹中：

```
.agents/skills/
├── openspec/                      ask for anything; it picks the skill
├── openspec-explore/              think through an idea first
├── openspec-propose/              propose a change
├── openspec-apply-change/         implement a change's tasks
├── openspec-update-change/        revise a change's plan
├── openspec-sync-specs/           sync a change's spec updates into specs/
├── openspec-archive-change/       move a finished change to the archive
├── openspec-verify-change/        check the implementation matches the plan (not included by default)
└── openspec-bulk-archive-change/  archive several changes at once (not included by default)
```

这是默认集合和两个可选工作流，加上随每个配置档提供的 `openspec` 路由器。[配置档](../customize/profiles.md) 列出了全部十二个工作流。

每个技能只在这里写一次，无论你设置了多少工具。不读取 `.agents/skills/` 的工具（Claude Code、Kiro 等）会在自己的文件夹中获得指向每个技能的链接，例如 `.claude/skills/openspec-propose`。Windows 上的项目安装使用 Git 可以带到另一个检出目录的副本。[支持的工具](../reference/supported-tools.md#where-skills-go) 展示了布局以及哪些工具会获得链接。

每个工作流都是一个**技能**：当你请求工作时智能体会拾取的指令，或你按名称调用的指令（Claude Code 中为 `/openspec-apply-change`，Codex 中为 `$openspec-apply-change`）。[支持的工具](../reference/supported-tools.md#support-matrix) 展示了每个工具的写法。

OpenSpec 1.x 还会为每个工作流写一个命令文件（`/opsx:apply`）。OpenSpec 2.0 只安装技能。[升级到 2.0](../help/upgrade-to-2.md) 涵盖了有哪些变化。

#### 更改安装内容

交互式选择器更改工作流集合（[配置档](../customize/profiles.md)）。在终端中：

```bash
openspec config profile
```

对"Apply changes to this project now?"回答 yes 会立即应用。其他项目会在下一次 `openspec update` 时采用。该设置是全局的，按机器生效。

#### Claude Code 不显示工作流

Claude Code 从 `.claude/skills/openspec-*` 加载 OpenSpec 技能，这些链接指向 `.agents/skills/openspec-*`。如果它们缺失，请刷新项目。在终端中：

```bash
openspec update
```

重启 Claude Code，然后在其聊天中运行 `/openspec-propose`。如果只缺少部分工作流，请[更改你的配置档](../customize/profiles.md#expanding-the-set-optional-workflows)。

### 为每个项目安装一次技能

新项目使用你机器上的技能。要之后添加工具，运行：

```bash
openspec init --scope global --tools claude
```

运行 `openspec update` 为你的[工作流配置档](../customize/profiles.md)刷新技能。如果你降级 CLI，update 会安装该版本的指令。

#### 把已有项目移到全局技能

1. 保存对内置技能的任何修改，并把你在内置技能文件夹中添加的任何文件移出：update 会整体替换这些文件夹。把团队指导放在 `openspec/config.yaml` 的 `rules` 或 `context` 下，或给自定义技能起自己的名字。
2. 运行 `openspec init --scope global` 把技能安装到你的机器上并移除仓库副本。
3. 提交这些移除和任何配置修改。拉取后，队友运行 `openspec update` 并遵循提示。

为 GitHub 托管的 Copilot 智能体保留项目技能。它可以读取已提交的文件，但无法读取你的主目录。只运行 `openspec validate` 的 CI 任务不需要技能。对于安装它们的任务，见 [OPENSPEC_SKILLS_SCOPE](../reference/configuration/environment-variables.md#openspec_skills_scope)。

设置完成。[快速开始](quickstart.md) 从这里带你完成第一个变更。
