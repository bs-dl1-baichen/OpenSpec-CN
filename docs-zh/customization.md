# 自定义

OpenSpec 提供三个级别的自定义：

| 级别 | 作用 | 最适合 |
|-------|--------------|----------|
| **项目配置** | 设置默认值，注入上下文/规则 | 大多数团队 |
| **自定义 Schema** | 定义你自己的 workflow artifact | 拥有独特流程的团队 |
| **全局覆盖** | 在所有项目间共享 schema | 高级用户 |

---

## 项目配置

`openspec/config.yaml` 文件是为团队自定义 OpenSpec 的最简单方式。它可以让你：

- **设置默认 schema** - 无需在每个命令上指定 `--schema`
- **注入项目上下文** - AI 能看到你的技术栈、约定等
- **添加按 artifact 的规则** - 针对特定 artifact 的自定义规则
- **添加按操作的指导** - 针对 apply 和 archive 工作的建议性偏好
- **记住集成选择** - 例如 [GitHub Copilot 云端编码 agent](supported-tools.md#github-copilot-云端编码-agent) 的选择加入

### 快速设置

```bash
openspec init
```

这会以交互方式引导你创建配置。或者手动创建：

```yaml
# openspec/config.yaml
schema: spec-driven

context: |
  Tech stack: TypeScript, React, Node.js, PostgreSQL
  API style: RESTful, documented in docs/api.md
  Testing: Jest + React Testing Library
  We value backwards compatibility for all public APIs

rules:
  proposal:
    - Include rollback plan
    - Identify affected teams
  specs:
    - Use Given/When/Then format
    - Reference existing patterns before inventing new ones

operations:
  apply:
    guidance:
      - Run focused tests before the full suite
  archive:
    guidance:
      - Keep the completion summary concise

# Set by `openspec init` when you choose (or decline) the GitHub Copilot
# cloud coding agent; controls whether `init`/`update` generate its files.
githubCopilot:
  cloudAgent: false
```

### 工作原理

**默认 schema：**

```bash
# Without config
openspec new change my-feature --schema spec-driven

# With config - schema is automatic
openspec new change my-feature
```

**上下文和规则注入：**

生成任何 artifact 时，你的上下文和规则会被注入到 AI 提示中：

```xml
<context>
Tech stack: TypeScript, React, Node.js, PostgreSQL
...
</context>

<rules>
- Include rollback plan
- Identify affected teams
</rules>

<template>
[Schema's built-in template]
</template>
```

- **Context** 出现在所有 artifact 中
- **Rules** 仅出现在匹配的 artifact 中

**操作指导：**

`operations.apply.guidance` 和 `operations.archive.guidance` 是可选的数组，
包含关于 agent 应如何执行这些操作的建议性指令。它们与 `rules` 分离：
操作指导不约束 artifact 内容，artifact 规则也绝不会被重新标记为操作指导。

Apply 和 archive 在执行时获取这些输入：

```bash
openspec instructions apply --change my-feature --json
openspec instructions archive --change my-feature --json
```

两个接口都会将当前项目的 `context` 和匹配的 `operationGuidance`
作为独立的可选字段返回。每次调用都从解析出的根读取一份新的快照。
当选择 `--store <id>` 时，change、context 和 guidance 都来自该 store，
而不是当前仓库。archive 指令命令是只读的：它不检查或合并 delta
spec，不写入主 spec，不移动 change，也不运行静态 archive 工作流。

项目上下文是必需的提示级输入。生成的工作流会读取它并应用相关的项目事实、
约定和约束。操作指导是可选的附加建议：工作流会考虑每个条目，并遵循那些
适用且与内置工作流兼容的条目。

这两个字段都与 CLI 控制的状态、解析出的路径、内置步骤、显式用户选择和
artifact 规则保持分离。工作流会报告上下文冲突，同时保留起控制作用的值。
它不会遵循不适用或冲突的指导，并会解释原因。这两个字段都不是可强制执行的
检查，工作流也不会把它们的文本复制到实现文件、spec、change artifact 或
摘要中，除非用户另行要求这些内容。

**Archive 和 spec 同步的输入安全：**

Archive、批量 archive 和独立 sync 使用
`openspec status --json` 中的 `artifactPaths.specs.existingOutputPaths` 作为
唯一的 delta spec 来源。没有 `specs` artifact 的 schema，或具体输出列表为空的
change，都没有可同步的内容；不会使用其他 artifact 来推断 delta spec。

在语义合并写入主 spec 之前，工作流会消费当前的
`openspec instructions specs --change <name> --json` 输出。返回的
`specs` 规则只约束该次合并产生的主 spec。单次 archive 将该快照传入内联 sync，
独立 sync 直接获取它，批量 archive 在第一次写入 spec 之前获取所有必需的快照。
非零或无效的 JSON archive/specs 指令响应属于查找失败，而不是空输入：工作流会在
受影响的 spec 写入或 change 移动之前停止（对于批量 archive，则在任何批量写入或
移动之前停止）。

此配置不会改变 archive 的执行阶段、用户提示、文件系统操作、语义合并的归属、
直接的 `openspec archive` 命令，也不会改变 artifact `rules` 的结构和输出。

### Schema 解析顺序

当 OpenSpec 需要 schema 时，按以下顺序检查：

1. CLI 标志：`--schema <name>`
2. Change 元数据（change 文件夹中的 `.openspec.yaml`）
3. 项目配置（`openspec/config.yaml`）
4. 默认值（`spec-driven`）

---

## 自定义 Schema

当项目配置不够用时，创建一个拥有完全自定义工作流的 schema。自定义 schema 位于项目的 `openspec/schemas/` 目录中，并与你的代码一起进行版本控制。

```text
your-project/
├── openspec/
│   ├── config.yaml        # Project config
│   ├── schemas/           # Custom schemas live here
│   │   └── my-workflow/
│   │       ├── schema.yaml
│   │       └── templates/
│   └── changes/           # Your changes
└── src/
```

### Fork 现有 Schema

最快的自定义方式是 fork 一个内置 schema：

```bash
openspec schema fork spec-driven my-workflow
```

这会将整个 `spec-driven` schema 复制到 `openspec/schemas/my-workflow/`，你可以在那里自由编辑。

**你会得到：**

```text
openspec/schemas/my-workflow/
├── schema.yaml           # Workflow definition
└── templates/
    ├── proposal.md       # Template for proposal artifact
    ├── spec.md           # Template for specs
    ├── design.md         # Template for design
    └── tasks.md          # Template for tasks
```

现在编辑 `schema.yaml` 来改变工作流，或编辑模板来改变 AI 生成的内容。

### 从零创建 Schema

对于完全全新的工作流：

```bash
# Interactive
openspec schema init research-first

# Non-interactive
openspec schema init rapid \
  --description "Rapid iteration workflow" \
  --artifacts "proposal,tasks" \
  --default
```

### Schema 结构

Schema 定义工作流中的 artifact 以及它们如何相互依赖：

```yaml
# openspec/schemas/my-workflow/schema.yaml
name: my-workflow
version: 1
description: My team's custom workflow

artifacts:
  - id: proposal
    generates: proposal.md
    description: Initial proposal document
    template: proposal.md
    instruction: |
      Create a proposal that explains WHY this change is needed.
      Focus on the problem, not the solution.
    requires: []

  - id: design
    generates: design.md
    description: Technical design
    template: design.md
    instruction: |
      Create a design document explaining HOW to implement.
    requires:
      - proposal    # Can't create design until proposal exists

  - id: tasks
    generates: tasks.md
    description: Implementation checklist
    template: tasks.md
    requires:
      - design

apply:
  requires: [tasks]
  tracks: tasks.md
```

**关键字段：**

| 字段 | 用途 |
|-------|---------|
| `id` | 唯一标识符，用于命令和规则 |
| `generates` | 输出文件名（支持 `specs/**/*.md` 之类的 glob） |
| `template` | `templates/` 目录中的模板文件 |
| `instruction` | 创建该 artifact 的 AI 指令 |
| `requires` | 依赖 —— 哪些 artifact 必须先存在 |

按你希望它们被写入的顺序列出 artifact。`requires` 决定什么是可能的；
当多个 artifact 同时就绪时，`artifacts:` 列表的顺序决定哪个先来。

### 模板

模板是指导 AI 的 markdown 文件。创建该 artifact 时它们会被注入到提示中。

```markdown
<!-- templates/proposal.md -->
## Why

<!-- Explain the motivation for this change. What problem does this solve? -->

## What Changes

<!-- Describe what will change. Be specific about new capabilities or modifications. -->

## Impact

<!-- Affected code, APIs, dependencies, systems -->
```

模板可以包含：
- AI 应填写的章节标题
- 为 AI 提供指导的 HTML 注释
- 展示预期结构的示例格式

### 验证你的 Schema

在使用自定义 schema 之前，先验证它：

```bash
openspec schema validate my-workflow
```

这会检查：
- `schema.yaml` 语法是否正确
- 所有引用的模板是否存在
- 是否存在循环依赖
- Artifact ID 是否有效

### 使用你的自定义 Schema

创建后，通过以下方式使用你的 schema：

```bash
# Specify on command
openspec new change feature --schema my-workflow

# Or set as default in config.yaml
schema: my-workflow
```

### 调试 Schema 解析

不确定正在使用哪个 schema？用以下命令检查：

```bash
# See where a specific schema resolves from
openspec schema which my-workflow

# List all available schemas
openspec schema which --all
```

输出会显示它来自你的项目、用户目录还是包：

```text
Schema: my-workflow
Source: project
Path: /path/to/project/openspec/schemas/my-workflow
```

---

> **注意：** OpenSpec 还支持位于 `~/.local/share/openspec/schemas/` 的用户级 schema，用于跨项目共享，但推荐使用 `openspec/schemas/` 中的项目级 schema，因为它们与你的代码一起进行版本控制。

---

## 示例

### 快速迭代工作流

用于快速迭代的最小工作流：

```yaml
# openspec/schemas/rapid/schema.yaml
name: rapid
version: 1
description: Fast iteration with minimal overhead

artifacts:
  - id: proposal
    generates: proposal.md
    description: Quick proposal
    template: proposal.md
    instruction: |
      Create a brief proposal for this change.
      Focus on what and why, skip detailed specs.
    requires: []

  - id: tasks
    generates: tasks.md
    description: Implementation checklist
    template: tasks.md
    requires: [proposal]

apply:
  requires: [tasks]
  tracks: tasks.md
```

### 添加审查 Artifact

Fork 默认 schema 并添加一个审查步骤：

```bash
openspec schema fork spec-driven with-review
```

然后编辑 `schema.yaml` 添加：

```yaml
  - id: review
    generates: review.md
    description: Pre-implementation review checklist
    template: review.md
    instruction: |
      Create a review checklist based on the design.
      Include security, performance, and testing considerations.
    requires:
      - design

  - id: tasks
    # ... existing tasks config ...
    requires:
      - specs
      - design
      - review    # Now tasks require review too
```

---

## 社区 Schema

请参阅社区页面上的[自定义 schema 示例](https://openspec.dev/docs/community#custom-schema-examples)。

---

## 另请参阅

- [CLI 参考：Schema 命令](cli.md#schema-命令) - 完整命令文档
