# CLI 设置（config.json）

> config.json 的每个字段：openspec CLI 在你机器上的行为。

## 位置

CLI 在 macOS 和 Linux 上把机器级设置保存在 `~/.config/openspec/config.json`，在 Windows 上保存在 `%APPDATA%\openspec\config.json`。设置 `$XDG_CONFIG_HOME` 时它在所有平台上优先。`openspec config` 命令读取和编辑它。

## 字段

| 键 | 类型 | 必需 | 作用 |
| --- | --- | --- | --- |
| `profile` | string: `core` 或 `custom` | 否 | 选择 `openspec init` 安装的工作流集 |
| `delivery` | string: `both`、`skills` 或 `commands` | 否 | 在 2.0 中退役：仍被读取，但不再改变任何东西 |
| `workflows` | list of strings | 否 | `custom` 配置档安装的工作流列表 |
| `featureFlags` | map: flag → boolean | 否 | 布尔功能开关 |
| `defaultStore` | string | 否 | 根目录解析的机器级回退存储 |
| `skillsScope` | string: `global` 或 `project` | 否 | `openspec init` 在没有技能的项目中把技能放在哪里 |
| `openers` | map: tool id → settings | 否 | 工作集可在其中打开的工具，以及每个如何启动 |
| `telemetry` | map | 否 | 遥测退出、匿名 id 和通知已见状态 |

### profile

`openspec init` 安装哪个工作流集。默认为 `core`：propose、explore、apply、update、sync 和 archive。设置为 `custom` 则改为安装 `workflows` 列表。

### delivery

在 OpenSpec 2.0 中退役，2.0 只安装技能。该值仍被接受和读取，因此旧配置保持有效，但它不再改变 `init` 和 `update` 安装的内容。默认为 `skills`。在 1.x 中它选择技能、斜杠命令或两者（[升级到 2.0](../../help/upgrade-to-2.md)）。

### workflows

`custom` 配置档安装的工作流；当配置档为 `core` 时忽略。有效 id：`propose`、`explore`、`new`、`continue`、`apply`、`update`、`ff`、`sync`、`archive`、`bulk-archive`、`verify`、`onboard`。

### featureFlags

以标志名称为键的布尔开关，用 `openspec config set featureFlags.<flag> true` 设置。目前 CLI 不读取任何标志。

### defaultStore

根目录解析的机器级回退存储 id，仅在没有 `--store` 标志、本地 `openspec/` 或项目 `store:` 指针可解析时查询。完整的阶梯见[根目录解析](../../multi-repo/stores.md#where-artifacts-get-created-when-using-stores)。

### skillsScope

设置 `openspec config set skillsScope project` 以在此机器上的新仓库中保留技能。默认为 `global`。已有技能的项目保持它们。切换仓库见[设置](../../start/setup.md#install-the-skills-once-for-every-project)。

### openers

工作集可在其中打开的工具，以工具 id 为键。在终端中用 `openspec config edit` 编辑全局 `config.json` 中的 `openers`。

| 字段 | 契约 |
| --- | --- |
| `style` | `workspace-file` 或 `attach-dirs`。新工具必需；内置工具可选。 |
| `label` | 在工具选择器中显示的非空字符串。新工具默认为 id。 |
| `command` | 非空的可执行文件名或路径。新工具默认为 id。把参数放在 `args` 中，而不是此字符串中。 |
| `args` | 在工作区文件或附加标志之前传递的字符串数组。新工具默认为 `[]`。 |
| `attach_flag` | 与每个成员路径配对的非空字符串，用于 `attach-dirs`。新工具默认为 `--add-dir`。对 `workspace-file` 忽略。 |

**内置覆盖：** `code`、`cursor`、`claude` 和 `codex` 保留你省略的任何字段。设置 `args` 会替换整个参数列表；`[]` 清空它。

**启动样式：** `workspace-file` 把生成的 `.code-workspace` 路径传给可执行文件。`attach-dirs` 为每个成员传递一个标志/路径对，包括主成员。

**可用性：** `attach-dirs` 打开器（包括 Claude Code 和 Codex）默认禁用。你不能用 `--tool` 选择或保存它们，OpenSpec 也拒绝打开已指定它们的的工作集。配置覆盖不会启用 `attach-dirs` 启动样式。

**校验：** 未知字段、无效类型以及没有 `style` 的新工具会在工作集命令读取打开器表时失败。

此示例添加 VS Code Insiders，并在内置 VS Code 打开器启动时传递 `--new-window`：

```json
{
  "openers": {
    "code-insiders": {
      "style": "workspace-file",
      "label": "VS Code Insiders"
    },
    "code": {
      "args": ["--new-window"]
    }
  }
}
```

对应的 `code-insiders` 或 `code` 可执行文件必须已安装并在 `PATH` 上可用。

### telemetry

CLI 存储你的匿名 id 以及首次运行通知是否已显示。设置 `telemetry.enabled` 为 `false` 以禁用遥测。你也可以在环境中用 `OPENSPEC_TELEMETRY=0` 或 `DO_NOT_TRACK=1` 退出。

## 示例

一个填好的 config.json：

```json
{
  "profile": "core",
  "featureFlags": {},
  "telemetry": {
    "anonymousId": "5f8a2c1e-4b6d-4f9a-9c3d-7e1b2a8d4c6f",
    "noticeSeen": true
  }
}
```
