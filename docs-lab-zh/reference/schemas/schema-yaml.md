# schema.yaml

> 模式定义的每个字段，用于阅读或编写模式。

`schema.yaml` 列出工作流创建的规划文件。它还定义它们的顺序以及向实现的交接。

## 位置

项目模式位于 `openspec/schemas/<name>/` 下：

```text
openspec/schemas/review-first/
├── schema.yaml
└── templates/
    ├── proposal.md
    └── tasks.md
```

OpenSpec 在三个位置检查该目录。第一个匹配的胜出。

| 副本 | 目录 |
|---|---|
| **1. 项目** | `<project>/openspec/schemas/<name>/` |
| **2. 用户，macOS 和 Linux** | `~/.local/share/openspec/schemas/<name>/` |
| **2. 用户，Windows** | `%LOCALAPPDATA%\openspec\schemas\<name>\` |
| **3. 包** | 随 CLI 安装的模式 |

如果设置了 `XDG_DATA_HOME`，用户目录在所有平台上移到 `$XDG_DATA_HOME/openspec/schemas/<name>/`。

目录名是 `--schema`、`config.yaml` 和 [`.openspec.yaml`](../configuration/change-metadata.md#schema) 使用的查找键。如果 `name` 字段与目录名不同，OpenSpec 仍使用目录名查找。

[`openspec schema which <name>`](../cli.md#openspec-schema-which) 打印活动目录以及它遮蔽的任何低优先级副本。

## 顶层字段

| 字段 | 契约 |
|---|---|
| `name` | **必需。** 作为模式名称存储的非空字符串。查找仍使用目录名。 |
| `version` | **必需。** 作为模式修订存储的正整数。该值不改变 OpenSpec 的行为。 |
| `description` | 由 `openspec schemas` 打印的可选字符串。没有值时，模式没有描述。 |
| `artifacts` | **必需。** 非空的[产物条目](#artifact-fields)列表。 |
| `apply` | 可选的 [apply 设置](#apply-fields)。没有该块时，OpenSpec 使用 [apply 默认值](#apply-defaults)。 |

## 产物字段

`artifacts` 下的每个条目定义一个规划文件或一组文件。

| 字段 | 契约 |
|---|---|
| `id` | **必需。** 在依赖、项目规则、命令和 apply 设置中使用的唯一非空字符串。 |
| `generates` | **必需。** 告诉智能体在变更文件夹内何处写入产物的相对路径或 glob。 |
| `description` | **必需。** 在发送给智能体的指令中标记该产物的字符串。 |
| `template` | **必需。** 指向模式 `templates/` 文件夹中产物格式的相对路径。 |
| `instruction` | 告诉智能体要生成什么内容的可选指导。 |
| `requires` | 必须先完成的产物 ID 列表。默认：`[]`。 |

### `generates`

路径从变更文件夹开始。对于名为 `add-auth` 的变更：

```yaml
generates: proposal.md
```

产物位于这里：

```text
openspec/changes/add-auth/proposal.md
```

glob 可以匹配多个文件：

```yaml
generates: specs/**/*.md
```

这匹配 `openspec/changes/add-auth/specs/` 下的 Markdown 文件。

OpenSpec 识别 `generates` 中的这些 glob 形式：

- **通配符和字符类**：包含 `*`、`?` 或 `[` 的值，例如 `specs/**/*.md` 和 `review-[ab].md`。
- **花括号展开**：备选项如 `review-{api,ui}.md`，范围如 `file-{1..3}.md`。
- **Extglob**：模式如 `@(proposal|design).md`、`+(proposal|design).md` 和 `!(proposal|design).md`。

**字面文件名**：单独的前导 `!` 不构成 glob。使用 `generates: '!review.md'` 来命名该文件。普通括号如 `(proposal|design).md` 和单元素花括号如 `review-{api}.md` 也保持字面。

OpenSpec 拒绝绝对路径、包含 `..` 段的路径，以及花括号或括号嵌套超过 16 层的 glob，例如 `{a,{b,{c,...}}}`。真实模式只需要一到两层。它还拒绝花括号展开超过 1,024 个模式的 glob，例如 `{a,b}` 重复十一次或像 `file-{1..5000}.md` 这样的范围。错误信息为 `Artifact output pattern expands to more than 1024 patterns`。真实模式展开为少数几个。

#### 完成

OpenSpec 检查输出是否存在。它不读取文件来判断产物是否完成。

| `generates` 值 | 何时完成 |
|---|---|
| `proposal.md` | 该文件存在。 |
| `specs/**/*.md` | glob 至少匹配一个文件。 |

### `template`

路径从模式的 `templates/` 文件夹开始。在 `review-first` 模式中：

```yaml
template: proposal.md
```

OpenSpec 读取此文件：

```text
openspec/schemas/review-first/templates/proposal.md
```

OpenSpec 把模板内容作为输出格式交给智能体。它不会把模板复制到变更文件夹。

OpenSpec 拒绝绝对路径和包含 `..` 段的路径。

### `requires`

- **依赖**：`requires` 中的每个 ID 必须指向同一模式中的另一个产物。
- **就绪状态**：产物在其所有依赖完成后变为就绪。
- **无效图**：缺失的 ID、重复的 ID 和依赖循环会导致校验失败。
- **并列**：当多个产物就绪时，它们在 `artifacts` 中的顺序决定 OpenSpec 先返回哪一个。

## Apply 字段

`apply` 定义实现开始前必须存在什么。

| 字段 | 契约 |
|---|---|
| `requires` | **必需。** 在 apply 指令变为就绪之前必须存在的产物非空列表。 |
| `tracks` | 变更文件夹中 Markdown 任务文件的可选相对路径或 glob。默认：`null`。 |
| `instruction` | apply 就绪时发送给智能体的可选指导。OpenSpec 默认使用内置指导。 |

产物的 `requires` 控制规划顺序。`apply.requires` 控制 apply 指令何时就绪。

### `tracks`

路径从变更文件夹开始。对于名为 `add-auth` 的变更，`tracks: tasks.md` 读取：

```text
openspec/changes/add-auth/tasks.md
```

像 `tracks: "**/tasks.md"` 这样的 glob 读取每个匹配文件，例如 `backend/tasks.md` 和 `frontend/tasks.md`。OpenSpec 合并它们的任务和进度。为产物的 `generates` 字段使用相同的值，以便 status 和 list 跟踪相同的文件。`generates` 的花括号限制（16 层深、1,024 个展开模式）在这里同样适用。

如果没有文件匹配或匹配的文件不包含带任务文本的复选框，apply 保持受阻。OpenSpec 统计这些复选框形式：

```markdown
- [ ] Pending task
- [x] Completed task
* [X] Completed task
+ [ ] Pending task
1. [ ] Pending task
2) [x] Completed task
```

任何 Markdown 列表标记都可以：`-`、`*`、`+`，或最多九位数字后跟 `.` 或 `)`。允许前导空格。任务的文本可以换行到下面的行。OpenSpec 把换行行读作任务的一部分，直到空行、标题、代码围栏或另一个列表项。[spec-driven 页面的 tasks.md 一节](spec-driven/index.md#tasksmd)定义了默认模式生成的更严格格式。

被跟踪的文件驱动 apply 状态：

- **`blocked`**：没有文件匹配，或没有可读文件包含带任务文本的复选框。
- **`ready`**：至少有一个任务待处理，或某个匹配文件无法读取而另一个提供了任务。
- **`all_done`**：每个被跟踪的任务都已勾选且每个匹配文件都已读取。

如果匹配文件无法读取，apply 保留可读文件的任务和进度，但不会把变更标记为 `all_done`。[Apply JSON 输出](../cli.md#openspec-instructions) 标识每个不可用文件及原因。

OpenSpec 拒绝绝对路径和包含 `..` 段的路径。

### Apply 默认值

| 行为 | 默认 |
|---|---|
| 必需产物 | 模式中的每个产物 |
| 进度跟踪 | 无被跟踪文件 |
| 智能体指导 | 内置 apply 指导 |

## 完整示例

```yaml
name: review-first
version: 1
description: Proposal and implementation checklist

artifacts:
  - id: proposal
    generates: proposal.md
    description: Why the change is needed and what it affects
    template: proposal.md
    instruction: |
      Explain the problem, the proposed change, and its impact.
    requires: []

  - id: tasks
    generates: tasks.md
    description: Trackable implementation checklist
    template: tasks.md
    instruction: |
      Break the approved proposal into ordered implementation tasks.
    requires:
      - proposal

apply:
  requires:
    - tasks
  tracks: tasks.md
  instruction: |
    Work through the pending tasks and mark each one complete.
```

## 校验

[`openspec schema validate <name>`](../cli.md#openspec-schema-validate) 检查：

- 字段类型和必需字段
- 相对路径
- 产物 ID、依赖和循环
- `apply.requires` ID：每个必须是模式中的产物
- 模板文件

带有未知 `apply.requires` ID 的模式不会加载，因此使用它的每个命令都会报告该错误。

当 `apply.tracks` 与某个产物的 `generates` 值不完全相等时，校验会警告但不失败。OpenSpec 通过比较这两个字符串找到被跟踪的产物，因此任何其他情况都会使它无法判断该文件属于哪个产物的进度。这包括像 `task.md` 这样的拼写错误，也包括 `tracks: tasks/main.md` 对 `generates: tasks/*.md`，其中 glob 确实产生该文件但字符串仍然不同。apply 无论如何都会继续读取该文件，但 `openspec list` 和 `openspec status` 改为统计 `tasks.md`。

校验不会捕获这些错误：

| 错误 | 会发生什么 |
|---|---|
| 字段拼写错误，例如 `instrution` | OpenSpec 忽略它。校验不报告该拼写错误。 |
| `name` 与模式目录不同 | 校验通过。OpenSpec 仍使用目录名查找。 |
