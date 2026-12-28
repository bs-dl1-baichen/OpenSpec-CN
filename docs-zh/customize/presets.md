# 预设

> 在多个项目中使用同一套 OpenSpec 配置。

预设是一个 YAML 文件，保存一套 OpenSpec 配置：一个模式，以及任意上下文、规则、操作指导和生命周期动作。你把预设集中放在一处，称为预设集合，并从每个使用它们的项目中链接。

> [!IMPORTANT]
> 在链接预设之前，项目中的每个人都必须[更新 OpenSpec](../start/installation.md)，它的 CI 也一样。旧版本会忽略该链接且不给出警告。

## 创建预设

如果你的项目已经拥有想要的配置，把它转成预设。否则，自己写一个。

### 使用你项目的配置

在你的项目中运行以下命令，指定预设名称和预设集合的文件夹：

```bash
openspec preset extract strict-tdd ../openspec-presets
```

OpenSpec 会做三件事：

- 把你的 `rules`、`operations`、`lifecycle` 和默认模式移入预设。
- 把预设链接到你的项目。
- 如果进行中的变更使用该模式，把它们切换到该预设。

你的 `context` 留在项目中。

### 自己编写

**1. 创建预设集合。** 它是一个文件夹，预设放在其中的 `presets/` 下：

```
openspec-presets/
├── presets/
│   └── strict-tdd.yaml
└── schemas/
    └── tdd/
        ├── schema.yaml
        └── templates/
            └── ...
```

只有当预设使用[你自己的模式](schemas.md)时才需要 `schemas/`。

**2. 编写预设。** 使用与 `config.yaml` 相同的格式：

```yaml
schema: spec-driven

rules:
  tasks:
    - Write a failing test before each implementation task
```

文件名就是预设的名称，使用 kebab-case。每个预设都必须设置 `schema`。

## 链接预设

> [!WARNING]
> 链接预设前请先阅读它。你的智能体会遵循它的指令，并无需询问地运行其 `auto` 生命周期动作。

在你的项目中运行以下命令，指定预设名称和预设集合的仓库：

```bash
openspec preset add strict-tdd https://github.com/acme/openspec-presets
```

这会把预设添加到 `openspec/config.yaml`，固定在仓库的最新提交上：

```yaml
presets:
  - repo: https://github.com/acme/openspec-presets
    sha: 3f9c2e1a7b5d4c0e9f8a1b2c3d4e5f6a7b8c9d0e
    use: [strict-tdd]
```

提交该文件。项目中的每个人都会得到相同版本的预设。

[配置参考](../reference/configuration/config-yaml.md#presets) 解释了每个字段。

### 在分享前试用预设

从你机器上的文件夹链接它：

```bash
openspec preset add strict-tdd ../openspec-presets
```

对预设的修改会在你的下一条命令中生效。

`config.yaml` 会从它自己的文件夹出发记录该文件夹的相对路径，例如 `../../openspec-presets`。如果你给出绝对路径，它就会记录该绝对路径。

预设准备好后，把预设集合推送到 git 仓库。然后用仓库的 URL 再次运行 `openspec preset add`，这样链接对队友也能生效。

## 更新预设

把项目移到预设的最新版本：

```bash
openspec preset update
```

这会更新 `openspec/config.yaml`，并打印发生了哪些变化，以便你放进拉取请求。进行中的变更也会使用新版本。

在链接一个在你链接之后才添加到预设集合中的预设之前，请先更新。`openspec preset add` 会在项目已链接的提交上查找预设。

## 在另一台机器上获取预设

OpenSpec 会为你下载预设。队友拉取你的项目后，他们的下一条 OpenSpec 命令会下载它链接的预设集合。

- **私有仓库**：OpenSpec 使用你现有的 Git 凭据。
- **CI**：如果预设集合是私有的，请给该任务读取权限，例如通过部署密钥。
- **沙箱中的智能体**：如果你的智能体无法联网，请在你自己的终端中运行 `openspec list` 来下载预设。
- **无法访问互联网**：改为把仓库的克隆作为本地文件夹链接。

## 为变更选择预设

新变更使用你链接的第一个预设：

```bash
openspec new change add-login
```

要使用另一个，请指定名称：

```bash
openspec new change add-login --preset lightweight-tdd
```

要不使用预设，请改为指定模式：

```bash
openspec new change add-login --schema spec-driven
```

变更会一直保留它的预设直到归档。要查看它使用哪个预设，运行 `openspec status --change add-login`：

```
Change: add-login
Schema: spec-driven
Preset: strict-tdd
```

在变更使用某个预设期间，不要取消链接该预设。操作该变更的命令会停止，直到你重新链接该预设。

## 将预设与项目设置合并

变更会同时使用预设的设置和你的项目设置：

| 设置 | 变更得到什么 |
| --- | --- |
| `schema` | 预设的 |
| `context` | 先预设的，再项目的 |
| `rules` | 先预设的，再项目的 |
| `operations` | 先预设的，再项目的 |
| `lifecycle` | 先预设的动作，再项目的 |

没有预设的变更只使用你的项目设置。

给每个生命周期动作起一个独立的名字。如果预设和你的项目使用了相同的名字，你的智能体会停下来并告诉你。要查看全部动作，运行 `openspec lifecycle actions`。

## 停止使用预设

**1. 保留模式。** 如果进行中的变更使用了你预设集合中的模式，把该模式的文件夹复制到项目的 `openspec/schemas/`。

**2. 切换你的变更。** 在每个进行中变更的 `.openspec.yaml` 中，把 `preset` 替换为 `schema`：

```yaml
schema: spec-driven
```

**3. 取消链接预设。** 从 `openspec/config.yaml` 中移除 `presets`。要保留预设的其他设置，把它们复制到该文件中。
