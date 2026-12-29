# 常见问题

> 用简短回答解决那些不需要单独成页的问题。

<!-- 进行中，在待办清单上：本页尚未撰写，暂未发布到站点（其小节在 website/docs.sync.config.mjs 中被注释掉，2026-08-21）。保留该文件是为了维持结构和入站链接；正文落地后请在同步配置中重新列出它。 -->

<!-- 每个条目都是一句话：简短回答，或指向负责该主题页面的路由链接；操作类内容绝不放在这里（README 的"FAQ 只写一句话"规则）。更新/卸载已移到 installation.md；技能缺失的修复和获取帮助位于 troubleshooting.md；git 相关问题是一句话的"是"，路由到 guides/teams.md，由它负责团队约定。未填写的标题是骨架。 -->

## openspec/ 应该提交到 git 吗？

## 哪些在终端运行，哪些在聊天中运行？

## OpenSpec 支持我的工具吗？

如果它在[支持矩阵](../reference/supported-tools.md)中有对应行，那就支持。
在初始化时选择它的 id。如果它未列出但会读取共享的 `.agents/skills/`
文件夹，请选择 **Other / Universal**（`--tools agents`），支持矩阵的
Other / Universal 一节对此有说明。如果它只读取自己的文件夹，请用一个链接把
该文件夹指向 `.agents/skills/`
（[链接另一个工具](../reference/supported-tools.md#link-another-tool)）。

## 旧的 /openspec:* 命令去哪了？
