# 模式

> 改变 OpenSpec 产出什么：产物、它们的顺序和模板。

模式定义一次变更提案产出什么：哪些产物、以什么顺序、从哪些模板生成。例如，默认内置模式 [spec-driven](../reference/schemas/spec-driven/index.md) 大致按此顺序产出以下四个产物，每个都建立在前一个之上：

```
proposal → specs → design → tasks
```

当你希望这些是不同的文档时——无论是更少、不同名称还是不同结构——就派生一个模式。

## 模式存放位置

OpenSpec 按顺序在三个位置查找模式，并使用找到的第一个：

1. **你的项目**：`openspec/schemas/`，随仓库提交，这样整个团队都能获得。
2. **你的机器**：macOS 和 Linux 上是 `~/.local/share/openspec/schemas`（如果你设置了 `$XDG_DATA_HOME` 则在其下），Windows 上是 `%LOCALAPPDATA%\openspec\schemas`。这里的模式在你工作的每个项目中都可用。
3. **包内**：像 `spec-driven` 这样的内置模式随 openspec 本身一起发布。

同一个名称可以存在于多个位置，更具体的位置胜出。`openspec schema which` 显示正在使用哪份副本：

```
$ openspec schema which spec-driven
Schema: spec-driven
Source: project
Path: /your-project/openspec/schemas/spec-driven

Shadows:
  package: .../openspec/schemas/spec-driven
```

## 模式里有什么

模式由一个普通文件文件夹定义：一个声明产物的 schema.yaml，以及每个产物对应的模板。以下是内置的 `spec-driven`：

```
spec-driven/
├── schema.yaml
└── templates/
    ├── proposal.md
    ├── spec.md
    ├── design.md
    └── tasks.md
```

- **schema.yaml**：声明每个产物、它生成的文件、它起始的模板、它先需要什么，以及智能体创建它时收到的指令。每个字段的约定见 [schema.yaml](../reference/schemas/schema-yaml.md)。
- **templates/**：每个产物一个 Markdown 骨架，由智能体填写。

以下是 schema.yaml 中 tasks 产物的条目（已裁剪）：

```yaml
artifacts:
  - id: tasks
    generates: tasks.md
    description: Implementation checklist with trackable tasks
    template: tasks.md
    instruction: |
      ...what the agent is told when creating tasks.md...
    requires:
      - specs
      - design
```

内置模式随 openspec 包发布，因此你永远不会就地编辑它们。通过派生获得你自己的副本。

## 创建你自己的自定义模式

有两种方式获得自己的模式：

1. **派生一个已有模式**并编辑你的副本。当已有模式接近你想要的效果时从这里开始，因为其中一切都已经能工作。
2. **当没有一个合适时从头开始**，用 `openspec schema init` 搭建一个空模式。

### 派生已有模式

1. 从项目根目录运行，派生你想作为起点的模式：

   ```console
   $ openspec schema fork spec-driven

   Note: Schema commands are experimental and may change.
   ✔ Forked 'spec-driven' to 'spec-driven-custom'

   Source: .../openspec/schemas/spec-driven (package)
   Destination: /your-project/openspec/schemas/spec-driven-custom
   ```

   传入第二个参数来选择名称（`openspec schema fork spec-driven team-flow`）。名称使用 kebab-case。

2. 编辑副本：schema.yaml 和模板。[编辑你的派生](#editing-your-fork) 涵盖了要改什么。

3. 校验它：

   ```bash
   openspec schema validate spec-driven-custom
   ```

   这是唯一能在你陷入变更中途之前发现损坏模式的命令（缺少模板、错误的 YAML、依赖循环）。

4. 在 openspec/config.yaml 中让项目指向它。这一步需要你来做，因为 fork 不会改动 config.yaml：

   ```yaml
   schema: spec-driven-custom
   ```

5. 新的变更提案现在遵循你的模式。早先创建的变更保留它们开始时的模式。

要在不修改 config.yaml 的情况下全局替换默认模式，派生到相同名称：`openspec schema fork spec-driven spec-driven`。你的项目副本随后会遮蔽内置模式，如[模式存放位置](#where-schemas-live)所述。

### 从头开始

`openspec schema init` 搭建一个新模式，而不是复制一个：

```console
$ openspec schema init lite --description "Lite flow" --artifacts proposal,tasks

✔ Created schema 'lite'
Schema created at: /your-project/openspec/schemas/lite
Artifacts: proposal, tasks
```

脚手架是空白的。产物只能来自内置的四个 id，生成的模板不带指令，因此在你编写自己的内容之前，智能体得到的指导更少。之后派生步骤同样适用：校验它，然后让 config.yaml 指向它。

## 编辑你的派生

派生有两类文件需要编辑：

- **templates/** 改变每个文档的骨架。在 tasks 模板中添加一节，每个新的 tasks.md 都会以它开头。保留第一行的 `#` 标题：产物会继承它，因此每个生成的文件都以带标题的文档开头。
- **schema.yaml** 改变工作流本身：存在哪些产物、每个产物先需要什么，以及智能体创建它时收到的指令。

例如，为了更精简的流程去掉设计文档：

1. 从 schema.yaml 中删除 `design` 条目。
2. 从 `tasks` 的 `requires` 列表中移除 `design`。
3. 校验：

   ```console
   $ openspec schema validate spec-driven-custom

   ✓ Schema 'spec-driven-custom' is valid
   ```

跳过第 2 步，校验会抓住它：

```console
✗ Schema 'spec-driven-custom' has errors:
  error: Invalid dependency reference in artifact 'tasks': 'design' does not exist
```

每次手工编辑后都要校验。否则损坏的模式会在变更中途浮现，当工作流请求一个不存在的文件时。与 config.yaml 一样，模式修改会在下一次运行时到达智能体。

## 派生是一份快照

`openspec update` 会刷新已安装的技能，且永远不会碰 `openspec/schemas/`。你的派生会完全按你留下的样子继续工作，这也意味着当内置模式演进时它不再获得改进。要之后吸收这些改进，请用新名称再次派生内置模式，并把差异移植过去。

## 共享模式

共享模式意味着复制它的文件夹。

- **与团队共享**：提交 `openspec/schemas/`，仓库中的每个人都会使用它。
- **跨项目共享**：把文件夹放到[模式存放位置](#where-schemas-live)中的用户级目录。
- **来自社区**：浏览[自定义模式示例](../community/index.md#custom-schema-examples)。复制一个到 `openspec/schemas/<name>`，它就会像你自己的模式一样工作。

我们正在开发一个模式注册表（公开和私有），这样模式可以按名称安装，而不必手工复制。
