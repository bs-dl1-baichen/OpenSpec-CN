# 迁移到 OPSX

本指南帮助你从旧版 OpenSpec 工作流过渡到 OPSX。迁移设计得平滑——你现有的工作会被保留，新系统提供更多灵活性。

## 有什么变化？

OPSX 用流畅的、基于动作的方法取代了旧的阶段锁定工作流。以下是关键转变：

| 方面 | 旧版 | OPSX |
|--------|--------|------|
| **命令** | `/openspec:proposal`、`/openspec:apply`、`/openspec:archive` | 默认：`/opsx:propose`、`/opsx:explore`、`/opsx:apply`、`/opsx:update`、`/opsx:sync`、`/opsx:archive`（扩展工作流命令可选） |
| **工作流** | 一次性创建所有产出物 | 增量创建或一次性创建——由你选择 |
| **回退** | 尴尬的阶段门 | 自然——随时更新任何产出物 |
| **自定义** | 固定结构 | Schema 驱动，完全可改造 |
| **配置** | 带标记的 `CLAUDE.md` + `project.md` | `openspec/config.yaml` 中的干净配置 |

**理念变化：** 工作不是线性的。OPSX 不再假装它是。

---

## 开始之前

### 你现有的工作是安全的

迁移过程在设计上考虑了保留：

- **`openspec/changes/` 中的活动 change** — 完全保留。你可以用 OPSX 命令继续它们。
- **已归档的 change** — 不受影响。你的历史保持完整。
- **`openspec/specs/` 中的主 spec** — 不受影响。这些是你的事实来源。
- **你在 CLAUDE.md、AGENTS.md 等中的内容** — 保留。只移除 OpenSpec 标记块；你写的一切都会留下。

### 什么会被移除

只有正在被替换的 OpenSpec 管理文件：

| 什么 | 为什么 |
|------|-----|
| 旧版斜杠命令目录/文件 | 被新的 skills 系统取代 |
| `openspec/AGENTS.md` | 过时的工作流触发器 |
| `CLAUDE.md`、`AGENTS.md` 等中的 OpenSpec 标记 | 不再需要 |

**按工具划分的旧版命令位置**（示例——你的工具可能不同）：

- Claude Code：`.claude/commands/openspec/`
- Cursor：`.cursor/commands/openspec-*.md`
- Devin Desktop，前身为 Windsurf：`.windsurf/workflows/openspec-*.md`
- Cline：`.clinerules/workflows/openspec-*.md`
- Roo：`.roo/commands/openspec-*.md`
- GitHub Copilot：`.github/prompts/openspec-*.prompt.md`（仅 IDE 扩展；Copilot CLI 不支持）
- Codex：OpenSpec 现在使用规范的 `.agents/skills/openspec-*` 路径。位于原 `.codex/skills` 路径下、由 OpenSpec 管理的 `SKILL.md` 文件仅在替代文件存在后才进行协调；自定义文件和存在差异的副本保持原样。如果未标记的 `.agents` 树已经包含 OpenSpec skills，OpenSpec 会保留其现有的 Codex（`$openspec-*`）或通用（`/openspec-*`）渲染，而不是从旧目录猜测。使用 `openspec init` 显式选择 `codex` 来切换所有权。旧版 prompt 清理仍然只针对 `$CODEX_HOME/prompts` 或 `~/.codex/prompts` 中 OpenSpec 允许列表中的文件名。
- 以及其他（Augment、Continue、Amazon Q 等）

迁移会检测你配置了哪些工具，并清理它们的旧版文件。

移除列表可能看起来很长，但这些都是 OpenSpec 最初创建的文件。你自己的内容永远不会被删除。

### 需要你注意的内容

有一个文件需要手动迁移：

**`openspec/project.md`** — 此文件不会被自动删除，因为它可能包含你编写的项目上下文。你需要：

1. 审查其内容
2. 将有用的上下文移到 `openspec/config.yaml`（见下面的指引）
3. 准备好后删除该文件

**我们为什么做这个改变：**

旧的 `project.md` 是被动的——agent 可能读它，也可能不读，可能忘记读过的内容。我们发现可靠性不一致。

新的 `config.yaml` 上下文会**主动注入到每个 OpenSpec 规划请求中**。这意味着当 AI 创建产出物时，你的项目约定、技术栈和规则始终存在。可靠性更高。

**权衡：**

由于上下文会被注入到每个请求中，你需要保持简洁。专注于真正重要的内容：
- 技术栈和关键约定
- AI 需要知道的非显而易见的约束
- 以前经常被忽略的规则

不要担心做到完美。我们仍在学习什么最有效，并且会在实验过程中改进上下文注入的工作方式。

---

## 运行迁移

`openspec init` 和 `openspec update` 都会检测旧版文件并引导你完成相同的清理过程。选择适合你情况的方式：

- 新安装默认使用 `core` profile（`propose`、`explore`、`apply`、`update`、`sync`、`archive`）。
- 迁移安装会在需要时写入 `custom` profile，以保留你之前安装的工作流。

### 使用 `openspec init`

如果你想添加新工具或重新配置已设置的工具，请运行此命令：

```bash
openspec init
```

init 命令会检测旧版文件并引导你完成清理：

```
Upgrading to the new OpenSpec

OpenSpec now uses agent skills, the emerging standard across coding
agents. This simplifies your setup while keeping everything working
as before.

Files to remove
No user content to preserve:
  • .claude/commands/openspec/
  • openspec/AGENTS.md

Files to update
OpenSpec markers will be removed, your content preserved:
  • CLAUDE.md
  • AGENTS.md

Needs your attention
  • openspec/project.md
    We won't delete this file. It may contain useful project context.

    The new openspec/config.yaml has a "context:" section for planning
    context. This is included in every OpenSpec request and works more
    reliably than the old project.md approach.

    Review project.md, move any useful content to config.yaml's context
    section, then delete the file when ready.

? Upgrade and clean up legacy files? (Y/n)
```

**当你回答是时会发生什么：**

1. 旧版斜杠命令目录被移除
2. 从 `CLAUDE.md`、`AGENTS.md` 等中剥离 OpenSpec 标记（你的内容保留）
3. `openspec/AGENTS.md` 被删除
4. 新 skills 安装到 `.claude/skills/`
5. 创建带有默认 schema 的 `openspec/config.yaml`

### 使用 `openspec update`

如果你只想迁移并将现有工具刷新到最新版本，请运行此命令：

```bash
openspec update
```

update 命令也会检测并清理旧版产出物，然后刷新生成的 skills/commands 以匹配你当前的 profile 和交付设置。

### 非交互式 / CI 环境

对于脚本化迁移：

```bash
openspec init --force --tools claude
```

`--force` 标志跳过提示并自动接受清理。

这包括清理全局 Codex prompt 目录中由 OpenSpec 管理的 Codex prompt 文件。清理只针对 OpenSpec 允许列表中的旧版 Codex prompt 文件名，仅在替代的 `.agents/skills/openspec-*` skills 存在后才移除它们，并保留所有其他文件。

---

## 将 project.md 迁移到 config.yaml

旧的 `openspec/project.md` 是一个用于项目上下文的自由格式 markdown 文件。新的 `openspec/config.yaml` 是结构化的，并且——关键的是——**注入到每个规划请求中**，因此当 AI 工作时你的约定始终存在。

### 之前（project.md）

```markdown
# Project Context

This is a TypeScript monorepo using React and Node.js.
We use Jest for testing and follow strict ESLint rules.
Our API is RESTful and documented in docs/api.md.

## Conventions

- All public APIs must maintain backwards compatibility
- New features should include tests
- Use Given/When/Then format for specifications
```

### 之后（config.yaml）

```yaml
schema: spec-driven

context: |
  Tech stack: TypeScript, React, Node.js
  Testing: Jest with React Testing Library
  API: RESTful, documented in docs/api.md
  We maintain backwards compatibility for all public APIs

rules:
  proposal:
    - Include rollback plan for risky changes
  specs:
    - Use Given/When/Then format for scenarios
    - Reference existing patterns before inventing new ones
  design:
    - Include sequence diagrams for complex flows
```

### 关键差异

| project.md | config.yaml |
|------------|-------------|
| 自由格式 markdown | 结构化 YAML |
| 一大块文本 | 分离的 context 和按产出物的 rules |
| 何时使用不明确 | Context 出现在所有产出物中；rules 仅出现在匹配的产出物中 |
| 无 schema 选择 | 显式的 `schema:` 字段设置默认工作流 |

### 保留什么，舍弃什么

迁移时要有所选择。问自己："AI 是否在*每个*规划请求中都需要这个？"

**适合放入 `context:` 的候选**
- 技术栈（语言、框架、数据库）
- 关键架构模式（monorepo、微服务等）
- 非显而易见的约束（"我们不能使用库 X，因为……"）
- 经常被忽略的关键约定

**改为移到 `rules:`**
- 产出物特定的格式（"在 spec 中使用 Given/When/Then"）
- 审查标准（"提案必须包含回滚计划"）
- 这些只出现在匹配的产出物中，让其他请求更轻量

**完全省略**
- AI 已经知道的通用最佳实践
- 可以总结的冗长解释
- 不影响当前工作的历史上下文

### 迁移步骤

1. **创建 config.yaml**（如果 init 尚未创建）：
   ```yaml
   schema: spec-driven
   ```

2. **添加你的上下文**（保持简洁——这会进入每个请求）：
   ```yaml
   context: |
     Your project background goes here.
     Focus on what the AI genuinely needs to know.
   ```

3. **添加按产出物的规则**（可选）：
   ```yaml
   rules:
     proposal:
       - Your proposal-specific guidance
     specs:
       - Your spec-writing rules
   ```

4. **删除 project.md**，一旦你移走了所有有用的内容。

**不要想太多。** 从要点开始并迭代。如果你注意到 AI 遗漏了重要内容，就添加它。如果上下文感觉臃肿，就精简它。这是一份活的文档。

### 需要帮助？使用这个 Prompt

如果你不确定如何提炼你的 project.md，请询问你的 AI 助手：

```
I'm migrating from OpenSpec's old project.md to the new config.yaml format.

Here's my current project.md:
[paste your project.md content]

Please help me create a config.yaml with:
1. A concise `context:` section (this gets injected into every planning request, so keep it tight—focus on tech stack, key constraints, and conventions that often get ignored)
2. `rules:` for specific artifacts if any content is artifact-specific (e.g., "use Given/When/Then" belongs in specs rules, not global context)

Leave out anything generic that AI models already know. Be ruthless about brevity.
```

AI 会帮助你识别什么是必要的、什么可以精简。

---

## 新命令

命令可用性取决于 profile：

**默认（`core` profile）：**

| 命令 | 用途 |
|---------|---------|
| `/opsx:propose` | 一步创建 change 并生成规划产出物 |
| `/opsx:explore` | 无结构地思考想法 |
| `/opsx:apply` | 实现 tasks.md 中的任务 |
| `/opsx:update` | 修订 change 的规划产出物并保持它们一致 |
| `/opsx:sync` | 将 delta spec 合并到主 spec |
| `/opsx:archive` | 完成并归档 change |

**扩展工作流（自定义选择）：**

| 命令 | 用途 |
|---------|---------|
| `/opsx:new` | 启动新的 change 脚手架 |
| `/opsx:continue` | 创建下一个产出物（一次一个） |
| `/opsx:ff` | 快进——一次性创建规划产出物 |
| `/opsx:verify` | 校验实现是否符合 spec |
| `/opsx:bulk-archive` | 一次归档多个 change |
| `/opsx:onboard` | 引导式端到端入门工作流 |

使用 `openspec config profile` 启用扩展命令，然后运行 `openspec update`。

### 从旧版的命令映射

| 旧版 | OPSX 等效 |
|--------|-----------------|
| `/openspec:proposal` | `/opsx:propose`（默认）或 `/opsx:new` 然后 `/opsx:ff`（扩展） |
| `/openspec:apply` | `/opsx:apply` |
| `/openspec:archive` | `/opsx:archive` |

### 新能力

这些能力是扩展工作流命令集的一部分。

**细粒度产出物创建：**
```
/opsx:continue
```
根据依赖一次创建一个产出物。当你想要审查每一步时使用它。

**探索模式：**
```
/opsx:explore
```
在承诺一个 change 之前，与伙伴一起思考想法。

---

## 理解新架构

### 从阶段锁定到流畅

旧版工作流强制线性推进：

```
┌──────────────┐      ┌──────────────┐      ┌──────────────┐
│   PLANNING   │ ───► │ IMPLEMENTING │ ───► │   ARCHIVING  │
│    PHASE     │      │    PHASE     │      │    PHASE     │
└──────────────┘      └──────────────┘      └──────────────┘

If you're in implementation and realize the design is wrong?
Too bad. Phase gates don't let you go back easily.
```

OPSX 使用动作，而不是阶段：

```
         ┌───────────────────────────────────────────────┐
         │           ACTIONS (not phases)                │
         │                                               │
         │     new ◄──► continue ◄──► apply ◄──► archive │
         │      │          │           │             │   │
         │      └──────────┴───────────┴─────────────┘   │
         │                    any order                  │
         └───────────────────────────────────────────────┘
```

### 依赖图

产出物构成一个有向图。依赖是使能因素，而不是门：

```
                        proposal
                       (root node)
                            │
              ┌─────────────┴─────────────┐
              │                           │
              ▼                           ▼
           specs                       design
        (requires:                  (requires:
         proposal)                   proposal)
              │                           │
              └─────────────┬─────────────┘
                            │
                            ▼
                         tasks
                     (requires:
                     specs, design)
```

当你运行 `/opsx:continue` 时，它会检查什么已就绪并提供下一个产出物。你也可以按任意顺序创建多个已就绪的产出物。

### Skills 与 Commands

旧版系统使用工具特定的命令文件：

```
.claude/commands/openspec/
├── proposal.md
├── apply.md
└── archive.md
```

OPSX 使用新兴的 **skills** 标准：

```
.claude/skills/
├── openspec-explore/SKILL.md
├── openspec-new-change/SKILL.md
├── openspec-continue-change/SKILL.md
├── openspec-apply-change/SKILL.md
└── ...
```

Skills 在多个 AI 编码工具中被识别，并提供更丰富的元数据。

Codex 在 OPSX 中仅支持 skills。OpenSpec 不再生成 Codex 自定义 prompt 文件；请改用生成的 `.agents/skills/openspec-*` 目录。

---

## 继续现有 Change

你进行中的 change 与 OPSX 命令无缝配合。

**有来自旧版工作流的活动 change？**

```
/opsx:apply add-my-feature
```

OPSX 读取现有产出物并从你离开的地方继续。

**想向现有 change 添加更多产出物？**

```
/opsx:continue add-my-feature
```

根据已存在的内容显示什么已准备好创建。

**需要查看状态？**

```bash
openspec status --change add-my-feature
```

---

## 新配置系统

### config.yaml 结构

```yaml
# Required: Default schema for new changes
schema: spec-driven

# Optional: Project context (max 50KB)
# Injected into ALL artifact instructions
context: |
  Your project background, tech stack,
  conventions, and constraints.

# Optional: Per-artifact rules
# Only injected into matching artifacts
rules:
  proposal:
    - Include rollback plan
  specs:
    - Use Given/When/Then format
  design:
    - Document fallback strategies
  tasks:
    - Break into 2-hour maximum chunks
```

### Schema 解析

在确定使用哪个 schema 时，OPSX 按顺序检查：

1. **CLI 标志**：`--schema <name>`（最高优先级）
2. **Change 元数据**：change 目录中的 `.openspec.yaml`
3. **项目配置**：`openspec/config.yaml`
4. **默认**：`spec-driven`

### 可用的 Schema

| Schema | 产出物 | 最适合 |
|--------|-----------|----------|
| `spec-driven` | proposal → specs → design → tasks | 大多数项目 |

列出所有可用的 schema：

```bash
openspec schemas
```

### 自定义 Schema

创建你自己的工作流：

```bash
openspec schema init my-workflow
```

或者 fork 一个现有的：

```bash
openspec schema fork spec-driven my-workflow
```

详情见[自定义](customization.md)。

---

## 故障排除

### "Legacy files detected in non-interactive mode"

你在 CI 或非交互式环境中运行。使用：

```bash
openspec init --force
```

### 迁移后命令没有出现

重启你的 IDE。Skills 在启动时被检测。

### "Unknown artifact ID in rules"

检查你的 `rules:` 键是否与 schema 的产出物 ID 匹配：

- **spec-driven**：`proposal`、`specs`、`design`、`tasks`

运行此命令查看有效的产出物 ID：

```bash
openspec schemas --json
```

### 配置未生效

1. 确保文件位于 `openspec/config.yaml`（不是 `.yml`）
2. 校验 YAML 语法
3. 配置更改立即生效——无需重启

### project.md 未迁移

系统有意保留 `project.md`，因为它可能包含你的自定义内容。手动审查它，将有用的部分移到 `config.yaml`，然后删除它。

### 想看看会清理什么？

运行 init 并拒绝清理提示——你会看到完整的检测摘要，而不会进行任何更改。

---

## 快速参考

### 迁移后的文件

```
project/
├── openspec/
│   ├── specs/                    # Unchanged
│   ├── changes/                  # Unchanged
│   │   └── archive/              # Unchanged
│   └── config.yaml               # NEW: Project configuration
├── .claude/
│   └── skills/                   # NEW: OPSX skills
│       ├── openspec-propose/     # default core profile
│       ├── openspec-explore/
│       ├── openspec-apply-change/
│       ├── openspec-update-change/
│       ├── openspec-sync-specs/
│       ├── openspec-archive-change/
│       └── ...                   # expanded profile adds new/continue/ff/etc.
├── CLAUDE.md                     # OpenSpec markers removed, your content preserved
└── AGENTS.md                     # OpenSpec markers removed, your content preserved
```

### 什么消失了

- `.claude/commands/openspec/` — 被 `.claude/skills/` 取代
- `openspec/AGENTS.md` — 过时
- `openspec/project.md` — 迁移到 `config.yaml`，然后删除
- `CLAUDE.md`、`AGENTS.md` 等中的 OpenSpec 标记块

### 命令速查表

```text
/opsx:propose      Start quickly (default core profile)
/opsx:apply        Implement tasks
/opsx:archive      Finish and archive

# Expanded workflow (if enabled):
/opsx:new          Scaffold a change
/opsx:continue     Create next artifact
/opsx:ff           Create planning artifacts
```

---

## 获取帮助

- **Discord**：[discord.gg/YctCnvvshC](https://discord.gg/YctCnvvshC)
- **GitHub Issues**：[github.com/Fission-AI/OpenSpec/issues](https://github.com/Fission-AI/OpenSpec/issues)
- **文档**：[docs/opsx.md](opsx.md) 获取完整的 OPSX 参考
