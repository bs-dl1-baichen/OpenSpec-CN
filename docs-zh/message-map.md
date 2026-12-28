# 信息地图：文档必须回答的问题，以及在哪里回答

[README](README.md) 索引按页面到职责排列。本文件反过来：一份扁平的问题列表，列出我们需要文档回答的问题，每个都指向负责答案的分组和页面。状态说明该答案是否已经存在：**Answered**（负责页面的正文已落地）、**Skeleton**（已分配负责人，页面只有标题）、**Gap**（无负责人）、**Off-site**（按决定在这些文档之外回答）。当页面的正文落地时，把该行改为 Answered。行按负责页面的侧边栏顺序排列；缺口放在其拟议归属页会出现的位置，off-site 行放在最后。保持行粗粒度（问题到页面，绝不句子到小节），这样维护成本低。

| 问题 | 由谁回答 | 状态 |
|---|---|---|
| 我们如何推销核心理念（让较大的功能保持在正轨上并保持一致，而不仅仅是代码之前的一份计划）？ | [Start › 概览](start/overview.md)（2026-08-21 清空以从头重写，在此之前从站点撤下；任务说明在 Notes.md） | Skeleton |
| 一个人如何判断 OpenSpec 是否值得花时间？ | [Start › 概览](start/overview.md)（2026-08-21 清空，见上一行） | Skeleton |
| 用户应如何安装 CLI、更新它、卸载它？ | [Start › 安装](start/installation.md) | Answered |
| 用户如何把安装和设置交给他们的 AI 助手？ | [Start › 安装](start/installation.md)，install.md 提示 | Answered |
| 用户应如何把 OpenSpec 添加到他们的仓库？ | [Start › 设置项目](start/setup.md) | Answered |
| 工作流如何进入用户的工具？ | [Start › 设置项目](start/setup.md) | Answered |
| 我们如何讲解循环：propose、review、apply、archive？ | [Start › 快速开始](start/quickstart.md) | Answered |
| 用户应如何端到端地运行他们的第一个变更？ | [Start › 快速开始](start/quickstart.md) | Answered |
| 用户如何知道哪些提示放在 AI 聊天中，哪些命令放在终端中？ | [Start › 快速开始](start/quickstart.md) 随每一步内联说明，然后 [Help › 常见问题](help/faq.md) | Answered |
| 我们如何解释规范和变更是什么？ | [Guides › 理解 › 概念](guides/concepts.md) | Skeleton |
| 用户应如何在提案之前把想法想清楚？ | [Guides › 使用 › 探索想法](guides/explore.md) | Skeleton |
| 用户应如何评审计划？ | [Guides › 使用 › 评审计划](guides/review-the-plan.md) | Skeleton |
| 用户如何在归档前检查实现与计划一致？ | [Guides › 使用 › 评审计划](guides/review-the-plan.md)，verify 环节 | Skeleton |
| 用户应如何跨会话和上下文限制运行计划？ | [Guides › 使用 › 应用变更](guides/apply.md) | Skeleton |
| 用户应如何把握计划的节奏：一次起草全部，还是逐个产物？ | [Guides › 使用 › 应用变更](guides/apply.md)，continue 和 fast-forward | Skeleton |
| 我们如何解释标准流程（propose 一步起草每个产物）与迭代流程（new 创建变更，continue 起草下一个产物，fast-forward 追赶）？ | [Start › 快速开始](start/quickstart.md) 只教标准流程；[Guides › 使用 › 应用变更](guides/apply.md) 负责变更存在后的节奏；[Reference › 技能](reference/skills.md) 保存 new/continue/ff 的约定；[Customize › 配置档](customize/profiles.md) 涵盖安装它们；[README](README.md) 的 TODO 提议一个 Using 指南 | Gap |
| 用户应如何在变更中途改变方向，或退出？ | [Guides › 使用 › 调整方向](guides/change-course.md) | Skeleton |
| 团队应如何一起运行 OpenSpec？ | [Guides › 采用 › 团队](guides/teams.md) | Skeleton |
| 用户应如何同时处理多个变更？ | [Guides › 采用 › 团队](guides/teams.md) 负责触及同一规范的冲突情况；通用答案（包括单人，不只是团队）尚无负责人 | Gap |
| 用户应如何处理整个循环中的 git：分支、提交、PR？ | 只有归档与 PR 的顺序有归属，由 [Guides › 采用 › 团队](guides/teams.md) 负责；README TODO 提议一个指南 | Gap |
| 好的变更长什么样？ | `guides/examples.md` 已搁置，直到真实的已归档变更可以填充它（README TODO）；没有已发布的负责人 | Gap |
| 用户应如何在已有代码上采用 OpenSpec？ | [Guides › 采用 › 现有代码库](guides/existing-codebases.md) | Skeleton |
| 用户应如何在 monorepo 中运行 OpenSpec？ | 旧的 `docs/existing-projects.md` 负责它（仓库根目录一个 `openspec/`，领域映射到包）；可能的归属是 [Guides › 采用 › 现有代码库](guides/existing-codebases.md)，而把包当作独立仓库由 [Multi-repo › 存储](multi-repo/stores.md) 负责 | Gap |
| 我们如何解释 OpenSpec 中哪些可以自定义？ | [Customize › 概览](customize/overview.md) | Answered |
| 用户如何选择正确的自定义层级，何时应从配置升级到模式？ | [Customize › 概览](customize/overview.md)，"不确定该用哪个？"一节 | Answered |
| 用户应如何选择安装哪些工作流？ | [Customize › 配置档](customize/profiles.md) | Answered |
| `delivery` 设置怎么了？ | [Customize › 配置档](customize/profiles.md)，交付方式一节；[Help › 升级到 2.0](help/upgrade-to-2.md) | Answered |
| 用户如何让工作流按他们的方式规划变更：上下文、规则和指导？ | [Customize › 项目配置](customize/project-config.md) | Answered |
| 用户如何让产物用英语以外的语言编写？ | [Customize › 项目配置](customize/project-config.md)，context 一节的"另一种语言"说明 | Answered |
| 用户如何在特定工作流检查点添加可复用动作，何时应使用生命周期动作而不是任务或其他配置字段？ | [Customize › 生命周期动作](customize/lifecycle-actions.md) | Answered |
| 用户应如何改变 OpenSpec 产出什么？ | [Customize › 模式](customize/schemas.md)，"创建你自己的自定义模式"中有派生演练 | Answered |
| 用户如何在项目之间共享一套 OpenSpec 配置？ | [Customize › 预设](customize/presets.md) | Answered |
| 团队应如何在多个仓库中运行一个预设集合：里面放什么、如何推广、如何修改？ | [Guides › 采用 › 跨仓库使用预设](guides/presets.md) | Answered |
| 用户应如何编辑已安装的技能提示？ | 无负责人：`customize/skills.md` 已搁置（README TODO），直到对 `openspec update` 覆盖修改有好的答案 | Gap |
| 用户应如何跨多个仓库运行 OpenSpec？ | [Multi-repo › 存储](multi-repo/stores.md)；[Start › 设置项目](start/setup.md) 从"选择 OpenSpec 存放位置"路由到那里 | Answered |
| 用户应如何规划跨仓库的变更？ | [Multi-repo › 存储](multi-repo/stores.md) | Answered |
| 每个技能做什么，用户何时应使用它？ | [Reference › 技能](reference/skills.md) | Answered |
| 用户在哪里查阅终端命令？ | [Reference › CLI](reference/cli.md) | Answered |
| 用户如何了解收集了哪些遥测数据，以及如何退出？ | [Reference › 配置 › 环境变量](reference/configuration/environment-variables.md) 负责事实（曾是 README-TODO 缺口）；[Help › 常见问题](help/faq.md) 把搜索者路由到那里 | Skeleton |
| 用户在哪里查阅产物的格式，或模式定义的字段？ | [Reference › 模式](reference/schemas/index.md) | Answered |
| 用户在哪里查阅改变 OpenSpec 行为的设置或文件？ | [Reference › 配置](reference/configuration/index.md) | Answered |
| 命令操作哪个 openspec/ 目录树？ | [Reference › 配置 › 存储](reference/configuration/stores.md) 负责整条解析阶梯，包括日常情况（最近的 openspec/ 胜出）；读者从[配置概览](reference/configuration/index.md)映射表的存储行到达那里 | Skeleton |
| 用户应如何运行没有规范影响的变更，或彻底退役一个能力？ | [Reference › 配置 › 变更元数据](reference/configuration/change-metadata.md) 负责 `skip_specs` 和 `retire_capabilities` 约定；[Reference › 模式 › spec-driven](reference/schemas/spec-driven/index.md) 的增量规范一节负责它们对增量和归档的影响；两半都没有指南负责人 | Gap |
| 什么是 initiative，变更如何加入一个？ | 无负责人：`initiative` 字段的约定位于 [Reference › 配置 › 变更元数据](reference/configuration/change-metadata.md)，但没有页面讲解 initiative（multi-repo 只有存储） | Gap |
| 什么是工作集，用户如何在编辑器中打开一个？ | [Multi-repo › 工作集](multi-repo/worksets.md)；`openers` 字段的约定保留在 [Reference › 配置 › CLI 设置](reference/configuration/config-json.md) | Answered |
| 哪些 AI 工具可用，每个的语法是什么？ | [Reference › 支持的工具](reference/supported-tools.md) | Answered |
| 我的工具未列出，我还能使用 OpenSpec 吗？ | [Help › 常见问题](help/faq.md) 路由：共享的 `.agents` 目标或提交 issue；[Reference › 支持的工具](reference/supported-tools.md) 的按工具说明保存共享目标的约定 | Answered |
| 用户在哪里查阅术语？ | [Reference › 术语表](reference/glossary.md) | Answered |
| OPSX 是如何构建的？ | [Reference › 架构](reference/architecture/index.md) | Skeleton |
| 我们如何解释工作流是流动的，是动作而非阶段？ | [Start › 概览](start/overview.md) 重写后将承载卖点（"共享地图，而非预先计划"的框架在清空的骨架中）；[sources.md](sources.md) 把 opsx.md 的解释路由到 [Guides › 理解 › 概念](guides/concepts.md)，但该页面在第三轮评审中收窄为只讲产物；可能的归属是 Guides › 理解，扩展[概念](guides/concepts.md)或添加同级页面，而 [Reference › 架构 › 设计决策](reference/architecture/design-decisions.md) 保留原因 | Gap |
| 当 OpenSpec 没有按预期工作时用户应做什么？ | [Help › 故障排查](help/troubleshooting.md)，然后 [Help › 常见问题](help/faq.md) | Skeleton |
| 用户去哪里寻求帮助或报告 bug？ | [Help › 故障排查](help/troubleshooting.md)，获取帮助 | Skeleton |
| 用户应如何从旧的 `/openspec:*` 命令迁移？ | [Help › 迁移](help/legacy/migration.md) | Skeleton |
| 用户在哪里找到社区模式示例和项目，或提交自己的？ | [社区](community/index.md) | Answered |
| 脚本或 CI 如何以编程方式驱动 CLI？ | 按决定为 off-site：仓库侧的贡献者文档，见 [sources.md](sources.md) | Off-site |
