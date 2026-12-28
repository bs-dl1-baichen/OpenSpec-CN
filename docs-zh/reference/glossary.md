# 术语表

> 每个 OpenSpec 术语，各一行。

OpenSpec 复用了在 git、CI 和智能体工具中含义不同的词。每一行给出 OpenSpec 中的含义。最后一列在有更多细节时链接到那里。

| 术语 | 定义 | 更多 |
|---|---|---|
| **Apply** | 实现变更提案中的任务。技能：`openspec-apply-change`。 | [应用变更](skills.md#openspec-apply-change) |
| **Archive** | 完成变更提案：把它的增量合并到主规范，并把它的文件夹移到 `openspec/changes/archive/`。 | [快速开始](../start/quickstart.md) |
| **Artifact** | 变更提案中的规划文档：`proposal.md`、增量规范、`design.md`、`tasks.md`。不是构建输出。 | [产物](schemas/spec-driven/index.md#artifacts) |
| **Capability** | 系统的一个行为领域。每个在 `openspec/specs/<capability>/spec.md` 有一份规范。 | [能力](schemas/spec-driven/index.md#proposalmd) |
| **Change proposal** | 一个工作单元：`openspec/changes/<name>/` 下存放其规划产物的文件夹。常简称为"变更"。不是 git 提交。 | [Propose](../start/quickstart.md#step-2-propose) |
| **Command** | 在 OpenSpec 1.x 中，工作流的键入入口（`/opsx:propose`、`/opsx-propose`）。OpenSpec 2.0 只安装技能。 | [支持的工具](supported-tools.md) |
| **Continue** | 为已有变更提案创建下一个规划产物。技能：`openspec-continue-change`。 | [技能](skills.md) |
| **Delivery** | 在 1.x 中，工作流的安装方式：作为技能、命令或两者。2.0 中已废弃。 | [升级到 2.0](../help/upgrade-to-2.md) |
| **Delta spec** | 变更提案中的规范，只列出变化的内容，位于 `ADDED`、`MODIFIED`、`REMOVED` 和 `RENAMED` 标题下。 | [增量规范](schemas/spec-driven/index.md#delta-specs-specmd) |
| **Explore** | 在提案之前与智能体一起把想法想清楚。不写代码。技能：`openspec-explore`。 | [探索想法](skills.md#openspec-explore) |
| **Fast-forward** | 一次创建变更提案及其全部规划产物，可直接实现。技能：`openspec-ff-change`。不是 git fast-forward。 | [技能](skills.md) |
| **Legacy workflow** | OPSX 之前的 `/openspec:*` 命令。 |  |
| **Loop** | 变更提案经历的循环：explore、propose、review、apply、archive。 | [快速开始](../start/quickstart.md) |
| **Main specs** | `openspec/specs/` 目录树：系统当前已达成一致的行为。归档会把增量合并进去。尚无规范的能力会从其 `ADDED` 需求获得一份。 | [归档](../start/quickstart.md#step-5-archive) |
| **OpenSpec root** | 命令解析并操作的 `openspec/` 目录树：你仓库的，或某个存储的。 | [存储](../multi-repo/stores.md#where-artifacts-get-created-when-using-stores) |
| **OPSX** | 当前的 OpenSpec 工作流系统。它的 1.x 命令使用 `/opsx:` 前缀。 |  |
| **Preset** | 项目链接的共享 OpenSpec 配置：一个模式，以及任意上下文、规则、指导和生命周期动作。 | [预设](../customize/presets.md) |
| **Preset collection** | 存放预设及其使用的模式的 git 仓库或文件夹。 | [预设](../customize/presets.md) |
| **Profile** | init 安装哪些工作流：`core` 或 `custom`。 | [配置档](../customize/profiles.md) |
| **Propose** | 一步创建变更提案并生成其所有规划产物。技能：`openspec-propose`。 | [快速开始](../start/quickstart.md) |
| **Registry** | 机器级的已注册存储列表，位于 `registry.yaml`。不是包注册表。 | [CLI](cli.md#openspec-store) |
| **Requirement** | 系统必须具备的一个行为，用 SHALL 书写：规范中的 `### Requirement:`。 | [增量规范](schemas/spec-driven/index.md#delta-specs-specmd) |
| **Scenario** | 需求下的可测试示例，采用 WHEN/THEN 形式。 | [增量规范](schemas/spec-driven/index.md#delta-specs-specmd) |
| **Schema** | 变更提案产出哪些产物以及以什么顺序产出的定义。不是 JSON Schema。 | [模式](schemas/index.md) |
| **Skill** | 工作流的指令，安装在你的 AI 工具读取的位置（`.agents/skills/` 等）。 | [技能](skills.md) |
| **Spec** | 描述一个能力当前如何行为的文件，位于 `openspec/specs/<capability>/spec.md`。 | [归档](../start/quickstart.md#step-5-archive) |
| **spec-driven** | 默认模式：提案，然后增量规范，然后设计，然后任务。 | [spec-driven](schemas/spec-driven/index.md) |
| **Store** | 在你机器上注册的独立 OpenSpec 仓库，用于跨仓库规划。不是数据存储。 | [存储（beta）](../multi-repo/stores.md) |
| **Sync** | 把已实现的增量合并到主规范而不归档。技能：`openspec-sync-specs`。 | [技能](skills.md) |
| **Template** | 模式为每个产物提供的起始内容。 | [模式](../customize/schemas.md) |
| **Update** | 作为技能（`openspec-update-change`）：修订变更提案的规划产物。作为 CLI 命令（`openspec update`）：刷新 OpenSpec 已安装的文件。 | [更新变更](skills.md#openspec-update-change)、[CLI](cli.md) |
| **Verify** | 在归档前检查实现是否与变更提案的产物一致。技能：`openspec-verify-change`。 | [技能](skills.md) |
| **Workflow** | 一个具名的 OpenSpec 动作（propose、apply、archive 等），作为技能安装到你的 AI 工具中。 | [设置项目](../start/setup.md) |
| **Workset** | 在一个工具中一起打开的个人本地文件夹组。不是存储，也不共享任何内容。 | [工作集（beta）](../multi-repo/worksets.md) |
