# 概念

本指南解释 OpenSpec 背后的核心思想以及它们如何协同工作。实际用法请参阅[入门](getting-started.md)和[工作流](workflows.md)。

## 理念

OpenSpec 围绕四项原则构建：

```
fluid not rigid         — no phase gates, work on what makes sense
iterative not waterfall — learn as you build, refine as you go
easy not complex        — lightweight setup, minimal ceremony
brownfield-first        — works with existing codebases, not just greenfield
```

### 为什么这些原则很重要

**灵活而非僵化。** 传统 spec 系统会把你锁进各个阶段：先规划，再实现，然后结束。OpenSpec 更灵活 —— 你可以按任何对你的工作有意义的顺序创建 artifact。

**迭代而非瀑布。** 需求会变化，理解会加深。开始时看似不错的方法，在看到代码库后可能站不住脚。OpenSpec 拥抱这一现实。

**简单而非复杂。** 一些 spec 框架需要大量设置、僵化的格式或重量级流程。OpenSpec 不挡你的路。几秒钟即可初始化，立即开始工作，只在需要时定制。

**棕地优先。** 大多数软件工作不是从零构建 —— 而是修改现有系统。OpenSpec 基于 delta 的方法让你可以轻松地描述对现有行为的变更，而不仅仅是描述新系统。

## 全局图景

OpenSpec 将你的工作组织为两个主要区域：

```
┌────────────────────────────────────────────────────────────────────┐
│                        openspec/                                   │
│                                                                    │
│   ┌─────────────────────┐      ┌───────────────────────────────┐   │
│   │       specs/        │      │         changes/              │   │
│   │                     │      │                               │   │
│   │  Source of truth    │◄─────│  Proposed modifications       │   │
│   │  How your system    │ merge│  Each change = one folder     │   │
│   │  currently works    │      │  Contains artifacts + deltas  │   │
│   │                     │      │                               │   │
│   └─────────────────────┘      └───────────────────────────────┘   │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

**Spec** 是事实来源 —— 它们描述你的系统当前的行为。

**Change** 是提议的修改 —— 它们存放在单独的文件夹中，直到你准备好合并。

这种分离是关键。你可以并行处理多个 change 而不产生冲突。你可以在 change 影响主 spec 之前审查它。而当你归档一个 change 时，它的 delta 会干净地合并进事实来源。

## Spec

Spec 使用结构化的 requirement 和 scenario 来描述系统的行为。

### 结构

```
openspec/specs/
├── auth/
│   └── spec.md           # Authentication behavior
├── payments/
│   └── spec.md           # Payment processing
├── notifications/
│   └── spec.md           # Notification system
└── ui/
    └── spec.md           # UI behavior and themes
```

按领域组织 spec —— 即对你的系统有意义的逻辑分组。常见模式：

- **按功能领域**：`auth/`、`payments/`、`search/`
- **按组件**：`api/`、`frontend/`、`workers/`
- **按限界上下文**：`ordering/`、`fulfillment/`、`inventory/`

### Spec 格式

一个 spec 包含 requirement，每个 requirement 包含 scenario：

```markdown
# Auth Specification

## Purpose
Authentication and session management for the application.

## Requirements

### Requirement: User Authentication
The system SHALL issue a JWT token upon successful login.

#### Scenario: Valid credentials
- GIVEN a user with valid credentials
- WHEN the user submits login form
- THEN a JWT token is returned
- AND the user is redirected to dashboard

#### Scenario: Invalid credentials
- GIVEN invalid credentials
- WHEN the user submits login form
- THEN an error message is displayed
- AND no token is issued

### Requirement: Session Expiration
The system MUST expire sessions after 30 minutes of inactivity.

#### Scenario: Idle timeout
- GIVEN an authenticated session
- WHEN 30 minutes pass without activity
- THEN the session is invalidated
- AND the user must re-authenticate
```

**关键元素：**

| 元素 | 用途 |
|---------|---------|
| `## Purpose` | 该 spec 所属领域的高层描述 |
| `### Requirement:` | 系统必须具备的特定行为 |
| `#### Scenario:` | 该 requirement 在实际运行中的具体示例 |
| SHALL/MUST/SHOULD | 表示 requirement 强度的 RFC 2119 关键词 |

### 为什么这样组织 Spec

**Requirement 是"做什么"** —— 它们陈述系统应该做什么，而不指定实现方式。

**Scenario 是"何时"** —— 它们提供可验证的具体示例。好的 scenario：
- 可测试（你可以为它们编写自动化测试）
- 覆盖正常路径和边界情况
- 使用 Given/When/Then 或类似的结构化格式

**RFC 2119 关键词**（SHALL、MUST、SHOULD、MAY）传达意图：
- **MUST/SHALL** —— 绝对要求
- **SHOULD** —— 推荐，但存在例外
- **MAY** —— 可选

### Spec 是什么（以及不是什么）

Spec 是**行为契约**，而不是实现计划。

好的 spec 内容：
- 用户或下游系统依赖的可观察行为
- 输入、输出和错误条件
- 外部约束（安全、隐私、可靠性、兼容性）
- 可测试或可显式验证的 scenario

避免在 spec 中出现：
- 内部类/函数名
- 库或框架选择
- 逐步的实现细节
- 详细的执行计划（这些属于 `design.md` 或 `tasks.md`）

快速检验：
- 如果实现可以在不改变外部可见行为的情况下变化，它很可能不属于 spec。

### 保持轻量：渐进式严谨

OpenSpec 旨在避免官僚主义。使用仍能使 change 可验证的最轻级别。

**轻量 spec（默认）：**
- 简短的行为优先的 requirement
- 清晰的范围和非目标
- 少量具体的验收检查

**完整 spec（用于更高风险）：**
- 跨团队或跨仓库的 change
- API/契约变更、迁移、安全/隐私问题
- 歧义很可能导致昂贵返工的 change

大多数 change 应保持在轻量模式。

### 人类 + Agent 协作

在许多团队中，人类负责探索，agent 负责起草 artifact。预期的循环是：

1. 人类提供意图、上下文和约束。
2. Agent 将其转化为行为优先的 requirement 和 scenario。
3. Agent 将实现细节保留在 `design.md` 和 `tasks.md` 中，而不是 `spec.md`。
4. 验证在实现之前确认结构和清晰度。

这使 spec 对人类可读、对 agent 一致。

## Change

Change 是对系统的提议修改，打包为一个文件夹，包含理解和实现它所需的一切。

### Change 结构

```
openspec/changes/add-dark-mode/
├── proposal.md           # Why and what
├── design.md             # How (technical approach)
├── tasks.md              # Implementation checklist
├── .openspec.yaml        # Change metadata (optional): schema, created, skip_specs, retire_capabilities, plus your own x-* keys
└── specs/                # Delta specs
    └── ui/
        └── spec.md       # What's changing in ui/spec.md
```

每个 change 都是自包含的。它包含：
- **Artifact** —— 记录意图、设计和任务的文档
- **Delta spec** —— 描述正在添加、修改或移除的内容的规范
- **元数据** —— 针对该 change 的可选配置

### 为什么 Change 是文件夹

将 change 打包为文件夹有几个好处：

1. **一切集中。** Proposal、design、tasks 和 specs 都在一个地方。无需在不同位置翻找。

2. **并行工作。** 多个 change 可以同时存在而不冲突。在 `fix-auth-bug` 进行中的同时处理 `add-dark-mode`。

3. **干净的历史。** 归档时，change 会移动到 `changes/archive/`，完整保留其上下文。你可以回顾并理解不仅改了什么，还有为什么改。

4. **便于审查。** change 文件夹易于审查 —— 打开它，阅读 proposal，检查 design，查看 spec delta。

## Artifact

Artifact 是 change 中指导工作的文档。

### Artifact 流程

```
proposal ──────► specs ──────► design ──────► tasks ──────► implement
    │               │             │              │
   why            what           how          steps
 + scope        changes       approach      to take
```

Artifact 相互构建。每个 artifact 为下一个提供上下文。

### Artifact 类型

#### Proposal（`proposal.md`）

Proposal 在高层次上记录**意图**、**范围**和**方法**。

```markdown
# Proposal: Add Dark Mode

## Intent
Users have requested a dark mode option to reduce eye strain
during nighttime usage and match system preferences.

## Scope
In scope:
- Theme toggle in settings
- System preference detection
- Persist preference in localStorage

Out of scope:
- Custom color themes (future work)
- Per-page theme overrides

## Approach
Use CSS custom properties for theming with a React context
for state management. Detect system preference on first load,
allow manual override.
```

**何时更新 proposal：**
- 范围变化（缩小或扩大）
- 意图更清晰（对问题有更好的理解）
- 方法发生根本性转变

#### Spec（`specs/` 中的 delta spec）

Delta spec 描述相对于当前 spec 的**变更内容**。见下文 [Delta Spec](#delta-spec)。

#### Design（`design.md`）

Design 记录**技术方法**和**架构决策**。

````markdown
# Design: Add Dark Mode

## Technical Approach
Theme state managed via React Context to avoid prop drilling.
CSS custom properties enable runtime switching without class toggling.

## Architecture Decisions

### Decision: Context over Redux
Using React Context for theme state because:
- Simple binary state (light/dark)
- No complex state transitions
- Avoids adding Redux dependency

### Decision: CSS Custom Properties
Using CSS variables instead of CSS-in-JS because:
- Works with existing stylesheet
- No runtime overhead
- Browser-native solution

## Data Flow
```
ThemeProvider (context)
       │
       ▼
ThemeToggle ◄──► localStorage
       │
       ▼
CSS Variables (applied to :root)
```

## File Changes
- `src/contexts/ThemeContext.tsx` (new)
- `src/components/ThemeToggle.tsx` (new)
- `src/styles/globals.css` (modified)
````

**何时更新 design：**
- 实现表明该方法行不通
- 发现了更好的解决方案
- 依赖或约束发生变化

#### Tasks（`tasks.md`）

Tasks 是**实现清单** —— 带复选框的具体步骤。

```markdown
# Tasks

## 1. Theme Infrastructure
- [ ] 1.1 Create ThemeContext with light/dark state
- [ ] 1.2 Add CSS custom properties for colors
- [ ] 1.3 Implement localStorage persistence
- [ ] 1.4 Add system preference detection

## 2. UI Components
- [ ] 2.1 Create ThemeToggle component
- [ ] 2.2 Add toggle to settings page
- [ ] 2.3 Update Header to include quick toggle

## 3. Styling
- [ ] 3.1 Define dark theme color palette
- [ ] 3.2 Update components to use CSS variables
- [ ] 3.3 Test contrast ratios for accessibility
```

**任务最佳实践：**
- 将相关任务分组在标题下
- 使用层级编号（1.1、1.2 等）
- 保持任务足够小，能在一次会话中完成
- 说明每个任务如何验证（测试、命令或可观察结果）
- 将每组工作所需的测试和文档放在该组内，而不是放在最后的补漏组
- 完成任务时勾选它们

## Delta Spec

Delta spec 是使 OpenSpec 适用于棕地开发的关键概念。它们描述**变更内容**，而不是重述整个 spec。

### 格式

```markdown
# Delta for Auth

## ADDED Requirements

### Requirement: Two-Factor Authentication
The system MUST support TOTP-based two-factor authentication.

#### Scenario: 2FA enrollment
- GIVEN a user without 2FA enabled
- WHEN the user enables 2FA in settings
- THEN a QR code is displayed for authenticator app setup
- AND the user must verify with a code before activation

#### Scenario: 2FA login
- GIVEN a user with 2FA enabled
- WHEN the user submits valid credentials
- THEN an OTP challenge is presented
- AND login completes only after valid OTP

## MODIFIED Requirements

### Requirement: Session Expiration
The system MUST expire sessions after 15 minutes of inactivity.
(Previously: 30 minutes)

#### Scenario: Idle timeout
- GIVEN an authenticated session
- WHEN 15 minutes pass without activity
- THEN the session is invalidated

## REMOVED Requirements

### Requirement: Remember Me
(Deprecated in favor of 2FA. Users should re-authenticate each session.)
```

### Delta 章节

| 章节 | 含义 | 归档时发生什么 |
|---------|---------|------------------------|
| `## ADDED Requirements` | 新行为 | 追加到主 spec |
| `## MODIFIED Requirements` | 变更的行为 | 替换现有 requirement |
| `## REMOVED Requirements` | 弃用的行为 | 从主 spec 中删除；当 change 声明 `retire_capabilities: true` 时，移除最后一个 requirement 会退役该 capability 并删除其 spec 文件 |
| `## Purpose` | 全新 capability 的用途 | 为正在创建的主 spec 播种 Purpose；当 spec 已存在时忽略 |

### 为什么用 Delta 而不是完整 Spec

**清晰。** Delta 准确显示正在变更的内容。阅读完整 spec 时，你必须在脑中将其与当前版本做 diff。

**避免冲突。** 两个 change 可以触及同一个 spec 文件而不冲突，只要它们修改不同的 requirement。

**审查效率。** 审查者看到的是变更，而不是未变的上下文。专注于重要的事情。

**契合棕地。** 大多数工作是修改现有行为。Delta 使修改成为一等公民，而不是事后补充。

## Schema

Schema 定义工作流的 artifact 类型及其依赖关系。

### Schema 如何工作

```yaml
# openspec/schemas/spec-driven/schema.yaml
name: spec-driven
artifacts:
  - id: proposal
    generates: proposal.md
    requires: []              # No dependencies, can create first

  - id: specs
    generates: specs/**/*.md
    requires: [proposal]      # Needs proposal before creating

  - id: design
    generates: design.md
    requires: [proposal]      # Can create in parallel with specs

  - id: tasks
    generates: tasks.md
    requires: [specs, design] # Needs both specs and design first
```

**Artifact 构成依赖图：**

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

**依赖是使能条件，而不是关卡。** 它们显示可以创建什么，而不是你必须接下来创建什么。如果不需要 design，你可以跳过它。你可以在 design 之前或之后创建 specs —— 两者都只依赖 proposal。

### 内置 Schema

**spec-driven**（默认）

spec 驱动开发的标准工作流：

```
proposal → specs → design → tasks → implement
```

最适合：大多数功能工作，你希望在实现之前就 spec 达成一致。

### 自定义 Schema

为你的团队工作流创建自定义 schema：

```bash
# Create from scratch
openspec schema init research-first

# Or fork an existing one
openspec schema fork spec-driven research-first
```

**自定义 schema 示例：**

```yaml
# openspec/schemas/research-first/schema.yaml
name: research-first
artifacts:
  - id: research
    generates: research.md
    requires: []           # Do research first

  - id: proposal
    generates: proposal.md
    requires: [research]   # Proposal informed by research

  - id: tasks
    generates: tasks.md
    requires: [proposal]   # Skip specs/design, go straight to tasks
```

创建和使用自定义 schema 的完整细节请参阅[自定义](customization.md)。

## Archive

归档通过将 change 的 delta spec 合并到主 spec 并保留 change 作为历史来完成一个 change。

### 归档时发生什么

```
Before archive:

openspec/
├── specs/
│   └── auth/
│       └── spec.md ◄────────────────┐
└── changes/                         │
    └── add-2fa/                     │
        ├── proposal.md              │
        ├── design.md                │ merge
        ├── tasks.md                 │
        └── specs/                   │
            └── auth/                │
                └── spec.md ─────────┘


After archive:

openspec/
├── specs/
│   └── auth/
│       └── spec.md        # Now includes 2FA requirements
└── changes/
    └── archive/
        └── 2025-01-24-add-2fa/    # Preserved for history
            ├── proposal.md
            ├── design.md
            ├── tasks.md
            └── specs/
                └── auth/
                    └── spec.md
```

### 归档流程

1. **合并 delta。** 每个 delta spec 章节（ADDED/MODIFIED/REMOVED）都会应用到对应的主 spec。

2. **移动到归档。** change 文件夹移动到 `changes/archive/`，并带有日期前缀以便按时间排序。

3. **保留上下文。** 所有 artifact 在归档中保持完整。你随时可以回顾以理解某个 change 为何被做出。

### 为什么归档很重要

**干净的状态。** 活动 change（`changes/`）只显示进行中的工作。已完成的工作会移开。

**审计轨迹。** 归档保留每个 change 的完整上下文 —— 不仅改了什么，还有解释为什么的 proposal、解释怎么做的 design，以及展示已完成工作的 tasks。

**Spec 演进。** Spec 随着 change 被归档而有机增长。每次归档合并其 delta，逐步构建出全面的规范。

## 各部分如何协同

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                              OPENSPEC FLOW                                   │
│                                                                              │
│   ┌────────────────┐                                                         │
│   │  1. START      │  /opsx:propose (core) or /opsx:new (expanded)           │
│   │     CHANGE     │                                                         │
│   └───────┬────────┘                                                         │
│           │                                                                  │
│           ▼                                                                  │
│   ┌────────────────┐                                                         │
│   │  2. CREATE     │  /opsx:ff or /opsx:continue (expanded workflow)         │
│   │     ARTIFACTS  │  Creates proposal → specs → design → tasks              │
│   │                │  (based on schema dependencies)                         │
│   └───────┬────────┘                                                         │
│           │                                                                  │
│           ▼                                                                  │
│   ┌────────────────┐                                                         │
│   │  3. IMPLEMENT  │  /opsx:apply                                            │
│   │     TASKS      │  Work through tasks, checking them off                  │
│   │                │◄──── Update artifacts as you learn                      │
│   └───────┬────────┘                                                         │
│           │                                                                  │
│           ▼                                                                  │
│   ┌────────────────┐                                                         │
│   │  4. VERIFY     │  /opsx:verify (optional)                                │
│   │     WORK       │  Check implementation matches specs                     │
│   └───────┬────────┘                                                         │
│           │                                                                  │
│           ▼                                                                  │
│   ┌────────────────┐     ┌──────────────────────────────────────────────┐    │
│   │  5. ARCHIVE    │────►│  Delta specs merge into main specs           │    │
│   │     CHANGE     │     │  Change folder moves to archive/             │    │
│   └────────────────┘     │  Specs are now the updated source of truth   │    │
│                          └──────────────────────────────────────────────┘    │
│                                                                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

**良性循环：**

1. Spec 描述当前行为
2. Change 提议修改（以 delta 形式）
3. 实现使 change 成为现实
4. 归档将 delta 合并进 spec
5. Spec 现在描述新行为
6. 下一个 change 基于更新后的 spec 构建

## 术语表

| 术语 | 定义 |
|------|------------|
| **Artifact** | change 中的文档（proposal、design、tasks 或 delta spec） |
| **Archive** | 完成 change 并将其 delta 合并到主 spec 的过程 |
| **Change** | 对系统的提议修改，打包为包含 artifact 的文件夹 |
| **Delta spec** | 描述相对于当前 spec 的变更（ADDED/MODIFIED/REMOVED）的 spec |
| **Domain** | spec 的逻辑分组（例如 `auth/`、`payments/`） |
| **Requirement** | 系统必须具备的特定行为 |
| **Scenario** | requirement 的具体示例，通常采用 Given/When/Then 格式 |
| **Schema** | artifact 类型及其依赖关系的定义 |
| **Spec** | 描述系统行为的规范，包含 requirement 和 scenario |
| **Source of truth** | `openspec/specs/` 目录，包含当前已达成一致的行为 |

## 后续步骤

- [入门](getting-started.md) - 实际的第一步
- [工作流](workflows.md) - 常见模式以及何时使用它们
- [命令](commands.md) - 完整命令参考
- [自定义](customization.md) - 创建自定义 schema 并配置你的项目
