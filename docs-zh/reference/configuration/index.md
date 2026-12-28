# 概览

> 所有会改变 OpenSpec 行为的文件和设置，以及它们各自的位置。

| 文件 | 位置 | 控制内容 |
| --- | --- | --- |
| [项目配置（config.yaml）](config-yaml.md) | `openspec/config.yaml` | 本项目用于规划的模式、上下文和规则 |
| [变更元数据（.openspec.yaml）](change-metadata.md) | `openspec/changes/<name>/.openspec.yaml` | 单个变更的工作流模式、目标、范围和规范例外 |
| [CLI 设置（config.json）](config-json.md) | `~/.config/openspec/config.json`（Windows 上有所不同） | openspec CLI 在你机器上的行为 |
| 环境变量 | 你的 shell 或 CI 环境 | 遥测退出选项，以及配置和数据目录的位置 |
| 存储 | `~/.local/share/openspec/stores/`（Windows 上有所不同） | 多仓库存储背后的注册表和元数据 |
| [已下载的预设集合](config-yaml.md#downloads) | `~/.local/share/openspec/presets/`（Windows 上有所不同） | 你的项目从 git 仓库链接的预设 |
