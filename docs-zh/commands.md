# 命令

这是 OpenSpec 斜杠命令的参考。这些命令在你的 AI 编码助手的聊天界面中调用（例如 Claude Code、Cursor、Devin Desktop）。

关于工作流模式以及何时使用每条命令，请参见[工作流](workflows.md)。关于 CLI 命令，请参见 [CLI](cli.md)。

这些页面使用 `/opsx:<command>` 作为规范名称。某些工具的拼写不同 —— Cursor 和 GitHub Copilot 注册 `/opsx-propose`，Codex 使用 `$openspec-propose` —— 因此请查看[如何调用](supported-tools.md#如何调用)以了解你的工具。OpenSpec 生成的文件已经使用了正确的形式。

## 快速参考

### 默认快速路径（`core` profile）

| 命令 | 用途 |
|---------|---------|
| `/opsx:propose` | 一步创建 change 并生成规划产物 |
| `/opsx:explore` | 在确定 change 之前梳理想法 |
| `/opsx:apply` | 实现 change 中的任务 |
| `/opsx:update` | 修订 change 的规划产物并保持它们一致 |
| `/opsx:sync` | 将 delta spec 合并到主 spec |
| `/opsx:archive` | 归档已完成的 change |

### 扩展工作流命令（自定义工作流选择）

| 命令 | 用途 |
|---------|---------|
| `/opsx:new` | 启动新的 change 脚手架 |
| `/opsx:continue` | 根据依赖创建下一个产物 |
| `/opsx:ff` | 快进：一次性创建所有规划产物 |
| `/opsx:verify` | 校验实现与产物是否一致 |
| `/opsx:bulk-archive` | 一次性归档多个 change |
| `/opsx:onboard` | 完整工作流的引导式教程 |

默认全局 profile 是 `core`。要启用扩展工作流命令，请运行 `openspec config profile`，选择工作流，然后在项目中运行 `openspec update`。

---

## 命令参考

### `/opsx:propose`

一步创建新的 change 并生成规划产物。这是 `core` profile 中的默认起始命令。

**语法：**
```text
/opsx:propose [change-name-or-description]
```

**参数：**
| 参数 | 必需 | 描述 |
|----------|----------|-------------|
| `change-name-or-description` | 否 | kebab-case 名称或自然语言的 change 描述 |

**它做什么：**
- 创建 `openspec/changes/<change-name>/`
- 生成实现之前所需的产物（对于 `spec-driven`：proposal、specs、design、tasks）
- 当 change 准备好进行 `/opsx:apply` 时停止

**示例：**
```text
You: /opsx:propose add-dark-mode

AI:  Created openspec/changes/add-dark-mode/
     ✓ proposal.md
     ✓ specs/ui/spec.md
     ✓ design.md
     ✓ tasks.md
     Ready for implementation. Run /opsx:apply.
```

**提示：**
- 用于最快的端到端路径
- 如果你想要逐步控制产物，请启用扩展工作流并使用 `/opsx:new` + `/opsx:continue`

---

### `/opsx:explore`

> **不确定时从这里开始。** Explore 是一个无风险的思考伙伴：它读取你的代码库、比较选项，并在写入任何代码之前将模糊的想法打磨成具体的计划。它随默认 profile 一起提供。完整案例和更多示例请参见[先探索](explore.md)指南。

在确定 change 之前梳理想法、调查问题并澄清需求。

**语法：**
```
/opsx:explore [topic]
```

**参数：**
| 参数 | 必需 | 描述 |
|----------|----------|-------------|
| `topic` | 否 | 你想探索或调查的内容 |

**它做什么：**
- 开启无需结构的探索性对话
- 调查代码库以回答问题
- 比较选项和方法
- 创建可视化图表以澄清思路
- 在你要求时，或你同意它的提议时捕获探索结果：用 `openspec new change` 创建 change 脚手架并写入你指定的规划产物，或更新已有 change 的产物
- 当洞察成形时，可以过渡到 `/opsx:propose`（默认）或 `/opsx:new`（扩展工作流）

**示例：**
```text
You: /opsx:explore

AI:  What would you like to explore?

You: How should we handle authentication for the mobile app?

AI:  Let me investigate your current auth setup...
     [Analyzes codebase]

     I see you're using session-based auth for the web app.
     For mobile, we have three main options:

     1. JWT tokens (stateless, works offline)
     2. OAuth2 (if you need third-party login)
     3. Extend current sessions (simpler, but requires connectivity)

     Your API already has CORS configured. Which direction interests you?

You: Let's go with JWT.

AI:  That's a decision worth keeping. Want me to start a change called
     add-jwt-auth? Just the change folder, nothing else yet.

You: Yes.

AI:  Started openspec/changes/add-jwt-auth/. Say the word and I'll
     write the proposal, specs, and tasks from what we just worked out.
```

**提示：**
- 当需求不明确或需要调查时使用
- 它绝不写代码，除非你要求或同意它的提议，否则不写任何其他内容
- 适合在决定之前比较多种方法
- 可以读取文件并搜索代码库

---

### `/opsx:new`

启动新的 change 脚手架。创建 change 文件夹并等待你用 `/opsx:continue` 或 `/opsx:ff` 生成产物。

此命令属于扩展工作流集合（不包含在默认 `core` profile 中）。

**语法：**
```
/opsx:new [change-name] [--schema <schema-name>]
```

**参数：**
| 参数 | 必需 | 描述 |
|----------|----------|-------------|
| `change-name` | 否 | change 文件夹的名称（未提供时会提示） |
| `--schema` | 否 | 要使用的工作流 schema（默认：来自配置或 `spec-driven`） |

**它做什么：**
- 创建 `openspec/changes/<change-name>/` 目录
- 在 change 文件夹中创建 `.openspec.yaml` 元数据文件
- 显示第一个可供创建的产物模板
- 如果未提供，则提示输入 change 名称和 schema

**创建的内容：**
```
openspec/changes/<change-name>/
└── .openspec.yaml    # Change metadata (schema, created date)
```

**示例：**
```
You: /opsx:new add-dark-mode

AI:  Created openspec/changes/add-dark-mode/
     Schema: spec-driven

     Ready to create: proposal
     Use /opsx:continue to create it, or /opsx:ff to create all artifacts.
```

**提示：**
- 使用描述性名称：`add-feature`、`fix-bug`、`refactor-module`
- 避免通用名称如 `update`、`changes`、`wip`
- schema 也可以在项目配置（`openspec/config.yaml`）中设置

---

### `/opsx:continue`

在依赖链中创建下一个产物。一次创建一个产物以实现增量进展。

**语法：**
```
/opsx:continue [change-name]
```

**参数：**
| 参数 | 必需 | 描述 |
|----------|----------|-------------|
| `change-name` | 否 | 要继续的 change（未提供时从上下文推断） |

**它做什么：**
- 查询产物依赖图
- 显示哪些产物已就绪、哪些被阻塞
- 创建第一个就绪的产物
- 读取依赖文件以获取上下文
- 显示创建后有哪些产物可用

**示例：**
```
You: /opsx:continue

AI:  Change: add-dark-mode

     Artifact status:
     ✓ proposal    (done)
     ◆ specs       (ready)
     ◆ design      (ready)
     ○ tasks       (blocked - needs: specs, design)

     Creating specs...

     [Reads proposal.md, creates specs based on requirements]

     ✓ Created openspec/changes/add-dark-mode/specs/ui/spec.md

     Now available: design
     Run /opsx:continue to create the next artifact.
```

**提示：**
- 当你想在继续之前审查每个产物时使用
- 适合需要控制的复杂 change
- 多个产物可能同时变为就绪
- 你可以在继续之前编辑已创建的产物

---

### `/opsx:ff`

快进产物创建。一次性创建所有规划产物。

**语法：**
```
/opsx:ff [change-name]
```

**参数：**
| 参数 | 必需 | 描述 |
|----------|----------|-------------|
| `change-name` | 否 | 要快进的 change（未提供时从上下文推断） |

**它做什么：**
- 按依赖顺序创建所有产物
- 通过 todo 列表跟踪进度
- 当所有 `apply-required` 产物完成时停止
- 在创建下一个产物之前读取每个依赖

**示例：**
```
You: /opsx:ff add-dark-mode

AI:  Fast-forwarding add-dark-mode...

     ✓ Creating proposal.md
     ✓ Creating specs/ui/spec.md
     ✓ Creating design.md
     ✓ Creating tasks.md

     All planning artifacts complete!
     Ready for implementation. Run /opsx:apply to begin.
```

**提示：**
- 当你要构建的内容有清晰图景时使用
- 对于直接的 change 比 `/opsx:continue` 更快
- 之后你仍然可以编辑产物
- 适合中小型功能

---

### `/opsx:apply`

实现 change 中的任务。遍历任务列表，编写代码并勾选条目。

**语法：**
```
/opsx:apply [change-name]
```

**参数：**
| 参数 | 必需 | 描述 |
|----------|----------|-------------|
| `change-name` | 否 | 要实现哪个 change（未提供时从上下文推断） |

**它做什么：**
- 读取 `tasks.md` 并识别未完成的任务
- 逐个处理任务
- 根据需要编写代码、创建文件、运行测试
- 用复选框 `[x]` 标记任务完成

**示例：**
```
You: /opsx:apply

AI:  Implementing add-dark-mode...

     Reading tasks.md:
     - [ ] 1.1 Create ThemeContext
     - [ ] 1.2 Add CSS custom properties
     - [ ] 1.3 Implement localStorage persistence

     Working on 1.1: Create ThemeContext...
     [Creates src/context/ThemeContext.tsx]

     ✓ 1.1 Complete

     Working on 1.2: Add CSS custom properties...
     [Updates src/styles/globals.css]

     ✓ 1.2 Complete
     ...
```

**提示：**
- 如果中断，可以从上次离开的地方继续
- 通过指定 change 名称用于并行 change
- 完成状态在 `tasks.md` 复选框中跟踪

---

### `/opsx:update`

修订 change 的现有规划产物并保持它们彼此一致。仅限规划产物 —— 它绝不编辑代码。

**语法：**

```text
/opsx:update [change-name]
```

**参数：**

| 参数 | 必需 | 描述 |
|----------|----------|-------------|
| `change-name` | 否 | 要更新哪个 change（未提供时从上下文推断） |

**它做什么：**

- 通过 `openspec status --change <name> --json` 读取 change 的产物
- 应用你请求的修订，或在你未指定时审查产物中的矛盾
- 以任意方向协调其他现有产物（design 的编辑可能反向波及 proposal）
- 在写入前逐个产物与你确认每次编辑
- 最后推荐下一步：`/opsx:continue`（未开始的产物）、`/opsx:apply`（将修订后的计划带入代码）或 `/opsx:archive`（全部完成）

**缺失文件：**

- 对于像 `specs/**/*.md` 这样至少有一个现有文件的 glob 产物，update 可以提议缺失的配套文件。它使用 schema 的指令，并在创建前要求你确认具体路径。
- 尚无文件的产物留给 `/opsx:continue`。有意跳过的产物保持不动。
- 新文件必须留在 change 目录内。如果文件在创建前出现在已确认的路径上，update 会停止而不是覆盖它。

**示例：**

```text
You: /opsx:update add-dark-mode - we're storing the theme in a cookie now, not localStorage

AI:  Reading add-dark-mode artifacts...

     The design references localStorage in two places; tasks 1.3 covers
     localStorage persistence; the proposal doesn't mention storage.

     Proposed revisions:
     1. design.md - swap localStorage decision for cookie storage
     2. tasks.md - reword task 1.3 to cookie persistence

     Apply revision 1? (design.md)
```

**提示：**

- 它不会启动没有现有文件的产物。为此请启用 `/opsx:continue`，或在该可选工作流未安装时使用 `openspec status` 和 `openspec instructions`。
- 如果 change 已经实现，请接着运行 `/opsx:apply` 使代码与修订后的计划一致
- 如果你的修订改变了 change 的*意图*，请改为用新的 change 重新开始（参见[何时更新 vs. 重新开始](opsx.md#何时更新-vs-重新开始)）

---

### `/opsx:verify`

校验实现是否与你的 change 产物一致。检查完整性、正确性和一致性。

**语法：**
```
/opsx:verify [change-name]
```

**参数：**
| 参数 | 必需 | 描述 |
|----------|----------|-------------|
| `change-name` | 否 | 要校验哪个 change（未提供时从上下文推断） |

**它做什么：**
- 检查实现质量的三个维度
- 在代码库中搜索实现证据
- 报告归类为 CRITICAL、WARNING 或 SUGGESTION 的问题
- 不阻塞归档，但会暴露问题

**校验维度：**

| 维度 | 校验内容 |
|-----------|-------------------|
| **完整性** | 所有任务完成、所有需求实现、场景覆盖 |
| **正确性** | 实现符合 spec 意图、边界情况已处理 |
| **一致性** | 设计决策反映在代码中、模式一致 |

**示例：**
```
You: /opsx:verify

AI:  Verifying add-dark-mode...

     COMPLETENESS
     ✓ All 8 tasks in tasks.md are checked
     ✓ All requirements in specs have corresponding code
     ⚠ Scenario "System preference detection" has no test coverage

     CORRECTNESS
     ✓ Implementation matches spec intent
     ✓ Edge cases from scenarios are handled
     ✓ Error states match spec definitions

     COHERENCE
     ✓ Design decisions reflected in code structure
     ✓ Naming conventions consistent with design.md
     ⚠ Design mentions "CSS variables" but implementation uses Tailwind classes

     SUMMARY
     ─────────────────────────────
     Critical issues: 0
     Warnings: 2
     Ready to archive: Yes (with warnings)

     Recommendations:
     1. Add test for system preference detection
     2. Update design.md to reflect Tailwind usage, or refactor to use CSS variables
```

**提示：**
- 在归档前运行以尽早捕获不匹配
- 警告不阻塞归档，但指示潜在问题
- 适合在提交前审查 AI 的工作
- 可以揭示产物与实现之间的漂移

---

### `/opsx:sync`

**可选命令。** 将 change 的 delta spec 合并到主 spec。归档会在需要时提示同步，因此你通常不需要手动运行它。

**语法：**
```
/opsx:sync [change-name]
```

**参数：**
| 参数 | 必需 | 描述 |
|----------|----------|-------------|
| `change-name` | 否 | 要同步哪个 change（未提供时从上下文推断） |

**它做什么：**
- 从 change 文件夹读取 delta spec
- 解析 ADDED/MODIFIED/REMOVED/RENAMED 部分
- 将更改合并到主 `openspec/specs/` 目录
- 保留 delta 中未提及的现有内容
- 不归档 change（保持活动）

**示例：**
```text
You: /opsx:sync

AI:  Syncing add-dark-mode delta specs...

     Reading: openspec/changes/add-dark-mode/specs/ui/spec.md
     Target:  openspec/specs/ui/spec.md

     Changes to apply:
     ✓ ADDED: Theme Selection requirement (2 scenarios)
     ✓ ADDED: Accessibility requirement (1 scenario)

     Merging...
     ✓ openspec/specs/ui/spec.md updated

     Change remains active. Run /opsx:archive when ready to complete.
```

**何时手动使用：**

| 场景 | 使用 sync？ |
|----------|-----------|
| 长期运行的 change，希望在归档前让 spec 进入主 spec | 是 |
| 多个并行 change 需要更新后的基础 spec | 是 |
| 希望单独预览/审查合并 | 是 |
| 快速 change，直接归档 | 否（归档会处理） |

**提示：**
- Sync 是智能的，不是复制粘贴
- 可以向现有需求添加场景而不重复
- 同步后 change 保持活动（未归档）
- 大多数用户永远不需要直接调用它 —— 归档会在需要时提示

---

### `/opsx:archive`

归档已完成的 change。完成 change 并将其移动到归档文件夹。

**语法：**
```
/opsx:archive [change-name]
```

**参数：**
| 参数 | 必需 | 描述 |
|----------|----------|-------------|
| `change-name` | 否 | 要归档哪个 change（未提供时从上下文推断） |

**它做什么：**
- 检查产物完成状态
- 检查任务完成情况（未完成时警告）
- 如果尚未同步，提供同步 delta spec 的选项
- 将 change 文件夹移动到 `openspec/changes/archive/YYYY-MM-DD-<name>/`
- 保留所有产物以供审计追踪

**示例：**
```text
You: /opsx:archive

AI:  Archiving add-dark-mode...

     Artifact status:
     ✓ proposal.md exists
     ✓ specs/ exists
     ✓ design.md exists
     ✓ tasks.md exists (8/8 tasks complete)

     Delta specs: Not yet synced
     → Sync now? (recommended)

You: Yes

AI:  ✓ Synced specs to openspec/specs/ui/spec.md
     ✓ Moved to openspec/changes/archive/2025-01-24-add-dark-mode/

     Change archived successfully.
```

**提示：**
- 归档不会因未完成的任务而阻塞，但会警告
- delta spec 可以在归档期间或之前同步
- 已归档的 change 会被保留以供历史查阅
- 先使用 `/opsx:verify` 捕获问题

---

### `/opsx:bulk-archive`

一次性归档多个已完成的 change。处理 change 之间的 spec 冲突。

**语法：**
```
/opsx:bulk-archive [change-names...]
```

**参数：**
| 参数 | 必需 | 描述 |
|----------|----------|-------------|
| `change-names` | 否 | 要归档的特定 change（未提供时会提示选择） |

**它做什么：**
- 列出所有已完成的 change
- 在归档前校验每个 change
- 检测跨 change 的 spec 冲突
- 通过检查实际实现的内容来解决冲突
- 按时间顺序归档

**示例：**
```
You: /opsx:bulk-archive

AI:  Found 3 completed changes:
     - add-dark-mode (8/8 tasks complete)
     - fix-login-bug (3/3 tasks complete)
     - update-footer (2/2 tasks complete)

     Checking for spec conflicts...
     ⚠ add-dark-mode and update-footer both touch specs/ui/

     Inspecting codebase to resolve...
     Both changes are implemented. Will merge in chronological order:
     1. add-dark-mode (created Jan 20)
     2. update-footer (created Jan 22)

     Archive all 3 changes?

You: Yes

AI:  ✓ Archived add-dark-mode
     ✓ Archived fix-login-bug
     ✓ Archived update-footer
     Specs merged: add-dark-mode → update-footer
```

**提示：**
- 适合并行工作流
- 冲突解决是 agent 式的（检查代码库）
- change 按创建顺序归档
- 在覆盖 spec 内容前会提示

---

### `/opsx:onboard`

通过完整的 OpenSpec 工作流进行引导式入门。使用你实际代码库的交互式教程。

**语法：**
```
/opsx:onboard
```

**它做什么：**
- 带解说地走完一个完整的工作流周期
- 扫描你的代码库寻找真实的改进机会
- 用真实产物创建一个实际的 change
- 实现实际工作（小型、安全的更改）
- 归档已完成的 change
- 在每一步发生时进行解释

**阶段：**
1. 欢迎和代码库分析
2. 寻找改进机会
3. 创建 change（`/opsx:new`）
4. 编写 proposal
5. 创建 specs
6. 编写 design
7. 创建 tasks
8. 实现任务（`/opsx:apply`）
9. 校验实现
10. 归档 change
11. 总结和后续步骤

**示例：**
```
You: /opsx:onboard

AI:  Welcome to OpenSpec!

     I'll walk you through the complete workflow using your actual codebase.
     We'll find something small to improve, create a proper change for it,
     implement it, and archive it.

     Let me scan your codebase for opportunities...

     [Analyzes codebase]

     I found a few things we could work on:
     1. Add input validation to the contact form
     2. Improve error messages in the auth flow
     3. Add loading states to async buttons

     Which interests you? (or suggest something else)
```

**提示：**
- 最适合学习工作流的新用户
- 使用真实代码，而非玩具示例
- 创建一个你可以保留或丢弃的真实 change
- 完成需要 15-30 分钟

---

## 各 AI 工具的命令语法

不同的 AI 工具使用略有不同的命令语法。请使用与你的工具匹配的格式：

| 你的工具的命令文件 | 语法示例 | 示例工具 |
|--------------------------|----------------|---------------|
| `.../commands/opsx/<id>.*` | `/opsx:propose`, `/opsx:apply` | Claude Code, Gemini CLI, Crush |
| `.../opsx-<id>.*` | `/opsx-propose`, `/opsx-apply` | Cursor, Devin Desktop, Copilot (IDE), Trae, Oh My Pi |
| 无 —— 仅 skill | `/openspec-propose`, `/openspec-apply-change` | CodeArts, ForgeCode, Hermes, MiniMax Code, Mistral Vibe, Zed Agent, 共享 `.agents` |
| 无 —— Kimi Code | `/skill:openspec-propose` | Kimi Code |
| 无 —— Codex CLI | `$openspec-propose` | Codex |

> **Devin Desktop vs Devin Local：** `.devin/workflows/opsx-*.md` 文件为 Devin Desktop 提供 `/opsx-propose`。Devin Local 没有工作流 —— 请使用 OpenSpec 写入 `.devin/skills/` 的 skill，例如 `/openspec-propose`，它们在两个 agent 上都能工作。

各工具的意图相同，但命令的呈现方式可能因集成而异。[如何调用](supported-tools.md#如何调用)列出了每个受支持的工具；此表仅展示每种形态的示例。

> **注意：** GitHub Copilot 命令（`.github/prompts/*.prompt.md`）仅在 IDE 扩展（VS Code、JetBrains、Visual Studio）中可用。GitHub Copilot CLI 目前不支持自定义提示文件 —— 详情和变通方法请参见[支持的工具](supported-tools.md)。

---

## 旧版命令

这些命令使用较旧的"一次性全部"工作流。它们仍然可用，但推荐使用 OPSX 命令。

| 命令 | 它做什么 |
|---------|--------------|
| `/openspec:proposal` | 一次性创建所有产物（proposal、specs、design、tasks） |
| `/openspec:apply` | 实现 change |
| `/openspec:archive` | 归档 change |

**何时使用旧版命令：**
- 使用旧工作流的现有项目
- 不需要增量创建产物的简单 change
- 偏好全有或全无的方式

**迁移到 OPSX：**
旧版 change 可以用 OPSX 命令继续。产物结构是兼容的。

---

## 故障排除

### "Change not found"

命令无法识别要处理哪个 change。

**解决方案：**
- 显式指定 change 名称：`/opsx:apply add-dark-mode`
- 检查 change 文件夹是否存在：`openspec list`
- 确认你在正确的项目目录中

### "No artifacts ready"

所有产物要么已完成，要么被缺失的依赖阻塞。

**解决方案：**
- 运行 `openspec status --change <name>` 查看阻塞原因
- 检查所需产物是否存在
- 先创建缺失的依赖产物

### "Schema not found"

指定的 schema 不存在。

**解决方案：**
- 列出可用 schema：`openspec schemas`
- 检查 schema 名称的拼写
- 如果是自定义的，请创建该 schema：`openspec schema init <name>`

### 命令无法识别

AI 工具无法识别 OpenSpec 命令。

**解决方案：**
- 确保 OpenSpec 已初始化：`openspec init`
- 重新生成 skill：`openspec update`
- 检查 `.claude/skills/` 目录是否存在（对于 Claude Code）
- 重启你的 AI 工具以加载新的 skill

### 产物生成不正确

AI 创建了不完整或不正确的产物。

**解决方案：**
- 在 `openspec/config.yaml` 中添加项目上下文
- 添加按产物规则以提供具体指引
- 在 change 描述中提供更多细节
- 使用 `/opsx:continue` 而非 `/opsx:ff` 以获得更多控制

---

## 后续步骤

- [工作流](workflows.md) - 常见模式以及何时使用每条命令
- [CLI](cli.md) - 用于管理和校验的终端命令
- [自定义](customization.md) - 创建自定义 schema 和工作流
