# 升级到 2.0

> OpenSpec 2.0 有哪些变化，以及如何迁移项目。

已经在 2.0 上了？[升级到 2.1](upgrade-to-2-1.md) 是你需要的简短页面。

要从 1.x 升级，请更新 CLI，然后在每个项目中运行 `openspec update`。OpenSpec 会刷新内置技能并移除旧的生成命令。它会保留你编辑过的命令文件。

> [!WARNING]
> `update` 会整体替换 `.agents/skills/` 中的每个内置技能文件夹，且不保留副本。你在其中所做的修改以及添加的任何文件都会被无声删除。请先保存它们：[你自定义过的技能](#skills-you-customized)。`openspec update --dry-run` 会显示将发生哪些变化。

## 有哪些变化

| | 1.x | 2.0 |
|---|---|---|
| 技能存放位置 | 每个工具自己的文件夹中有一份副本 | `.agents/skills/` 中有一份，并为需要的工具创建链接 |
| 命令文件（`/opsx:propose`） | 与技能一起安装 | 已移除。请使用技能，它们做同样的事 |
| `delivery` 设置 | 技能、命令或两者 | 已废弃：一切都是技能 |
| Amazon Q Developer | 提示文件和技能 | 已废弃：它无法加载技能。`update` 会移除它的 OpenSpec 文件；请改用 Kiro |

[支持的工具](../reference/supported-tools.md#where-skills-go) 展示了新的布局以及哪些工具会获得链接。

## 升级项目

先提交你的工作，以便可以回退。该提交也是你在 `.agents/skills/` 中某个技能内所做修改的唯一副本。`git stash` 无法保存升级本身，因为 git 无法暂存一个变成了链接的文件夹。

**1. 更新 CLI**，按你当初安装的方式进行（[更新](../start/installation.md#updating)）。

**2. 在每个项目中运行 update。** 在终端中：

```bash
openspec update
```

在终端中它会询问把技能保存在哪里。[升级到 2.1](upgrade-to-2-1.md) 涵盖了两种回答。

**3. 提交结果。**

再次运行 `update` 不会有任何变化。

## update 会做什么

- **项目技能**：安装器写入 `.agents/skills/`，并把每个技能放到所选工具能读取的位置。在 Windows 上它使用副本。
- **旧的技能副本**：较早版本写入各工具文件夹的副本会被移除。
- **命令文件**：较早版本生成的命令文件会被移除。
- **你编辑过的旧命令**：update 会保留它们并列出以供检查。
- **OpenSpec 安装的技能**：就地刷新，与每个 1.x 更新一样。其中的修改会被替换。
- **链接**：绝不会跟随到项目之外。
- **全局技能**：仅当项目使用全局技能时才更新。
- **项目之外的其他变化**：`update` 可能会修改你的全局配置和已知项目列表。只有在使用 `--force` 或经你确认时，它才会移除 `~/.codex/prompts/` 中的旧 OpenSpec 提示。

## 旧命令及其对应技能

每个 1.x 命令都有一个指令相同的技能：

| 1.x 命令 | 2.0 技能 |
|---|---|
| `/opsx:propose` | `openspec-propose` |
| `/opsx:explore` | `openspec-explore` |
| `/opsx:apply` | `openspec-apply-change` |
| `/opsx:update` | `openspec-update-change` |
| `/opsx:sync` | `openspec-sync-specs` |
| `/opsx:archive` | `openspec-archive-change` |
| `/opsx:new` | `openspec-new-change` |
| `/opsx:continue` | `openspec-continue-change` |
| `/opsx:ff` | `openspec-ff-change` |
| `/opsx:verify` | `openspec-verify-change` |
| `/opsx:bulk-archive` | `openspec-bulk-archive-change` |
| `/opsx:onboard` | `openspec-onboard` |

你也可以直接提出工作请求（"propose a change to add dark mode"）。要按名称调用技能，在 Claude Code 和大多数其他工具中输入 `/openspec-propose`，在 Codex 中输入 `$openspec-propose`。[支持的工具](../reference/supported-tools.md#support-matrix) 列出了每个工具的写法。

## 你编辑过的命令文件

`update` 只移除与 OpenSpec 生成内容一致的命令文件。它会保留你修改过的文件并列出：

```
Kept 1 command file that does not match what OpenSpec generated (likely edited):
  .claude/commands/opsx/apply.md
Move anything worth keeping into the skill, then delete by hand.
```

你的工具可能仍会把保留的文件显示为命令。把需要的内容移走后即可删除它。

在 1.0 之前设置的项目有更旧的文件，例如 `.claude/commands/openspec/`。当它们与较早版本相比未发生变化时，`update` 会直接移除而不询问。否则它会先询问，非交互式运行则不会动它们。使用 `--force` 时它会直接移除，无论是否编辑过，所以请先备份。

## 你自定义过的技能

在更新前保存对内置技能的修改，以及你在内置技能文件夹中添加的任何文件。OpenSpec 会用你当前 CLI 版本的指令替换这些文件夹。

要让自定义内容在更新后保留，请把它放在 `update` 不会写入的地方：

- **项目指令**：`openspec/config.yaml` 中的 `context` 和 `rules` 可以在不编辑技能的情况下把你的指令交给智能体（[项目配置](../customize/project-config.md)）。
- **你自己的技能**：使用与任何内置技能都不同的名称，例如 `.agents/skills/team-propose/`。`update` 永远不会碰它。

## 为已提交的链接设置 Windows

这些链接像其他文件一样被提交。Windows 上的队友需要两项设置才能把它们检出为链接：

**1. 在 git 中启用链接。** 在终端中：

```bash
git config --global core.symlinks true
```

或者用 `git clone -c core.symlinks=true <url>` 克隆。

**2. 打开开发者模式**（Windows 设置中），以便可以创建链接。

没有这些设置，每个链接会被检出为一个小文本文件。`openspec update` 会用技能的普通副本替换它。

## 链接 OpenSpec 不支持的另一个工具

大多数工具直接读取 `.agents/skills/`。如果你的工具只读取自己的文件夹，[链接另一个工具](../reference/supported-tools.md#link-another-tool) 展示了把它指向共享副本的那一条命令。

## 使用混合版本的团队

在把仓库切换到全局技能之前，先升级团队的 CLI。较早的 CLI 只理解项目级技能。如果队友用不同版本操作同一套已安装技能，每次更新都会恢复该 CLI 自己版本的指令。

## 你已经全局安装的技能

**用 `npx skills add` 安装了官方技能？** 保留该安装并运行 `openspec update`。它会为你的配置档刷新内置工作流。

**手动设置了全局技能？** 保存所有修改，并把自定义技能移到各自的名称下。在切换前移除你从仓库指向主目录的任何链接。使用 `openspec init --scope global --tools <id>` 来设置该工具支持的路径。

## 继续使用 1.x

你不必现在就升级。1.x 会继续照常工作。按你当初安装的方式固定版本。

在 npm 上，在终端中：

```npm
npm install -g @fission-ai/openspec@1
```

使用独立安装时，指定版本（[安装选项](../start/installation.md#install-options)）：

```bash
curl -fsSL https://openspec.dev/cli/install.sh | OPENSPEC_VERSION=v1.17.0 sh
```

在 Windows 上（PowerShell）：

```powershell
$env:OPENSPEC_VERSION = 'v1.17.0'
irm https://openspec.dev/cli/install.ps1 | iex
```

当 `openspec update` 提议升级 CLI 时，拒绝即可。要停止该提议，设置 `OPENSPEC_NO_UPDATE_CHECK=1`。
