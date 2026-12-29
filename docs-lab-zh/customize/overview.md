# 概览

> 自定义 OpenSpec 的各种选项。

OpenSpec 支持多种自定义选项。本页说明每种选项改变什么，以及何时使用。

## 你可以自定义什么

| 选项 | 改变什么 | 何时使用 |
|---|---|---|
| [配置档](profiles.md) | 安装哪些工作流 | 你想要额外的工作流和工作方式，或想移除不需要的工作流 |
| [项目配置](project-config.md) | 注入每次工作流运行的指令：上下文、规则和操作指导（`config.yaml`） | 你希望变更按你的方式规划，例如任务总是包含 Playwright 测试 |
| [生命周期动作](lifecycle-actions.md) | 在特定工作流检查点执行的可复用动作（`config.yaml` 中的 `lifecycle:`） | 你希望某个离散步骤在特定时点发生，例如在实现前把关联的 issue 移到 In Progress |
| [模式](schemas.md) | OpenSpec 产出什么：产物、它们的顺序和模板 | 变更应产出不同的规划文件、小节或格式 |
| [预设](presets.md) | 配置来自哪里：一份被多个项目链接的共享文件 | 多个项目应以相同方式工作 |

## 不确定该用哪个？

配置和模式是两个层级的自定义。按你希望介入的深度来选择：

- **从[项目配置](project-config.md)开始**：它更轻量，对大多数项目已经足够。你保留标准产物，并用上下文、规则和操作指导来塑造日常工作如何运行。
- **当检查点时点很重要时，在 `config.yaml` 中添加[生命周期动作](lifecycle-actions.md)**：把一个具名、可复用的动作挂到工作流中的特定位置，并设置它自己的 `auto` 或 `suggest` 模式。
- **当"添加"不够时，派生（fork）一个[模式](schemas.md)**：配置只能在核心工作流之上追加。它可以添加"任务总是包含测试"这样的规则，但无法去掉设计文档或重命名文件。那属于模式的范畴。派生会给你一份自己的副本供编辑。

*这里的"派生"指的是 `openspec schema fork` 命令，而不是 fork git 仓库。[模式](schemas.md) 有详细说明。*

```mermaid
flowchart LR
    config["项目配置<br/>(config.yaml)"]
    lifecycle["生命周期动作<br/>(config.yaml 中的 lifecycle:)"]
    schema["派生模式<br/>(openspec schema fork)"]
    a["工作流应了解我的技术栈和约定"] --> config
    b["某个产物需要额外规则，例如任务总是包含测试"] --> config
    e["某个离散动作应在特定检查点运行"] --> lifecycle
    c["不同的产物、文件名或文档结构"] --> schema
    d["内置指令说的内容与我团队的做法不同"] --> schema
```
