# 生命周期动作

> 在 OpenSpec 工作流的关键检查点添加可复用动作。

生命周期动作让你在智能体工作流的特定检查点添加步骤。例如，把新建的变更链接到一个 issue、在实现前对照当前外部需求检查其计划，或在工作开始时更新 issue。当动作的时点很重要时使用它们，而不是用来描述智能体应如何完成日常工作。

## 何时使用生命周期动作

从适合该任务的最简单机制开始。把交付某个特定变更所需的工作放在它的任务中，把反复出现的项目约定放在[项目配置](project-config.md)中。

| 使用 | 何时 | 示例 |
| --- | --- | --- |
| `tasks.md` | 交付此变更所需的工作 | 实现端点并添加回归测试。 |
| `context` | 项目事实和约束 | 我们使用 PostgreSQL，并在 Linear 中跟踪工作。 |
| `rules` | 规划产物应如何编写 | 提供时在提案中包含来源 issue 的 URL。 |
| `operations` | 智能体应如何完成日常工作 | 在标记任务完成前运行相关测试。 |
| `lifecycle` | 在有意义的检查点执行的可复用离散动作 | 在实现编辑前把关联的 issue 移到 In Progress。 |

`operations.apply` 中的指令也可以要求智能体更新 issue。当明确的时点、具名可复用动作、它自己的确认模式，或与其他动作的顺序很重要时，使用生命周期动作。避免在任务和动作中重复相同的工作。

使用 Verify 对实现与计划进行更全面的评估，当你想要更独立的评审时，最好在全新的智能体会话中进行。对于必须可靠运行（无论智能体如何）的检查和更新，使用 CI 或外部自动化。

## 工作原理

定义一次动作，然后选择智能体何时以及如何运行它。

![配置模型：显示一个 mode: auto 的 Trigger 通过 on 连接到 change.apply.before Hook，并通过 action 连接到 start-issue Action（其 instruction 为 Mark issue as In Progress）](../diagrams/lifecycle-action-model.svg)

| 概念 | 含义 |
| --- | --- |
| **动作（Action）** | 智能体应该做什么。 |
| **钩子（Hook）** | 工作流中的一个具名检查点。 |
| **触发器（Trigger）** | 指定在某个钩子上运行哪个动作以及以何种模式运行。 |
| **模式（Mode）** | 智能体是自动运行动作还是先询问。 |

## 设置你的第一个动作

例如，在实现开始时保持 issue 跟踪器最新。本示例使用 Linear，并假设你的智能体可以访问具有更新 issue 权限的 Linear 集成。请根据你团队的工作流调整状态名称。

### 询问你的智能体

```text
/openspec Help me set up a lifecycle action that automatically moves a change's linked Linear issue from Todo to In Progress when implementation begins. Skip changes without a linked issue and don't move issues backward.
```

你的智能体应提出该动作及其触发器，然后在编辑你的配置之前询问。

### 自己配置

把以下内容添加到 `openspec/config.yaml`（或你的[存储的配置](../multi-repo/stores.md)）：

```yaml
lifecycle:
  actions:
    start-issue:
      title: Mark issue as In Progress
      instructions: |
        Find the Linear issue linked in the change's proposal.
        If no issue is linked, skip this action. If the link is ambiguous, ask.
        Move the issue from Todo to In Progress only.
        Leave issues in other statuses unchanged.
        Report any failed lookup or update; continue without it.

  triggers:
    - on: change.apply.before
      action: start-issue
      mode: auto
```

在变更的提案中包含 issue URL，然后像往常一样让智能体实现该变更。在实现编辑开始之前，智能体会被指示更新该 issue。你不需要单独调用该动作。

如果你已经有 `lifecycle:` 块，请把动作和触发器添加到其中，而不是创建第二个块。运行 `openspec lifecycle actions` 检查你的配置；针对特定存储时加上 `--store <id>`。该命令列出动作而不执行它们。

## 你的智能体收到什么

当你的智能体开始一个 OpenSpec 操作时，它会读取该操作的指令。对于 Apply，这意味着类似这样的命令：

```bash
openspec instructions apply --change add-rate-limit --json
```

OpenSpec 解析已配置的动作，并把它们与正常工作流指令一起包含在初始响应中。

![指令交付流程：当智能体开始 Apply 时，它运行 openspec instructions apply；CLI 返回工作流和生命周期指令而不执行动作，智能体在实现变更前处理 change.apply.before](../diagrams/lifecycle-instruction-delivery.svg)

上述示例的响应中生命周期部分如下：

```json
{
  "lifecycle": {
    "before": [
      {
        "id": "start-issue",
        "mode": "auto",
        "title": "Mark issue as In Progress",
        "instructions": "Find the Linear issue linked in the change's proposal.\nIf no issue is linked, skip this action. If the link is ambiguous, ask.\nMove the issue from Todo to In Progress only.\nLeave issues in other statuses unchanged.\nReport any failed lookup or update; continue without it."
      }
    ],
    "handling": "...instructions for when and how to run the actions..."
  }
}
```

响应只展示了一部分，处理指令已缩写。OpenSpec 解析动作。你的智能体在指定的检查点使用其现有工具、权限和上下文来处理它们。

`before` 和 `completed` 动作都会在操作开始时加载。它们与正常工作共享智能体的上下文窗口；它们不会自动启动单独的会话。保持动作聚焦。对于受益于全新上下文的大型评审，请使用单独的工作流。

Create 和 Archive 通过各自的指令命令遵循相同的交付模式。完整约定见 [CLI 参考](../reference/cli.md#openspec-instructions)。

## 动作何时运行

OpenSpec 有六个内置钩子：创建、应用和归档变更之前与之后。它们融入你已经在使用的工作流；它们不添加新阶段。

| 钩子 | 何时运行 |
| --- | --- |
| `change.create.before` | 创建变更之前。 |
| `change.create.completed` | 变更创建之后、写入任何规划产物之前。 |
| `change.apply.before` | 当工作就绪时，开始或恢复实现之前。 |
| `change.apply.completed` | 当被跟踪的任务完成时，或实现完成但没有任务跟踪时。 |
| `change.archive.before` | 在同步规范或把变更移到归档之前，且在需要时用户已确认归档之后。 |
| `change.archive.completed` | 变更移到归档之后，即使规范未同步。 |

创建变更不等于完成其计划。要在实现前检查计划，请使用 `change.apply.before`。

### 模式

| 模式 | 会发生什么 | 用于 |
| --- | --- | --- |
| `auto` | 不先询问直接运行。 | 例行动作，例如把关联的 issue 移到 In Progress。 |
| `suggest` | 提供该动作并等待你的回答。 | 可选步骤，例如起草发布说明条目。 |

使用 `suggest` 时，你的智能体可能会问："为这个变更起草发布说明？"如果你接受，它运行该动作。如果你拒绝，它跳过该动作并继续。标题和可选描述帮助你决定。

使用 `auto` 时，当动作需要你的输入，智能体仍可以提问。两种模式都尊重智能体的正常工具权限。

用 `mode` 决定智能体在运行动作前是否询问。用动作的 `instructions` 决定当它发现问题时会发生什么。

你可以把一个动作挂到多个钩子上，或在同一个钩子上运行多个动作。同一钩子上的动作按触发器顺序运行。

## 可以做什么

生命周期动作有助于在工作流推进时保持工作之间的连接。

| 示例 | 钩子 |
| --- | --- |
| 在创建重复变更之前标记重叠的活动变更。 | `change.create.before` |
| 如果提供了来源 issue，在其上记录新的变更 ID。 | `change.create.completed` |
| 把计划与关联 issue 的当前需求进行比较，或把 issue 标记为 In Progress。 | `change.apply.before` |
| 如果符合你团队的工作流，在实现完成时把关联 issue 移到 In Review。 | `change.apply.completed` |
| 如果你团队在合并后归档，检查关联的拉取请求是否已合并。 | `change.archive.before` |
| 把已归档变更的位置添加到关联 issue。 | `change.archive.completed` |

这些是可以适配你工具的示例，而不是 OpenSpec 内置的集成。使用显式的 issue 或拉取请求链接。Apply 完成并不意味着工作已验证或已合并，归档也不一定意味着已交付。

你不需要集成就能使用生命周期动作。例如，配置一个归档后的可选交接：

```text
/openspec Help me set up a lifecycle action that offers to draft a release-note entry after archiving a change. If I accept, draft it from the archived artifacts for my review without publishing anything.
```

## 编写有效的动作

- **保持动作聚焦：** 指定预期结果、要使用的工具或证据，以及何时跳过。避免大型评审或重复正常工作流的指令。
- **处理缺失输入和失败：** 说明当 issue 未链接、工具不可用或检查失败时该怎么做。指定是继续还是询问用户。
- **让动作可安全重复：** 写入前检查当前状态，避免重复的评论或链接，绝不无意中把 issue 向后移动。

例如，不要写"更新 issue"，而是写"找到关联的 issue。如果它处于 Todo，把它移到 In Progress。其他状态保持不变。报告任何失败的更新。"

如果动作需要运行现有脚本，把命令和处理其输出的说明放在 `instructions` 中。智能体使用其可用工具运行它；没有单独的 `command:` 字段。

## 须知

- **执行：** 动作是智能体指令，不是后台任务或保证的事件交付。直接的 CLI 命令（如 `openspec new change` 和 `openspec archive`）不会运行动作。
- **强制：** 动作可以要求智能体暂停或报告失败，但 OpenSpec 不会把动作结果强制为策略门禁。对于必须独立于智能体运行或阻止合并的检查，请使用 CI。
- **重复和中断的运行：** 当你恢复 Apply 或重新访问已完成的工作时，动作可能再次运行。OpenSpec 不跟踪动作执行，也不自动重试失败的更新。恢复已有变更不会重放 Create 动作，创建失败会跳过 `change.create.completed`。
- **配置：** 工作流使用其初始指令读取时的动作列表。配置修改在下一次操作时生效。运行 `openspec lifecycle actions` 诊断无效配置；返回的生命周期错误会停止相关编辑。
- **预设：** 如果变更使用[预设](presets.md)，预设的动作先于项目的动作运行。一个动作不能在两者中使用相同的名称。

升级 OpenSpec 后，运行 `openspec update` 刷新你的技能。

确切语法和校验规则见[配置参考](../reference/configuration/config-yaml.md#lifecycle)，特定操作的行为见 [CLI 参考](../reference/cli.md#openspec-instructions)。

在构建自己的工作流？定义一个 `custom.` 钩子，并使用 [`openspec lifecycle actions --at <hook>`](../reference/cli.md#openspec-lifecycle-actions) 从你自己的技能或编排器中获取它的动作。
