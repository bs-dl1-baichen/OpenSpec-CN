# 项目配置（config.yaml）

> openspec/config.yaml 的每个字段：此项目规划所用的模式、上下文和规则。

## 位置

每个 OpenSpec 项目把配置文件保存在项目根目录的 `openspec/config.yaml`。

## 字段

| 键 | 类型 | 必需 | 作用 |
| --- | --- | --- | --- |
| `schema` | string | 是 | 此项目的变更遵循的工作流模式 |
| `context` | string | 否 | 注入到每个产物、apply 和 archive |
| `rules` | map: artifact ID → list of strings | 否 | 添加到某个产物内置指导的额外规则 |
| `operations` | map: operation → guidance list | 否 | apply 和 archive 工作的建议性指导 |
| `store` | string 或 map | 否 | 当此 openspec/ 仅含配置时的回退 OpenSpec 根目录 |
| `references` | list | 否 | 其规范被索引到指令中的存储 |
| `skillsScope` | string: `project` | 否 | 团队在此仓库中保留 OpenSpec 的技能 |
| `lifecycle` | map: `actions`、`triggers` | 否 | 附加到工作流钩子的智能体动作 |
| `presets` | list | 否 | 此项目的变更可以使用的预设 |

无效字段从不会使命令失败。每个字段单独校验，错误的值会带警告地被丢弃。无法读取或不是有效 YAML 的文件会带警告地被忽略，但 `openspec validate` 除外，它以 1 退出以便 CI 捕获。

有两个字段改为严格校验：[`lifecycle`](#validation) 和 [`presets`](#presets)。

这些字段中应写什么见[项目配置](../../customize/project-config.md)。

### schema

此项目中每个变更遵循的工作流模式。有效值是 `spec-driven` 或项目定义的某个模式名称。运行 [`openspec schemas`](../cli.md#openspec-schemas) 列出可用的模式名称。

### context

注入到每个产物指令中并提供给 apply 和 archive 的自由文本。限制为 50KB，更大的值会带警告地被忽略。

### rules

某个产物的额外规则，添加到模式的内置指导中：

```yaml
rules:
  proposal:
    - Keep proposals under 500 words
```

产物 ID 不限于内置名称，因此自定义模式的产物也可以作为键。

### operations

关于 apply 和 archive 工作如何进行的建议性指导，与产物规则分开：

```yaml
operations:
  apply:
    guidance:
      - Keep test summaries concise
```

只读取 `apply` 和 `archive`。

### store

用作 OpenSpec 根目录的存储 id，仅当此 openspec/ 目录仅含配置（没有 specs/ 或 changes/）时查询。它是回退，从不是覆盖。完整的阶梯见[根目录解析](../../multi-repo/stores.md#where-artifacts-get-created-when-using-stores)。

该值是存储 id，或一个映射：

```yaml
store:
  id: team-plans
  checkout: dedicated
```

| 键 | 类型 | 必需 | 含义 |
|---|---|---|---|
| `id` | string | 是 | 存储 id。 |
| `checkout` | `shared` 或 `dedicated` | 否 | 此项目使用存储的哪个检出目录。默认 `shared`。 |

- **`shared`**：使用已注册的检出目录（默认）。普通的 `store: team-plans` 含义相同。
- **`dedicated`**：使用通过 [`openspec store bind`](../cli.md#openspec-store-bind) 绑定到此项目的检出目录。

未知键或 checkout 值无效。较早的 CLI 版本不支持映射形式。

设置和故障排除见[在 Git worktree 中使用存储](../../multi-repo/stores.md#using-stores-with-git-worktrees)。

### references

此项目工作所依据的存储 id。每个存储的规范索引（id、摘要、获取命令）会添加到指令输出中。规范内容从不内联，根目录解析也从不受影响。条目是存储 id 或带有 `id` 和可选 `remote` 克隆源的映射：

```yaml
references:
  - platform-specs
  - id: billing-specs
    remote: git@github.com:acme/billing-specs.git
```

### skillsScope

`skillsScope: project` 记录你的团队在此仓库中保留 OpenSpec 的技能。当你选择 **Keep in this project** 时 `openspec update` 会写入它，一旦文件被提交并拉取，它就不再询问。要稍后把仓库移到[全局技能](../../start/setup.md#move-an-existing-project-to-the-global-skills)，运行 `openspec init --scope global`，它也会移除这一行。手动移除该行不会移动任何东西：update 会再次询问。

### lifecycle

命名的智能体动作（`actions`）以及它们附加的钩子（`triggers`）。OpenSpec 把匹配的动作返回给请求钩子的技能和命令，自身不运行任何东西。这些动作的用途见[生命周期动作](../../customize/lifecycle-actions.md)。

```yaml
lifecycle:
  actions:
    check-requirements:
      title: Check linked requirements before implementation
      description: Flag missing or conflicting requirements from the linked issue.
      instructions: |
        Read the change's planning artifacts and its linked issue.
        If no issue is linked, skip this action.
        Report missing or conflicting requirements and ask how to proceed.
        If the issue cannot be accessed, report that limitation.
  triggers:
    - on: change.apply.before
      action: check-requirements
      mode: suggest
```

`lifecycle` 只接受 `actions` 和 `triggers` 键。两者都是可选的。

#### actions

从动作 id 到动作的映射。动作 id 是 kebab-case（`check-requirements`）。

| 键 | 契约 |
| --- | --- |
| `instructions` | 必需。智能体遵循的非空字符串。 |
| `title` | 可选。智能体提供该动作时显示的非空字符串。默认：动作 id。 |
| `description` | 可选。与标题一起显示的非空字符串。 |

#### triggers

一个列表。每个触发器把一个动作附加到一个钩子。

| 键 | 契约 |
| --- | --- |
| `on` | 必需。钩子名称：内置钩子或自定义钩子。 |
| `action` | 必需。来自 `lifecycle.actions` 的动作 id。 |
| `mode` | 必需。`suggest`（提供并等待用户回答，只有他们接受才遵循）或 `auto`（不询问直接遵循）。 |

内置钩子是 `change.create.before`、`change.create.completed`、`change.apply.before`、`change.apply.completed`、`change.archive.before` 和 `change.archive.completed`。自定义钩子是 `custom.` 后跟以点分隔的 kebab-case 段，例如 `custom.security-review.completed`。

同一钩子上的动作保持其触发器的顺序。一个动作可以在多个钩子上有触发器。

#### 校验

以下任何一项都会使整个 `lifecycle:` 块无效：

- `lifecycle:` 在文件顶层写了多次
- `lifecycle:` 内无法加载的 YAML 别名，例如 `*missing`
- 任何层级的未知键，包括未来字段如 `command:`
- 触发器上的 `policy`，尚不支持
- 重复的动作 id，包括重复的 YAML 键
- 两个触发器具有相同的 `on` 和 `action`
- 触发器缺少 `on`、`action` 或 `mode`
- 触发器的 `action` 未指向 `lifecycle.actions` 中的任何动作
- `mode` 不是 `suggest` 或 `auto`
- `instructions` 缺失或为空，或 `title` 或 `description` 为空
- 动作 id 不是 kebab-case
- 钩子名称不是内置的且不以 `custom.` 开头，或自定义钩子格式错误（`custom.`、`custom..foo`、`custom.Foo`）

无效的块不加载任何动作：

- `openspec lifecycle actions` 以 1 退出并列出每个问题。
- `openspec validate --all` 在失败的 `config/lifecycle` 项上报告问题并以 1 退出。
- `openspec instructions create`、`openspec instructions apply --change <id>` 和 `openspec instructions archive --change <id>` 报告无效块但仍以 0 退出。使用 `--json` 时，它们返回 `lifecycleError` 代替 `lifecycle`，其余输出不变。在文本模式下，它们在 `### Lifecycle Config Error` 下打印问题。

不使用生命周期配置的命令（如 `openspec list`、`openspec status`、`openspec archive` 以及特定产物的 `openspec instructions <artifact> --change <id>`）忽略 `lifecycle:` 块，无论有效与否。

#### 存储

对于根目录是[存储](../../multi-repo/stores.md)的项目，`lifecycle:` 只从存储的 `openspec/config.yaml` 读取。仓库和存储配置从不合并。

用 `store:` 选择存储的仓库 `config.yaml` 不能携带 `lifecycle:`。那里的块会被报告为无效，并提示将其移到存储的配置中。

### presets

此项目的变更可以使用的预设。预设的用途见[预设](../../customize/presets.md)。

```yaml
presets:
  - repo: https://github.com/acme/openspec-presets
    sha: 3f9c2e1a7b5d4c0e9f8a1b2c3d4e5f6a7b8c9d0e
    use: [strict-tdd, lightweight-tdd]
  - path: ../../my-presets
    use: [experimental]
```

每个条目是一个预设集合，来自 git 仓库或本地文件夹：

| 键 | 契约 |
| --- | --- |
| `repo` | git 仓库必需。不含用户名或密码的 HTTPS URL，或不含密码的 SSH URL。 |
| `sha` | git 仓库必需。要使用的提交的完整哈希。 |
| `path` | 本地文件夹必需。文件夹的绝对路径，或从持有 `config.yaml` 的文件夹起的路径。 |
| `use` | 必需。要链接的预设名称，至少一个。 |

列表中的第一个预设是新变更的默认值。

名称必须与预设集合 `presets/` 文件夹中的文件完全匹配，包括大写字母。不能链接两个同名预设。

#### 预设文件

预设是预设集合中的 `presets/<name>.yaml`。它可以设置这些字段：

| 键 | 契约 |
| --- | --- |
| `schema` | 必需。预设集合 `schemas/` 文件夹中某个模式的名称，或内置模式的名称。如果两者都有该名称，使用预设集合的。 |
| `context`、`rules`、`operations`、`lifecycle` | 可选。与 `config.yaml` 中相同。 |

任何其他字段都是错误。

#### 下载

OpenSpec 使用 Git 把每个提交下载一次，放到其数据目录中的 `presets` 文件夹：

| 平台 | 文件夹 |
| --- | --- |
| macOS、Linux | `~/.local/share/openspec/presets/` |
| Windows | `%LOCALAPPDATA%\openspec\presets\` |

如果设置了 `XDG_DATA_HOME`，文件夹在所有平台上为 `$XDG_DATA_HOME/openspec/presets/`。你可以随时删除它。

#### 错误

任何已链接预设的问题都会停止使用该项目的命令，直到你修复它或移除链接。这包括预设中 OpenSpec 在 `config.yaml` 里会带警告忽略的值，例如不是列表的 `rules`。使用 `--json` 时，错误的 `code` 以 `preset_` 开头。`openspec init`、`openspec update` 和 `openspec doctor` 仍会运行。

#### 存储

对于根目录是[存储](../../multi-repo/stores.md)的项目，`presets` 从存储的 `openspec/config.yaml` 读取。用 `store:` 选择存储的仓库 `config.yaml` 不能设置 `presets`。

## 示例

一个填好的 config.yaml：

```yaml
schema: spec-driven

context: |
  Designs and tasks must cover Windows, macOS, and Linux
  Write all artifacts in Spanish

rules:
  proposal:
    - Keep proposals under 500 words
    - Always state what is out of scope
  tasks:
    - Break tasks into chunks of max 2 hours

operations:
  apply:
    guidance:
      - Keep test summaries concise
  archive:
    guidance:
      - Summarize the archive outcome before finishing
```

## 旧名称

当 `config.yaml` 不存在时，`openspec/config.yml` 作为别名被读取。当两个文件都存在时，`config.yaml` 胜出，`config.yml` 被忽略。`openspec init` 创建 `config.yaml`。
