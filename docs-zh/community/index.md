# 社区

> 发现 OpenSpec 社区构建的工作流和工具。

这些模式和项目由各自独立维护，未获 OpenSpec 认可。设置和支持请查看各自的仓库。

## 自定义模式示例

按照其仓库的安装说明试用模式。了解如何创建和分享你自己的模式，见[模式](../customize/schemas.md)。

| 模式 | 它添加了什么 |
|---|---|
| [intent-driven](https://github.com/intent-driven-dev/openspec-schemas/tree/main/openspec/schemas/intent-driven) | 捕获变更意图，并把架构决策记录为 ADR。 |
| [nanopm](https://github.com/nmrtn/nanopm/tree/main/openspec-schema) | 把产品审计、战略和 PRD 输入 OpenSpec 的提案、设计和任务。 |
| [epic-driven](https://github.com/IvanFeric/openspec-epic-driven/tree/main/openspec/schemas/epic-driven) | 把史诗拆分为子故事并跟踪它们的进度。 |
| [superpowers-bridge](https://github.com/JiangWay/openspec-schemas/tree/main/superpowers-bridge) | 把 OpenSpec 规划产物连接到 Superpowers 执行技能。 |
| [anvil](https://github.com/jikkujoyce/openspec-schemas/tree/main/schemas/anvil) | 添加对抗性评审，并把规范场景映射到测试，跟踪它们是否通过。 |
| [egm](https://github.com/lutfi-zain/openspec-schema-egm) | 在实现前使用多轮对抗性评审。 |
| [e2e-runbooks](https://github.com/Lukk17/openspec-schemas/tree/master/openspec/schemas/e2e-runbooks) | 定义可重复的端到端测试运行手册并记录每次运行。 |
| [ml-research](https://github.com/idealo/openspec-schemas/tree/main/openspec/schemas/ml-research) | 围绕评估标准和记录的发现来组织机器学习实验。 |
| [secure-by-design](https://github.com/imsatinath/openspec-secure-by-design/tree/main/secure-by-design) | 根据每个变更的风险，用威胁建模、安全规划和漏洞检查扩展默认工作流。 |
| [code-migration](https://github.com/ryukirin/openspec-code-migration/tree/main/skills/migration-setup/schema/code-migration) | 帮助把遗留系统迁移到新语言或技术栈，同时保留现有行为。 |
| [specwright](https://github.com/sh1ny/specwright/tree/main/schemas/specwright) | 根据变更的复杂度调整设计和评审的深度，并把测试映射到需求。 |
| [ks-gated](https://github.com/MiLoe255/ks-kompass/tree/main/schemas/ks-gated) | 要求每个变更在任务之前按关键性和 AI 委派级别分类，并让智能体在实现前请人确认。 |
| [spec-driven-with-beads](https://github.com/mehmood-baryalai/openspec-schemas/tree/main/openspec/schemas/spec-driven-with-beads) | 在 Beads（`bd`）中跟踪任务并按依赖顺序处理，在变更关闭前检查规范场景，并为后续会话保存经验。 |

## 社区项目

| 项目 | 它添加了什么 |
|---|---|
| [OpenSpec Workbench](https://github.com/VeryComplexAndLongName/OpenSpec-UI) | 用于在 OpenSpec 变更上运行和监督智能体的桌面和 Web UI。 |
| [openspec-guard](https://github.com/guillaume-flambard/spec-guard) | 报告哪些 OpenSpec 场景被 Vitest 或 Jest 测试覆盖的 CLI 和 GitHub Action。 |
| [rightcommit](https://github.com/rightcommit/rightcommit/blob/main/ADD-OPENSPEC.md) | 在自托管工具中用 Claude Code、Codex 或 Pi 运行 OpenSpec 工作流，可选提案评审。 |
| [opsx-board](https://github.com/uzi0espil/opsx-board) | 用于跟踪变更进度、token 用量、拉取请求和下一步的 Claude Code 仪表板。 |
| [SpecTater](https://github.com/morhaf-ko/spectater) | 在浏览器中评审 OpenSpec 产物，并直接把反馈发送给你的编码智能体。 |
| [herdr-openspec](https://github.com/optioni/herdr-openspec) | 在你的智能体旁边浏览 OpenSpec 变更、产物和任务进度的终端仪表板。 |
| [openspec-steward](https://github.com/codecicada/openspec-steward) | 自动化变更工作流，并使用 CI 检测缺失场景和规范漂移的 Claude Code 插件。 |
| [living-architecture](https://github.com/MotleyAI/living-architecture) | 用 OpenSpec 规划变更并对照 LikeC4 架构模型检查代码的 Claude Code 插件和 CLI。 |
| [spec-ctx](https://github.com/sonqh/spec-ctx) | 为需求和场景分配稳定 ID，并为每个任务向智能体提供相关规范的 CLI。 |
| [harness-sample](https://github.com/ccalabro/harness-sample) | 示例 Python 项目，演示智能体如何协作同时把规范审批留给人。 |

## 添加模式或项目

用 OpenSpec 构建了什么？我们很想看到。

要被列出，你的模式或项目必须拥有公开仓库、开源许可证，并有文档化的 OpenSpec 用法。它必须能在没有专有托管服务的情况下工作；可选的托管服务是可以的。

[提交 issue](https://github.com/Fission-AI/OpenSpec/issues/new/choose)，包含名称、仓库链接、许可证，以及一句话描述用户可以用它做什么。保持事实性，避免宣传性声明、推荐链接和跟踪链接。

更新或移除列表也使用相同的流程。
