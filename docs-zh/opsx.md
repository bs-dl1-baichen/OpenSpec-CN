# OPSX 工作流

> 欢迎在 [Discord](https://discord.gg/YctCnvvshC) 上提供反馈。

## 这是什么？

OPSX 现在是 OpenSpec 的标准工作流。

它是 OpenSpec 变更的**流畅、迭代式工作流**。不再有僵化的阶段——只有你随时可以执行的操作。

## 为什么要有它

旧版 OpenSpec 工作流能用，但它是**被锁死的**：

- **指令是硬编码的**——埋在 TypeScript 里，你改不了
- **全有或全无**——一个大命令创建所有东西，无法单独测试各个部分
- **结构固定**——所有人用同一套工作流，无法定制
- **黑盒**——AI 输出不好时，你没法调整提示词

**OPSX 把它打开了。** 现在任何人都可以：

1. **试验指令**——改一个模板，看看 AI 是否做得更好
2. **细粒度测试**——独立验证每个产物的指令
3. **定制工作流**——定义你自己的产物和依赖关系
4. **快速迭代**——改模板，立即测试，无需重新构建

```
Legacy workflow:                      OPSX:
┌────────────────────────┐           ┌────────────────────────┐
│  Hardcoded in package  │           │  schema.yaml           │◄── You edit this
│  (can't change)        │           │  templates/*.md        │◄── Or this
│        ↓               │           │        ↓               │
│  Wait for new release  │           │  Instant effect        │
│        ↓               │           │        ↓               │
│  Hope it's better      │           │  Test it yourself      │
└────────────────────────┘           └────────────────────────┘
```

**这是面向所有人的：**
- **团队**——创建符合你们实际工作方式的工作流
- **高级用户**——调整提示词，为你的代码库获得更好的 AI 输出
- **OpenSpec 贡献者**——无需发版即可试验新方法

我们都还在摸索什么最有效。OPSX 让我们能一起学习。

## 用户体验

**线性工作流的问题：**
你"处于规划阶段"，然后"处于实现阶段"，然后"完成"。但真实工作不是这样的。你实现了一些东西，发现设计不对，需要更新 spec，然后继续实现。线性阶段与工作的实际发生方式相冲突。

**OPSX 的做法：**
- **操作，而非阶段**——创建、实现、更新、归档——随时都可以做
- **依赖是使能条件**——它们展示什么是可能的，而不是下一步必须做什么

```
  proposal ──→ specs ──→ design ──→ tasks ──→ implement
```

## 安装设置

```bash
# Make sure you have openspec installed — skills are automatically generated
openspec init
```

这会在 `.claude/skills/`（或等效位置）创建 AI 编码助手能自动检测到的 skills。

默认情况下，OpenSpec 使用 `core` 工作流配置（`propose`、`explore`、`apply`、`update`、`sync`、`archive`）。如果你想要扩展工作流命令（`new`、`continue`、`ff`、`verify`、`bulk-archive`、`onboard`），用 `openspec config profile` 配置，再用 `openspec update` 应用。

在设置过程中，系统会提示你创建**项目配置**（`openspec/config.yaml`）。这是可选的，但推荐创建。

## 项目配置

项目配置让你设置默认值，并把项目特定的上下文注入到所有产物中。

### 创建配置

配置在 `openspec init` 期间创建，也可以手动创建：

```yaml
# openspec/config.yaml
schema: spec-driven

context: |
  Tech stack: TypeScript, React, Node.js
  API conventions: RESTful, JSON responses
  Testing: Vitest for unit tests, Playwright for e2e
  Style: ESLint with Prettier, strict TypeScript

rules:
  proposal:
    - Include rollback plan
    - Identify affected teams
  specs:
    - Use Given/When/Then format for scenarios
  design:
    - Include sequence diagrams for complex flows
```

### 配置字段

| 字段 | 类型 | 描述 |
|-------|------|-------------|
| `schema` | string | 新变更的默认 schema（例如 `spec-driven`） |
| `context` | string | 注入到所有产物指令中的项目上下文 |
| `rules` | object | 按产物 ID 索引的逐产物规则 |

### 工作原理

**Schema 优先级**（从高到低）：
1. CLI 标志（`--schema <name>`）
2. 变更元数据（变更目录中的 `.openspec.yaml`）
3. 项目配置（`openspec/config.yaml`）
4. 默认值（`spec-driven`）

**上下文注入：**
- 上下文会被前置到每个产物的指令中
- 用 `<context>...</context>` 标签包裹
- 帮助 AI 理解你项目的约定

**规则注入：**
- 规则只注入到匹配的产物中
- 用 `<rules>...</rules>` 标签包裹
- 出现在上下文之后、模板之前

### 各 Schema 的产物 ID

**spec-driven**（默认）：
- `proposal` — 变更提案
- `specs` — 规范
- `design` — 技术设计
- `tasks` — 实现任务

### 配置校验

- `rules` 中未知的产物 ID 会产生警告
- Schema 名称会对照可用 schema 进行校验
- 上下文有 50KB 的大小限制
- 无效的 YAML 会带行号报告

### 故障排查

**"Unknown artifact ID in rules: X"**
- 检查产物 ID 是否与你的 schema 匹配（见上方列表）
- 运行 `openspec schemas --json` 查看每个 schema 的产物 ID

**配置未生效：**
- 确保文件位于 `openspec/config.yaml`（不是 `.yml`）
- 用校验器检查 YAML 语法
- 配置更改立即生效（无需重启）

**上下文过大：**
- 上下文限制为 50KB
- 改为总结内容或链接到外部文档

## 命令

| 命令 | 作用 |
|---------|--------------|
| `/opsx:propose` | 一步创建变更并生成规划产物（默认快捷路径） |
| `/opsx:explore` | 与 AI 一起梳理想法、调查问题、澄清需求 |
| `/opsx:new` | 启动新的变更脚手架（扩展工作流） |
| `/opsx:continue` | 创建下一个产物（扩展工作流） |
| `/opsx:ff` | 快进生成规划产物（扩展工作流） |
| `/opsx:apply` | 实现任务，按需更新产物 |
| `/opsx:update` | 修订变更的规划产物并保持其一致性 |
| `/opsx:verify` | 对照产物验证实现（扩展工作流） |
| `/opsx:sync` | 将 delta spec 合并到主 spec（可选） |
| `/opsx:archive` | 完成后归档 |
| `/opsx:bulk-archive` | 归档多个已完成的变更（扩展工作流） |
| `/opsx:onboard` | 端到端变更的引导式演练（扩展工作流） |

## 用法

### 探索一个想法
```
/opsx:explore
```
梳理想法、调查问题、比较方案。无需任何结构——只是一个思考伙伴。当思路清晰后，转到 `/opsx:propose`（默认）或 `/opsx:new`/`/opsx:ff`（扩展）。

### 开始一个新变更
```
/opsx:propose
```
创建变更并生成实现前所需的规划产物。

如果你启用了扩展工作流，也可以改用：

```text
/opsx:new        # scaffold only
/opsx:continue   # create one artifact at a time
/opsx:ff         # create all planning artifacts at once
```

### 创建产物
```
/opsx:continue
```
根据依赖关系显示哪些产物已就绪，然后创建一个产物。反复使用即可逐步构建你的变更。

```
/opsx:ff add-dark-mode
```
一次性创建所有规划产物。当你对要构建的东西有清晰认识时使用。

### 实现（流畅的部分）
```
/opsx:apply
```
逐个处理任务，边做边勾选。如果你同时处理多个变更，可以运行 `/opsx:apply <name>`；否则它会从对话中推断，无法判断时会提示你选择。

### 更新变更
```
/opsx:update add-dark-mode - we're storing the theme in a cookie now
```
修订变更现有的规划产物，并让它们在任何方向上保持一致（设计修改可能反向影响提案）。它从不编辑代码。每次编辑都会先与你确认。关于它如何处理缺失文件而不启动新产物，参见[更新参考](commands.md#opsxupdate)。

如果变更已经实现，它会建议运行 `/opsx:apply`，让代码跟上修订后的计划。如果你的修订改变了变更的*意图*，请重新开始。参见[何时更新 vs. 重新开始](#何时更新-vs-重新开始)。

### 同步 delta spec
```text
/opsx:sync
```
把当前变更的 delta spec 合并到主 `openspec/specs/` 中而不归档——变更保持活跃。它会应用整个 delta：`## REMOVED` 下的需求会从主 spec 中删除，重命名的需求会就地改标题，而 delta 未提及的内容保持不变。同步是可选的——如果你还没同步，归档时会先提示你同步。当你希望在归档前更新主 spec、当并行变更需要基于此变更刚添加的 spec 构建、或当你希望在归档前审查合并后的主 spec 时，可以使用它。

### 收尾
```
/opsx:archive   # Move to archive when done (prompts to sync specs if needed)
```

## 何时更新 vs. 重新开始

在实现之前，你随时可以编辑提案或 spec。但什么时候细化会变成"这是另一项工作了"？

### 提案捕获了什么

提案定义三件事：
1. **意图**——你在解决什么问题？
2. **范围**——什么在范围内/范围外？
3. **方法**——你将如何解决？

问题是：哪一个变了，变了多少？

### 在以下情况更新现有变更：

**意图相同，执行细化**
- 你发现了之前没考虑到的边界情况
- 方法需要微调，但目标未变
- 实现揭示设计略有偏差

**范围收窄**
- 你意识到完整范围太大，想先交付 MVP
- "Add dark mode" → "Add dark mode toggle (system preference in v2)"

**学习驱动的修正**
- 代码库的结构和你以为的不一样
- 某个依赖的行为不符合预期
- "Use CSS variables" → "Use Tailwind's dark: prefix instead"

### 在以下情况开始新变更：

**意图根本改变**
- 问题本身现在不同了
- "Add dark mode" → "Add comprehensive theme system with custom colors, fonts, spacing"

**范围爆炸**
- 变更增长到本质上已是另一项工作
- 更新后原始提案会面目全非
- "Fix login bug" → "Rewrite auth system"

**原始变更可以完成**
- 原始变更可以标记为"完成"
- 新工作是独立的，不是细化
- 完成 "Add dark mode MVP" → 归档 → 新变更 "Enhance dark mode"

### 判断启发式

```
                        ┌─────────────────────────────────────┐
                        │     Is this the same work?          │
                        └──────────────┬──────────────────────┘
                                       │
                    ┌──────────────────┼──────────────────┐
                    │                  │                  │
                    ▼                  ▼                  ▼
             Same intent?      >50% overlap?      Can original
             Same problem?     Same scope?        be "done" without
                    │                  │          these changes?
                    │                  │                  │
          ┌────────┴────────┐  ┌──────┴──────┐   ┌───────┴───────┐
          │                 │  │             │   │               │
         YES               NO YES           NO  NO              YES
          │                 │  │             │   │               │
          ▼                 ▼  ▼             ▼   ▼               ▼
       UPDATE            NEW  UPDATE       NEW  UPDATE          NEW
```

| 检验 | 更新 | 新变更 |
|------|--------|------------|
| **同一性** | "同一件事，只是细化" | "不同的工作" |
| **范围重叠** | 重叠 >50% | 重叠 <50% |
| **完成度** | 不做这些改动就无法"完成" | 可以完成原始变更，新工作独立存在 |
| **叙事** | 更新链讲述连贯的故事 | 打补丁会越补越乱 |

### 原则

> **更新保留上下文。新变更提供清晰度。**
>
> 当你的思考历史有价值时，选择更新。
> 当重新开始比打补丁更清晰时，选择新变更。

把它想象成 git 分支：
- 在同一个功能上工作时持续提交
- 当确实是新工作时开一个新分支
- 有时合并部分功能，然后为第二阶段重新开始

## 有什么不同？

| | 旧版（`/openspec:proposal`） | OPSX（`/opsx:*`） |
|---|---|---|
| **结构** | 一个大提案文档 | 带依赖关系的离散产物 |
| **工作流** | 线性阶段：规划 → 实现 → 归档 | 流畅操作——随时做任何事 |
| **迭代** | 回退很别扭 | 边学边更新产物 |
| **定制** | 固定结构 | Schema 驱动（定义你自己的产物） |

**关键洞察：** 工作不是线性的。OPSX 不再假装它是。

## 架构深入解析

本节解释 OPSX 在底层如何工作，以及它与旧版工作流的对比。
本节示例使用扩展命令集（`new`、`continue` 等）；默认 `core` 用户可以把同样的流程映射为 `propose → apply → sync → archive`。

### 理念：阶段 vs 操作

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         LEGACY WORKFLOW                                      │
│                    (Phase-Locked, All-or-Nothing)                           │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   ┌──────────────┐      ┌──────────────┐      ┌──────────────┐             │
│   │   PLANNING   │ ───► │ IMPLEMENTING │ ───► │   ARCHIVING  │             │
│   │    PHASE     │      │    PHASE     │      │    PHASE     │             │
│   └──────────────┘      └──────────────┘      └──────────────┘             │
│         │                     │                     │                       │
│         ▼                     ▼                     ▼                       │
│   /openspec:proposal   /openspec:apply      /openspec:archive              │
│                                                                             │
│   • Creates ALL artifacts at once                                          │
│   • Can't go back to update specs during implementation                    │
│   • Phase gates enforce linear progression                                  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘


┌─────────────────────────────────────────────────────────────────────────────┐
│                            OPSX WORKFLOW                                     │
│                      (Fluid Actions, Iterative)                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│              ┌────────────────────────────────────────────┐                 │
│              │           ACTIONS (not phases)             │                 │
│              │                                            │                 │
│              │   new ◄──► continue ◄──► apply ◄──► archive │                 │
│              │    │          │           │           │    │                 │
│              │    └──────────┴───────────┴───────────┘    │                 │
│              │              any order                     │                 │
│              └────────────────────────────────────────────┘                 │
│                                                                             │
│   • Create artifacts one at a time OR fast-forward                         │
│   • Update specs/design/tasks during implementation                        │
│   • Dependencies enable progress, phases don't exist                       │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 组件架构

**旧版工作流**使用 TypeScript 中的硬编码模板：

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      LEGACY WORKFLOW COMPONENTS                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Hardcoded Templates (TypeScript strings)                                  │
│                    │                                                        │
│                    ▼                                                        │
│   Tool-specific configurators/adapters                                      │
│                    │                                                        │
│                    ▼                                                        │
│   Generated Command Files (.claude/commands/openspec/*.md)                  │
│                                                                             │
│   • Fixed structure, no artifact awareness                                  │
│   • Change requires code modification + rebuild                             │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

**OPSX** 使用外部 schema 和依赖图引擎：

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         OPSX COMPONENTS                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Schema Definitions (YAML)                                                 │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │  name: spec-driven                                                  │   │
│   │  artifacts:                                                         │   │
│   │    - id: proposal                                                   │   │
│   │      generates: proposal.md                                         │   │
│   │      requires: []              ◄── Dependencies                     │   │
│   │    - id: specs                                                      │   │
│   │      generates: specs/**/*.md  ◄── Glob patterns                    │   │
│   │      requires: [proposal]      ◄── Enables after proposal           │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                    │                                                        │
│                    ▼                                                        │
│   Artifact Graph Engine                                                     │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │  • Topological sort (dependency ordering)                           │   │
│   │  • State detection (filesystem existence)                           │   │
│   │  • Rich instruction generation (templates + context)                │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                    │                                                        │
│                    ▼                                                        │
│   Skill Files (.claude/skills/openspec-*/SKILL.md)                          │
│                                                                             │
│   • Cross-editor compatible (Claude Code, Cursor, Devin)                    │
│   • Skills query CLI for structured data                                    │
│   • Fully customizable via schema files                                     │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 依赖图模型

产物构成有向无环图（DAG）。依赖是**使能条件**，不是关卡：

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
                                  │
                                  ▼
                          ┌──────────────┐
                          │ APPLY PHASE  │
                          │ (requires:   │
                          │  tasks)      │
                          └──────────────┘
```

**状态转换：**

```
   BLOCKED ────────────────► READY ────────────────► DONE
      │                        │                       │
   Missing                  All deps               File exists
   dependencies             are DONE               on filesystem
```

### 信息流

**旧版工作流**——agent 收到静态指令：

```
  User: "/openspec:proposal"
           │
           ▼
  ┌─────────────────────────────────────────┐
  │  Static instructions:                   │
  │  • Create proposal.md                   │
  │  • Create tasks.md                      │
  │  • Create design.md                     │
  │  • Create delta spec files              │
  │                                         │
  │  No awareness of what exists or         │
  │  dependencies between artifacts         │
  └─────────────────────────────────────────┘
           │
           ▼
  Agent creates ALL artifacts in one go
```

**OPSX**——agent 查询丰富的上下文：

```
  User: "/opsx:continue"
           │
           ▼
  ┌──────────────────────────────────────────────────────────────────────────┐
  │  Step 1: Query current state                                             │
  │  ┌────────────────────────────────────────────────────────────────────┐  │
  │  │  $ openspec status --change "add-auth" --json                      │  │
  │  │                                                                    │  │
  │  │  {                                                                 │  │
  │  │    "artifacts": [                                                  │  │
  │  │      {"id": "proposal", "status": "done"},                         │  │
  │  │      {"id": "specs", "status": "ready"},      ◄── First ready      │  │
  │  │      {"id": "design", "status": "ready"},                          │  │
  │  │      {"id": "tasks", "status": "blocked",                          │  │
  │  │       "missingDeps": ["specs", "design"]}                          │  │
  │  │    ]                                                               │  │
  │  │  }                                                                 │  │
  │  └────────────────────────────────────────────────────────────────────┘  │
  │                                                                          │
  │  Step 2: Get rich instructions for ready artifact                        │
  │  ┌────────────────────────────────────────────────────────────────────┐  │
  │  │  $ openspec instructions specs --change "add-auth" --json          │  │
  │  │                                                                    │  │
  │  │  {                                                                 │  │
  │  │    "template": "# Specification\n\n## ADDED Requirements...",      │  │
  │  │    "dependencies": [{"id": "proposal", "path": "...", "done": true}│  │
  │  │    "unlocks": ["tasks"]                                            │  │
  │  │  }                                                                 │  │
  │  └────────────────────────────────────────────────────────────────────┘  │
  │                                                                          │
  │  Step 3: Read dependencies → Create ONE artifact → Show what's unlocked  │
  └──────────────────────────────────────────────────────────────────────────┘
```

### 迭代模型

**旧版工作流**——迭代很别扭：

```
  ┌─────────┐     ┌─────────┐     ┌─────────┐
  │/proposal│ ──► │ /apply  │ ──► │/archive │
  └─────────┘     └─────────┘     └─────────┘
       │               │
       │               ├── "Wait, the design is wrong"
       │               │
       │               ├── Options:
       │               │   • Edit files manually (breaks context)
       │               │   • Abandon and start over
       │               │   • Push through and fix later
       │               │
       │               └── No official "go back" mechanism
       │
       └── Creates ALL artifacts at once
```

**OPSX**——自然的迭代：

```
  /opsx:new ───► /opsx:continue ───► /opsx:apply ───► /opsx:archive
      │                │                  │
      │                │                  ├── "The design is wrong"
      │                │                  │
      │                │                  ▼
      │                │            Just edit design.md
      │                │            and continue!
      │                │                  │
      │                │                  ▼
      │                │         /opsx:apply picks up
      │                │         where you left off
      │                │
      │                └── Creates ONE artifact, shows what's unlocked
      │
      └── Scaffolds change, waits for direction
```

### 自定义 Schema

使用 schema 管理命令创建自定义工作流：

```bash
# Create a new schema from scratch (interactive)
openspec schema init my-workflow

# Or fork an existing schema as a starting point
openspec schema fork spec-driven my-workflow

# Validate your schema structure
openspec schema validate my-workflow

# See where a schema resolves from (useful for debugging)
openspec schema which my-workflow
```

Schema 存储在 `openspec/schemas/`（项目本地，受版本控制）或 `~/.local/share/openspec/schemas/`（用户全局）。

**Schema 结构：**
```
openspec/schemas/research-first/
├── schema.yaml
└── templates/
    ├── research.md
    ├── proposal.md
    └── tasks.md
```

**示例 schema.yaml：**
```yaml
name: research-first
artifacts:
  - id: research        # Added before proposal
    generates: research.md
    requires: []

  - id: proposal
    generates: proposal.md
    requires: [research]  # Now depends on research

  - id: tasks
    generates: tasks.md
    requires: [proposal]
```

**依赖图：**
```
   research ──► proposal ──► tasks
```

### 总结

| 方面 | 旧版 | OPSX |
|--------|----------|------|
| **模板** | 硬编码 TypeScript | 外部 YAML + Markdown |
| **依赖** | 无（一次性全部） | 带拓扑排序的 DAG |
| **状态** | 基于阶段的心智模型 | 文件系统存在性 |
| **定制** | 编辑源码，重新构建 | 创建 schema.yaml |
| **迭代** | 阶段锁定 | 流畅，可编辑任何内容 |
| **编辑器支持** | 工具特定的配置器/适配器 | 单一 skills 目录 |

## Schema

Schema 定义存在哪些产物及其依赖关系。当前可用：

- **spec-driven**（默认）：proposal → specs → design → tasks

```bash
# List available schemas
openspec schemas

# See all schemas with their resolution sources
openspec schema which --all

# Create a new schema interactively
openspec schema init my-workflow

# Fork an existing schema for customization
openspec schema fork spec-driven my-workflow

# Validate schema structure before use
openspec schema validate my-workflow
```

## 提示

- 在确定一个变更之前，用 `/opsx:explore` 梳理想法
- 知道想要什么时用 `/opsx:ff`，探索时用 `/opsx:continue`
- 在 `/opsx:apply` 期间，如果哪里不对——修正产物，然后继续
- 任务通过 `tasks.md` 中的复选框跟踪进度
- 随时查看状态：`openspec status --change "name"`

## 反馈

这还很粗糙。这是有意为之——我们正在摸索什么有效。

发现 bug？有想法？加入我们的 [Discord](https://discord.gg/YctCnvvshC)，或在 [GitHub](https://github.com/Fission-AI/openspec/issues) 上提 issue。
