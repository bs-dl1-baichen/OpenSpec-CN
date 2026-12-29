# 快速开始

本指南解释 OpenSpec 在你安装并初始化之后如何工作。安装说明请参见[主 README](../README.md#quick-start) 或[安装指南](installation.md)。对整个文档集都不熟悉？[文档首页](README.md) 给出了完整地图。

> **我在哪里输入这些命令？** 有两个地方，把它们搞混是最常见的早期失误。
>
> - `openspec ...` 命令（如 `openspec init`）在你的**终端**中运行。
> - `/opsx:...` 命令（如 `/opsx:propose`）在你的 **AI 助手的聊天**中运行，也就是你让它写代码的同一个输入框。
>
> 没有单独的"交互模式"需要启动。你只需在聊天中输入斜杠命令，你的助手就会接手。完整解释：[命令如何工作](how-commands-work.md)。

## 你的前五分钟

整个循环，每一步都标注了它发生的位置：

```text
TERMINAL   $ curl -fsSL https://raw.githubusercontent.com/Fission-AI/OpenSpec/main/scripts/binary/install.sh | sh
TERMINAL   $ cd your-project && openspec init
AI CHAT      /opsx:explore                    (optional: think it through first)
AI CHAT      /opsx:propose add-dark-mode      (AI drafts the plan; you review it)
AI CHAT      /opsx:apply                      (AI builds it)
AI CHAT      /opsx:archive                    (specs updated, change filed away)
```

两个终端步骤完成设置，然后你就生活在聊天中了。（Windows、npm 及其他安装方式见[安装](installation.md)。）本指南的其余部分会展开说明每一步做什么以及你会看到什么。

**不想自己动手做终端部分？** 把[设置提示词](installation.md#使用你的-ai-助手安装)粘贴给你的助手，它会处理这两行，然后报告它创建了什么。

> **还不确定要构建什么？从 `/opsx:explore` 开始。** 它是一个无风险的思考伙伴，会阅读你的代码库、权衡选项，并在写下任何代码之前把一个模糊的想法打磨成具体的计划。当图景清晰后，它会移交给 `/opsx:propose`。这是与一个否则会自信地构建错误东西的 AI 合作时最好的单一习惯。参见[探索指南](explore.md)。

## 工作原理

OpenSpec 帮助你和你的 AI 编码助手在写下任何代码之前就"要构建什么"达成一致。

**默认快捷路径（core profile）：**

```text
/opsx:explore ──► /opsx:propose ──► /opsx:apply ──► /opsx:sync ──► /opsx:archive
   (optional)
```

当你在琢磨要做什么时，从 `/opsx:explore` 开始；当你已经知道时，直接跳到 `/opsx:propose`。Explore 在默认 profile 中，所以它始终在你需要时可用。

**扩展路径（自定义工作流选择）：**

```text
/opsx:new ──► /opsx:ff or /opsx:continue ──► /opsx:apply ──► /opsx:verify ──► /opsx:archive
```

默认的全局 profile 是 `core`，包含 `propose`、`explore`、`apply`、`update`、`sync` 和 `archive`。你可以用 `openspec config profile` 启用扩展工作流命令，然后运行 `openspec update`。

## OpenSpec 创建了什么

运行 `openspec init` 之后，你的项目具有以下结构：

```
openspec/
├── specs/              # Source of truth (your system's behavior)
│   └── <domain>/
│       └── spec.md
├── changes/            # Proposed updates (one folder per change)
│   └── <change-name>/
│       ├── proposal.md
│       ├── design.md
│       ├── tasks.md
│       └── specs/      # Delta specs (what's changing)
│           └── <domain>/
│               └── spec.md
└── config.yaml         # Project configuration (optional)
```

**两个关键目录：**

- **`specs/`** - 事实来源。这些 spec 描述你的系统当前如何行为。按领域组织（例如 `specs/auth/`、`specs/payments/`）。

- **`changes/`** - 提议的修改。每个 change 都有自己的文件夹，包含所有相关产物。当一个 change 完成时，它的 spec 合并进主 `specs/` 目录。

## 理解产物

每个 change 文件夹包含指导工作的产物：

| 产物 | 用途 |
|----------|---------|
| `proposal.md` | "为什么"和"做什么"——记录意图、范围和方式 |
| `specs/` | 展示 ADDED/MODIFIED/REMOVED 需求的 delta spec |
| `design.md` | "怎么做"——技术方案和架构决策 |
| `tasks.md` | 带复选框的实现清单 |

**产物层层构建：**

```
proposal ──► specs ──► design ──► tasks ──► implement
   ▲           ▲          ▲                    │
   └───────────┴──────────┴────────────────────┘
            update as you learn
```

在实现过程中了解更多时，你随时可以回头完善较早的产物。

## delta spec 如何工作

delta spec 是 OpenSpec 中的关键概念。它们展示相对于你当前 spec 正在变化的内容。

### 格式

delta spec 使用分节来指示变更类型：

```markdown
# Delta for Auth

## ADDED Requirements

### Requirement: Two-Factor Authentication
The system MUST require a second factor during login.

#### Scenario: OTP required
- GIVEN a user with 2FA enabled
- WHEN the user submits valid credentials
- THEN an OTP challenge is presented

## MODIFIED Requirements

### Requirement: Session Timeout
The system SHALL expire sessions after 30 minutes of inactivity.
(Previously: 60 minutes)

#### Scenario: Idle timeout
- GIVEN an authenticated session
- WHEN 30 minutes pass without activity
- THEN the session is invalidated

## REMOVED Requirements

### Requirement: Remember Me
(Deprecated in favor of 2FA)
```

### 归档时会发生什么

当你归档一个 change 时：

1. **ADDED** 需求被追加到主 spec
2. **MODIFIED** 需求替换现有版本
3. **REMOVED** 需求从主 spec 中删除

change 文件夹移动到 `openspec/changes/archive/` 以保留审计历史。

## 示例：你的第一个 change

让我们走查为应用添加深色模式的过程。

### 1. 启动 change（默认）

```text
You: /opsx:propose add-dark-mode

AI:  Created openspec/changes/add-dark-mode/
     ✓ proposal.md — why we're doing this, what's changing
     ✓ specs/       — requirements and scenarios
     ✓ design.md    — technical approach
     ✓ tasks.md     — implementation checklist
     Ready for implementation!
```

如果你启用了扩展工作流 profile，也可以分两步完成：`/opsx:new` 然后 `/opsx:ff`（或增量地使用 `/opsx:continue`）。

### 2. 创建了什么

**proposal.md** - 记录意图：

```markdown
# Proposal: Add Dark Mode

## Intent
Users have requested a dark mode option to reduce eye strain
during nighttime usage.

## Scope
- Add theme toggle in settings
- Support system preference detection
- Persist preference in localStorage

## Approach
Use CSS custom properties for theming with a React context
for state management.
```

**specs/ui/spec.md** - 展示新需求的 delta：

```markdown
# Delta for UI

## ADDED Requirements

### Requirement: Theme Selection
The system SHALL allow users to choose between light and dark themes.

#### Scenario: Manual toggle
- GIVEN a user on any page
- WHEN the user clicks the theme toggle
- THEN the theme switches immediately
- AND the preference persists across sessions

#### Scenario: System preference
- GIVEN a user with no saved preference
- WHEN the application loads
- THEN the system's preferred color scheme is used
```

**tasks.md** - 实现清单：

```markdown
# Tasks

## 1. Theme Infrastructure
- [ ] 1.1 Create ThemeContext with light/dark state
- [ ] 1.2 Add CSS custom properties for colors
- [ ] 1.3 Implement localStorage persistence

## 2. UI Components
- [ ] 2.1 Create ThemeToggle component
- [ ] 2.2 Add toggle to settings page
- [ ] 2.3 Update Header to include quick toggle

## 3. Styling
- [ ] 3.1 Define dark theme color palette
- [ ] 3.2 Update components to use CSS variables
```

### 3. 实现

```
You: /opsx:apply

AI:  Working through tasks...
     ✓ 1.1 Created ThemeContext with light/dark state
     ✓ 1.2 Added CSS custom properties to globals.css
     ✓ 1.3 Implemented localStorage persistence
     ✓ 2.1 Created ThemeToggle component
     ...
     All tasks complete!
```

在实现过程中，如果你发现 design 需要调整，只需更新产物然后继续。

### 4. 归档

```
You: /opsx:archive

AI:  Archiving add-dark-mode...
     ✓ Merged specs into openspec/specs/ui/spec.md
     ✓ Moved to openspec/changes/archive/2025-01-24-add-dark-mode/
     Done! Ready for the next feature.
```

你的 delta spec 现在是主 spec 的一部分，记录了你的系统如何工作。

## 验证与审查

使用 CLI 检查你的 change：

```bash
# List active changes
openspec list

# View change details
openspec show add-dark-mode

# Validate spec formatting
openspec validate add-dark-mode

# Interactive dashboard
openspec view
```

## 后续步骤

- [先探索](explore.md) - 在做出承诺之前使用 `/opsx:explore` 把想法想清楚
- [审查 change](reviewing-changes.md) - 在写下任何代码之前，检查 AI 起草的计划中的哪些内容
- [编写好的 spec](writing-specs.md) - 强有力的需求与场景长什么样
- [在现有项目中使用 OpenSpec](existing-projects.md) - 在大型棕地代码库上起步
- [编辑与迭代 change](editing-changes.md) - 更新产物、回退、协调手动编辑
- [核心概念一览](overview.md) - 一页纸上的完整心智模型
- [示例与配方](examples.md) - 真实的 change，从头到尾
- [工作流](workflows.md) - 常见模式以及何时使用每个命令
- [命令](commands.md) - 所有斜杠命令的完整参考
- [概念](concepts.md) - 更深入地理解 spec、change 和 schema
- [自定义](customization.md) - 让 OpenSpec 按你的方式工作
- [Stores](stores-beta/user-guide.md) - 规划跨越仓库或团队？把它放在独立的仓库中（beta）
- [FAQ](faq.md) 和[故障排查](troubleshooting.md) - 当你卡住时
