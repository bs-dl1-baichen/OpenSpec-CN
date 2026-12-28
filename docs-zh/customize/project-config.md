# 项目配置

> 用 config.yaml 中的几行内容，让工作流按你想要的方式规划变更。

`openspec/config.yaml` 告诉工作流你希望如何规划变更。

例如，以下配置更新了 [tasks.md](../reference/schemas/spec-driven/index.md) 产物的创建规则：

```yaml
rules:
  tasks:
    - End every task with a commit
```

当智能体运行时，它会从这些规则中获取内容，并确保每个任务都以提交步骤结束。

保持规则简短。这里的一切都会进入智能体的上下文，冗长的规则可能让输出变差。

## 工作原理

config.yaml 保存智能体在创建产物或推进工作流时收到的指令。

每次运行会发生以下事情：

1. 你运行一个工作流（例如 `/openspec-propose`）。
2. 智能体调用 [`openspec instructions`](../reference/cli.md) 命令。
3. 该命令从 config.yaml 读取你的上下文和规则。
4. OpenSpec 的内置指令与你的自定义内容合并成给智能体的单个提示。
5. 智能体遵循该提示来编写产物。

例如，带有 `context` 字段和本页顶部的规则时，[`openspec instructions`](../reference/cli.md) 为 tasks.md 返回的内容如下（已裁剪并加注释）：

```xml
<artifact id="tasks" change="add-dark-mode" schema="spec-driven">

  <!-- From your config.yaml: context -->
  <project_context>
    Designs and tasks must cover Windows, macOS, and Linux
    Write all artifacts in Spanish
  </project_context>

  <!-- From your config.yaml: rules for tasks -->
  <rules>
    - End every task with a commit
  </rules>

  <!-- From OpenSpec: the built-in guidance -->
  <instruction>
    ...how to write a good tasks.md...
  </instruction>

  <template>
    ...the tasks.md structure to fill in...
  </template>

</artifact>
```

你的配置先到达，然后是 OpenSpec 的内置指令和模板。规则是在内置内容之上追加，绝不会替换它们。对 config.yaml 的修改会在下一次运行时到达智能体。

## 字段

四个字段塑造智能体收到的内容。每个字段的确切约定（类型、限制、校验）见[项目配置（config.yaml）](../reference/configuration/config-yaml.md)。

| 字段 | 作用 | 注入到 |
|---|---|---|
| `context` | 智能体总是收到的指令 | 一切：每个产物、`apply`、`archive` |
| `rules` | 针对单个产物的额外指令 | 仅该产物的创建 |
| `operations` | 关于如何执行某个工作流步骤的指导 | 仅 `apply` 和 `archive` |
| `lifecycle` | 在特定检查点添加可复用的离散动作。见[生命周期动作](lifecycle-actions.md)。 | 当动作匹配其钩子时，注入 `create`、`apply` 和 `archive` 的初始指令；自定义钩子由你自己的工作流获取 |

config.yaml 的其他字段（`schema`、`store`、`references`）选择项目使用哪个模式和哪个 OpenSpec 根目录。约定页面涵盖了它们。

最后一列是精确的，因此字段只会到达那里列出的步骤。特别是，`verify` 永远不会收到 `rules`。它按写好的产物检查实现。

### context

`context` 是智能体在创建产物、应用任务或归档变更时收到的背景信息。

```yaml
context: |
  We ship cross-platform. Designs and tasks must cover Windows, macOS, and Linux
  Write all artifacts in Spanish
```

用 `context` 放置应塑造工作流输出的事实和约束。把长期的项目文档放在项目的文档文件中，并省略智能体通过阅读代码就能知道的内容。

**另一种语言**：由于上下文会到达每个产物，你可以添加 `Write all artifacts in Spanish.` 来指示智能体用西班牙语编写提案、规范、设计和任务产物。

### rules

`rules` 按产物 id 挂到单个产物上。每一行都会添加到该产物的内置指导中：

```yaml
rules:
  proposal:
    - Keep proposals under 500 words
  tasks:
    - Every UI task includes a Playwright test
```

现在提案保持简短，tasks.md 总是规划浏览器测试。其他产物不受影响。

### operations

`operations` 指导智能体如何执行 `apply` 和 `archive`，而不是产物说什么：

```yaml
operations:
  apply:
    guidance:
      - Run the linter before marking a task complete
  archive:
    guidance:
      - Summarize what shipped before archiving
```

在 apply 期间，智能体在完成任务时运行 linter。在 archive 期间，它以总结收尾。

## 当 config.yaml 不够用时

配置在标准工作流之上添加指令，但无法改变存在哪些产物或它们的结构。当你需要那种程度的控制，或规则无法稳定地引导行为时，[派生一个模式](schemas.md)。
