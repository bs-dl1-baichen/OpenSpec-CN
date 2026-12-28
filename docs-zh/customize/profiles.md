# 配置档

> 选择安装哪些工作流。

配置档是你对机器上安装哪些 OpenSpec 工作流（即 AI 工具中的[技能](../start/setup.md#the-workflow-files-skills)）的偏好。默认配置档是 `core`。包含或排除工作流后，你的选择会保存为 `custom` 配置档。

## 核心集合

`core` 配置档安装六个工作流，覆盖从想法到归档的整个循环：

| 工作流 | 用途 |
|---|---|
| [`explore`](../reference/skills.md#openspec-explore) | 在想法变成变更提案之前把它想清楚 |
| [`propose`](../reference/skills.md#openspec-propose) | 创建变更提案并一步生成其所有规划产物 |
| [`apply`](../reference/skills.md#openspec-apply-change) | 实现变更提案中的任务 |
| [`update`](../reference/skills.md#openspec-update-change) | 修订变更提案已有的规划产物 |
| [`sync`](../reference/skills.md#openspec-sync-specs) | 把变更提案的规范更新合并到 `specs/`，而不归档它 |
| [`archive`](../reference/skills.md#openspec-archive-change) | 把已完成的变更提案移到归档 |

每个都链接到它的完整约定：参数、创建什么，以及如何响应。

每个配置档还会获得 [`openspec`](../reference/skills.md#openspec) 技能，即你可以向它询问任何事的路由器。它不是你要挑选的工作流，所以不在列表或选择器中。只要配置档至少有一个工作流，它就会被安装。

## 扩展集合：可选工作流

核心集合之外还有六个工作流。其中三个（`new`、`continue`、`ff`）逐个产物地创建变更提案，而不是像 `propose` 那样一次完成。

| 工作流 | 用途 |
|---|---|
| [`new`](../reference/skills.md#openspec-new-change) | 以空脚手架开始一个变更提案 |
| [`continue`](../reference/skills.md#openspec-continue-change) | 在变更提案中逐个创建下一个规划产物 |
| [`ff`](../reference/skills.md#openspec-ff-change) | 一次创建变更提案及实现所需的全部规划产物 |
| [`verify`](../reference/skills.md#openspec-verify-change) | 检查实现是否与变更提案的产物一致 |
| [`bulk-archive`](../reference/skills.md#openspec-bulk-archive-change) | 一次归档多个变更提案 |
| [`onboard`](../reference/skills.md#openspec-onboard) | 通过端到端完成一个真实变更提案来学习工作流 |

要更改集合，运行交互式选择器：

```bash
openspec config profile
```

选择器以复选框列出全部十二个工作流，已安装的会被勾选。任何不等于核心六个的选择都会保存为 `custom` 配置档，因此你也可以取消勾选不用的核心工作流。

## 交付方式（2.0 中已废弃）

OpenSpec 2.0 只安装技能，因此 `delivery` 设置不再改变任何东西。已有的值会被保留。`openspec config set delivery <value>` 仍会保存该值，并打印一条说明它没有效果的提示。

在 1.x 中，delivery 在技能、命令或两者之间选择。[升级到 2.0](../help/upgrade-to-2.md) 涵盖了命令文件会发生什么。

## 切换配置档

切换分两步：先在你的机器上更改配置档，然后更新每个项目以应用它。

1. 更改配置档：

   ```bash
   openspec config profile        # interactive
   openspec config profile core   # reset to the core six
   ```

2. 在你工作的每个项目中运行更新：

   ```bash
   openspec update
   ```

当你当前目录是一个已有的 OpenSpec 项目时，交互流程会提议在那里为你运行第 2 步。
