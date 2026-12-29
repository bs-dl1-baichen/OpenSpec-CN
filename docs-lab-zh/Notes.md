这些是我评审 docs-lab 中不同小节/文件时的笔记。
我写下了查看这些小节时的想法，以便我们考虑如何根据这些反馈更新文档。


## Start > Overview

好吧，下面这个副标题很糟糕：

> OpenSpec 在代码写出来之前，为你和你的编码智能体提供一份共享、可评审的计划。

在计划模式无处不在的今天，这不是一个强有力的价值主张，但除此之外，我认为它没有足够有力地推销 OpenSpec。

OpenSpec 真正关注的不是单个会话的共享计划，而是让较大的功能保持在正轨上并保持一致。

我们关注：
- 让它适用于团队
- git 原生 / 内容提交到版本控制
- 预期行为与实现行为一致
- 我们帮助捕获预期行为并把它与实现行为匹配
- 它关乎正确性、一致性

控制论启发：

指导者分解一个系统如何测量其当前状态、将其与期望目标比较，并调整其行动以缩小差异。



## Guides > Explore and idea

我认为在这一节我们应该提到：

这是关于探索问题空间，弄清楚你关心哪些问题，并深入其中。

它的设计理念非常不同：给你自由去探索问题空间，并在不同的想法和小节之间跳跃。

它的用途类似于该领域较新的条目，比如 superpowers 或 matt pocock 的技能。

我们确实经常看到人们把 explore 与……结合使用

这通常是用户体验和个人偏好的问题。没有单一最好的技能或方法来与你的智能体达成一致。

有些人喜欢与深思熟虑的设计伙伴对话，另一些人可能更喜欢被提问直到对问题有好的理解。

请随意根据你的需要自定义 explore 技能。

与文档无关：

我们如何为 PM 解决这个问题？
我们如何给他们一个好的归属？——他们的待办任务是什么？
我们如何高效地帮助他们实现它？

- 他们基本上是在把它变成工单？


我们这周想推动什么上线？

- 规范漂移智能体？
- 仪表板？

- 弄清楚我们如何更好地使用智能体会话和追踪


## 来自 docs-lab 起草（2026-08-19，project-config 页面）

产品问题，不是文档：本仓库中已安装的技能相对于当前模板已经过时。`.claude/skills/openspec-archive-change/SKILL.md` 完全没有 `openspec instructions` 调用，而 `src/core/templates/workflows/archive-change.ts:40` 指示要调用；已安装的 apply 技能也没有提到它读取的 JSON 中的 `context`/`operationGuidance` 字段。因此配置注入能到达 CLI 输出，但过时的技能从不告诉智能体去消费它。运行 `openspec update` 应刷新它们。


## 来自 docs-lab 起草（2026-08-19，schemas 页面）

在验证模式系统时发现的产品问题（所有文件引用截至今日）：

- `schema init` 的后续步骤输出打印了一条该形式下不存在的命令："Use with: openspec new --schema <name>"（schema.ts:999）；真实语法是 `openspec new change <name> --schema <name>`。
- `openspec new change` 的加载指示器打印硬编码的默认模式，而不是解析后的模式（new-change.ts:118）："Creating change 'x' with schema 'spec-driven'..." 然后 "Schema: lite"。
- `schema fork` 会重新序列化 schema.yaml（字面量 `instruction: |` 变成折叠的 `>`，注释被丢弃），因此把派生与上游做 diff 会很嘈杂（schema.ts:706-712）。
- 所有 `openspec schema` 子命令以及 `openspec schemas`/`templates` 都使用 process.cwd() 且不接受 --store；从子目录运行时它们会静默地什么也看不到，与解析根目录的命令不同（schema.ts:383/485/634/768）。
- `suggestSchemas` 模糊"你是不是想找"辅助函数存在但没有接到任何地方（project-config.ts:420）。

已解决：community/index.md 负责模式示例和项目列表。
旧的目录和 customize/schemas.md 链接到该页面。
