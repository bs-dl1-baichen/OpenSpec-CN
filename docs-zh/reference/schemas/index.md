# 概览

> 所有可用的工作流模式及其定义的产物。

<!-- 本组说明格式。模式如何塑造产物，以及如何修改或编写模式，是 customize/schemas.md 的职责。 -->

模式定义一次变更提案会产出哪些产物，以及以什么顺序产出。在磁盘上，它是一个包含 schema.yaml 的文件夹。该文件的每个字段都在 [schema.yaml](schema-yaml.md) 页面中说明。

## 可用的模式

CLI 自带一个模式：

| 模式 | 产物 |
|---|---|
| [spec-driven](spec-driven/index.md)（默认） | `proposal`、`specs`、`design`、`tasks` |

项目可以添加自己的模式，机器也可以全局覆盖。这些文件夹的位置以及哪份副本胜出，见 schema.yaml 的[位置](schema-yaml.md#location)一节。

在终端中，[`openspec schemas`](../cli.md#openspec-schemas) 会打印你的项目能看到的所有模式。
