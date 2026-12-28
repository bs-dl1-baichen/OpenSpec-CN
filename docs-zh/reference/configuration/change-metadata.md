# 变更元数据（.openspec.yaml）

> 每个变更所存储元数据的受支持字段和校验规则。

## 位置

每个变更把元数据保存在 `openspec/changes/<change-name>/.openspec.yaml`，紧挨着它的产物。创建变更时会写入该文件，填好 `created` 以及 `schema` 或 `preset` 之一。

## 字段

| 键 | 类型 | 必需 | 作用 |
| --- | --- | --- | --- |
| `schema` | string | 除非设置了 `preset` | 此变更遵循的工作流模式 |
| `preset` | string | 否 | 此变更使用的预设，代替模式 |
| `created` | string, YYYY-MM-DD | 否 | 记录变更创建的日期 |
| `goal` | string | 否 | 记录变更旨在做什么 |
| `affected_areas` | list of strings | 否 | 记录变更预期触及的区域 |
| `initiative` | map: `store` 和 `id` | 否 | 记录此变更所属的倡议 |
| `skip_specs` | boolean | 否 | 声明变更不产生规范增量，因此零增量可通过校验 |
| `retire_capabilities` | boolean | 否 | 授权归档删除此变更清空的能力 |

### schema

此变更遵循的工作流模式。它在创建变更时设置，并优先于项目配置，因此即使之后 `openspec/config.yaml` 改变，变更也保持其模式。运行 [`openspec schemas`](../cli.md#openspec-schemas) 列出可用的模式名称。

### preset

此变更使用的[预设](../../customize/presets.md)名称。变更从预设获得其模式，因此不需要 `schema`。如果两者都设置，`schema` 被忽略。

预设必须在 `openspec/config.yaml` 中链接。如果没有，处理该变更的命令会报错停止。

### initiative

此变更所属的倡议，由存储 id 和倡议 id 表示，均为 kebab-case：

```yaml
initiative:
  store: platform-specs
  id: unify-billing
```

除 `store` 和 `id` 之外的键会被拒绝。目前没有命令读取该链接。

### skip_specs

声明变更有意不产生规范增量：纯重构、工具或文档变更。设置后，校验接受零增量，且会生成规范文件的产物计为完成。在 specs/ 下存在规范文件时设置它会导致校验错误。

### retire_capabilities

授权归档退役一个能力。当此变更的 REMOVED 增量移除某个能力的最后一个需求时，归档会删除该能力的主规范而不是停止。该标志存在是因为删除只能从 git 恢复，因此由作者决定。

### 扩展键

以小写 `x-` 开头的顶层键属于你，用于其他工具或你的团队在变更旁保存的数据，例如跟踪器 id 或负责人：

```yaml
schema: spec-driven
x-tracker: SB-5497
x-jiraKey: ABC-1
x-owner:
  team: payments
```

- **名称**：小写 `x-` 前缀后跟至少一个字符，任何位置都没有空白。前缀之后任何大小写或拼写都可以，因此 `x-jiraKey` 和 `x-trackerID` 合格。`X-Tracker`、单独的 `x-` 和 `x- tracker` 不合格，会被报告为未知键。
- **值**：任何 YAML 值。OpenSpec 不读取也不校验它，它不改变任何行为。
- **范围**：仅顶层。`initiative` 内的 `x-` 键仍会被拒绝，就像那里的任何其他键一样。
- **校验**：扩展键从不被报告为未知，因此 `openspec validate --strict` 在携带它们的变更上通过。
- **归档**：文件随变更原样移动，包括扩展键。

## 示例

一个填好的 .openspec.yaml：

```yaml
schema: spec-driven
created: 2026-08-14
goal: Add magic-link login to the API
affected_areas:
  - auth
  - api
```

## 校验

每当命令写入或读取该文件时都会校验它。未通过校验的写入会抛出异常且不写入任何内容。读取现有文件时，无效 YAML、违反契约的字段或不可用的模式名称都会失败。文件缺失不是错误，变更被视为没有元数据。

与 [config.yaml](config-yaml.md) 不同，错误的值从不会带警告地被丢弃。元数据错误会停止命令。

- **未知顶层键**：OpenSpec 忽略它们。`status`、`instructions`、`validate` 和 `archive` 报告它们没有效果。JSON 输出在其结构化结果中携带该警告。[扩展键](#extension-keys) 不是未知键，从不被报告。
- **严格校验**：`openspec validate --strict` 把未知键警告视为失败。仅额外键为扩展键的变更通过。
