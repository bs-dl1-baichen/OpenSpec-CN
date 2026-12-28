# 环境变量

> OpenSpec 读取的每一个环境变量。

<!-- 骨架：仅标题。本页是遥测退出选项的归属页（README TODO）：OPENSPEC_TELEMETRY=0、DO_NOT_TRACK=1、在 CI 中自动禁用，以及收集了哪些数据。start/installation.md 的 Deno 一节链接到这里以解释其网络权限标志。XDG 变量用于移动配置/数据目录。 -->

## OPENSPEC_TELEMETRY

## DO_NOT_TRACK

## XDG_CONFIG_HOME 和 XDG_DATA_HOME

## OPENSPEC_SKILLS_SCOPE

设为 `global` 或 `project`，以选择 `openspec init` 为新仓库安装技能的位置。显式的 `--scope` 优先。现有仓库的技能保持不变。

对于需要在检出目录中拥有智能体技能的 CI 任务：

```bash
OPENSPEC_SKILLS_SCOPE=project openspec init --tools claude
```

仅做校验的任务可以直接运行 `openspec validate --all`。
