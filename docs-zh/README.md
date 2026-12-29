# OpenSpec 文档

> [!WARNING]
> 这些页面是旧版文档，部分内容已经过时。最新文档位于 **[openspec.dev/docs](https://openspec.dev/docs)**（源码：[`docs-lab/`](../docs-lab/)）。

欢迎。这里是 OpenSpec 一切内容的家园。

OpenSpec 帮助你和你的 AI 编码助手**在写下任何代码之前就就"要构建什么"达成一致。** 你描述变更，AI 起草一份简短的 spec 和任务列表，你们双方查看同一份计划，然后工作才开始。再也不会出现做到一半才发现 AI 构建了错误东西的情况。

如果你只读两页，就读这两页：

1. [快速开始](getting-started.md)：安装、初始化，并交付你的第一个 change。
2. [命令如何工作](how-commands-work.md)：你实际在哪里输入 `/opsx:propose`（提示：在你的 AI 聊天中，而不是终端里）。几乎每个人都会在这里绊倒一次。

第二页比看起来更重要。OpenSpec 有两半：你在终端里运行的命令行工具，以及你交给 AI 助手的斜杠命令。分清哪个是哪个，能帮你避开最常见的困惑时刻。

> **最值得先养成的习惯：当你不确定要构建什么时，从 `/opsx:explore` 开始。** 它是一个无风险的思考伙伴，会阅读你的代码、权衡各种选项，并在写下任何代码之前把一个模糊的想法打磨成具体的计划。[先探索](explore.md)指南阐述了这一主张。

## 选择你的路径

**我是全新用户。** 从[快速开始](getting-started.md)开始，然后浏览[核心概念一览](overview.md)。当某处让你感到困惑时，[FAQ](faq.md) 和[术语表](glossary.md)就在旁边。

**我有问题但没有计划。** 这是常见情况，并且有专门的答案：[先探索](explore.md)。使用 `/opsx:explore` 在做出任何承诺之前与 AI 一起把它想清楚。

**我有一个庞大的现有代码库。** 你不需要为它全部编写文档。[在现有项目中使用 OpenSpec](existing-projects.md) 展示了如何在真实的棕地代码上起步，而不必试图煮沸整个海洋。

**我只想让它跑起来。** [安装](installation.md)，运行 `openspec init`，然后阅读[命令如何工作](how-commands-work.md)，让你的第一个斜杠命令落在正确的位置。或者把安装交给你的助手，使用 [AI 辅助安装提示词](installation.md#使用你的-ai-助手安装)。

**我通过示例学习。**[示例与配方](examples.md)页面从头到尾走查真实的 change：一个小功能、一个 bug 修复、一次重构、一次探索。

**AI 刚起草了一份计划——接下来呢？** 读它。[审查 change](reviewing-changes.md) 展示了在代价还低时发现走错方向的两分钟检查，而[编写好的 spec](writing-specs.md) 则说明了值得批准的计划由什么构成。

**我在团队中工作。**[团队中的 OpenSpec](team-workflow.md) 展示了 change 如何映射到分支和 pull request，以及队友如何在代码之前审查计划。

**我从旧工作流迁移过来。**[迁移指南](migration-guide.md) 解释了改了什么以及为什么，并承诺你现有的工作安然无恙。

**我想让它适配我团队的流程。**[自定义](customization.md) 涵盖项目配置、自定义 schema 和共享上下文。

**有东西坏了。**[故障排查](troubleshooting.md) 收集了人们实际遇到的失败及其修复方法。

## 完整地图

### 从这里开始

| 文档 | 它能给你什么 |
|-----|-------------------|
| [快速开始](getting-started.md) | 安装、初始化，并端到端运行你的第一个 change |
| [先探索](explore.md) | 在做出承诺之前使用 `/opsx:explore` 把想法想清楚 |
| [命令如何工作](how-commands-work.md) | 斜杠命令在哪里运行，"交互模式"是什么意思，终端与聊天的区别 |
| [核心概念一览](overview.md) | 一页纸上的完整心智模型：spec、change、delta、archive |
| [安装](installation.md) | npm、pnpm、yarn、bun、Nix，把安装交给 AI 助手的提示词，以及如何验证安装成功 |

### 日常使用

| 文档 | 它能给你什么 |
|-----|-------------------|
| [工作流](workflows.md) | 常见模式以及何时使用哪个命令 |
| [示例与配方](examples.md) | 真实 change 的完整走查，可直接复制粘贴 |
| [编写好的 spec](writing-specs.md) | 强有力的需求与场景长什么样，以及如何为 change 确定合适的规模 |
| [审查 change](reviewing-changes.md) | 在写下任何代码之前对草稿计划进行的两分钟检查 |
| [团队中的 OpenSpec](team-workflow.md) | change 如何融入分支、pull request 和审查 |
| [在现有项目中使用 OpenSpec](existing-projects.md) | 在大型棕地代码库上采用 OpenSpec |
| [编辑与迭代 change](editing-changes.md) | 更新产物、回退、协调手动编辑 |
| [命令](commands.md) | 每个 `/opsx:*` 斜杠命令的参考 |
| [CLI](cli.md) | 每个 `openspec` 终端命令的参考 |

### 深入理解

| 文档 | 它能给你什么 |
|-----|-------------------|
| [概念](concepts.md) | 对 spec、change、产物、schema 和 archive 的长篇解释 |
| [OPSX 工作流](opsx.md) | 为什么工作流是流动的而非阶段锁定的，以及架构深入剖析 |
| [术语表](glossary.md) | 所有术语集中定义在一处 |

### 让它成为你的

| 文档 | 它能给你什么 |
|-----|-------------------|
| [自定义](customization.md) | 项目配置、自定义 schema、共享上下文 |
| [多语言](multi-language.md) | 用英语以外的语言生成产物 |
| [支持的工具](supported-tools.md) | OpenSpec 集成的 30 多种 AI 工具，以及文件落在哪里 |
| [社区展示](community.md) | 用 OpenSpec 构建的以及为 OpenSpec 构建的项目和资源 |

### 需要帮助时

| 文档 | 它能给你什么 |
|-----|-------------------|
| [FAQ](faq.md) | 对人们最常问问题的快速回答 |
| [故障排查](troubleshooting.md) | 针对具体失败的具体修复 |
| [迁移指南](migration-guide.md) | 从旧工作流迁移到 OPSX |

### 跨仓库协作（beta）

| 文档 | 它能给你什么 |
|-----|-------------------|
| [Stores：用户指南](stores-beta/user-guide.md) | 当你的工作跨越仓库或团队时，在独立的仓库中规划 |
| [Agent 契约](agent-contract.md) | agent 驱动的机器可读 CLI 接口 |

## 三十秒版本

```text
1. Install        curl -fsSL https://raw.githubusercontent.com/Fission-AI/OpenSpec/main/scripts/binary/install.sh | sh
2. Initialize     cd your-project && openspec init
3. Explore        (in your AI chat)  /opsx:explore           ← optional, but a great habit
4. Propose        (in your AI chat)  /opsx:propose add-dark-mode
5. Build          (in your AI chat)  /opsx:apply
6. Archive        (in your AI chat)  /opsx:archive
```

步骤 1 和 2 在你的终端中进行（Windows 或 npm 请参见[安装](installation.md)）。其余步骤在你的 AI 助手的聊天中进行。这个分工是唯一值得记住的事，[命令如何工作](how-commands-work.md) 详细解释了原因。步骤 3 是可选的，但在不确定时从 `/opsx:explore` 开始，是最值得养成的习惯。

## 还能在哪里获得帮助

- **Discord：**[discord.gg/YctCnvvshC](https://discord.gg/YctCnvvshC)，用于提问、分享想法和寻求帮助。
- **GitHub Issues：**[github.com/Fission-AI/OpenSpec/issues](https://github.com/Fission-AI/OpenSpec/issues)，用于报告 bug 和功能请求。
- **`openspec feedback "your message"`** 直接从终端发送反馈（它会打开一个 GitHub issue）。

在这些文档中发现了错误、过时或令人困惑的内容？那是一个 bug——请提交一个[文档 issue](https://github.com/Fission-AI/OpenSpec/issues/new?template=docs.yml)。
