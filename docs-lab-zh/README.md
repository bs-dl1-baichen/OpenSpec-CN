# docs-lab：OpenSpec 文档的并行重建

**状态：正文正逐页落地；其余为骨架**（真实标题加上一行 `>` 职责说明，站点会把它提取为页面描述）。线上站点从本目录树构建：`website/docs.sync.config.mjs` 把这些文件映射到已发布页面，旧的 `docs/` 目录树不再被站点使用。

本 README 负责结构：存在哪些页面，以及哪个页面讲什么。反向视图（从职责或信息到负责它的页面）见 [message-map.md](message-map.md)。如何撰写（风格、语气、格式）见 `write-openspec-docs` 技能的 [writing.md](../.agents/skills/write-openspec-docs/writing.md)。

## 每个页面的标准

docs-lab 中的每个页面都是手工从头撰写的。旧的 `docs/` 目录树只是事实来源，绝不是要照搬的文本。

我们追求的是让读者领会要点：每个页面都读起来顺畅，对任何人（无论技能水平如何）都讲得通，最重要的是简单。我们能交付的最糟糕的东西，是理解起来认知成本很高的文档，而这种成本来自复杂的词汇、讲不通的比喻、未经解释的随意术语，以及妨碍阅读的格式。每句话都有其目的，并且易于阅读和理解。如果一句话通不过这个检验，就重写或删掉它。

## 结构规则

**文件夹就是领域。** 每个页面都位于其领域的文件夹中（`start/`、`guides/`、`customize/`、`multi-repo/`、`reference/`、`community/`、`help/`）；根目录只放本 README、`message-map.md` 和 `sources.md`。大多数文件夹发布为一个侧边栏分组；`guides/` 发布为 Guides 分组，包含三个可折叠子分组（Understanding OpenSpec、Using OpenSpec、Adopting OpenSpec），默认全部展开（在页面起草完成前暂不发布到站点：整个小节在 `website/docs.sync.config.mjs` 中被注释掉，指向指南的链接在重新列出之前会回退到 GitHub 上的源文件）。Reference 包含三个嵌套文件夹（`reference/architecture/`、`reference/schemas/` 和 `reference/configuration/`），各自发布为一个可折叠分组，以 `index.md` 作为落地页；spec-driven 模式在 Schemas 分组内发布为单个页面（`reference/schemas/spec-driven/index.md`）。标签和 URL 来自 `website/docs.sync.config.mjs`，因此移动文件永远不会移动 URL。

**只教一次。** 循环（propose、review、apply、archive）只有一个讲解者；其他页面只链接，绝不重复讲解：

- `start/quickstart.md` 以用户体验的方式讲解它：人如何让一个变更走完生命周期，包括 archive 在磁盘上做什么。
- `start/overview.md` 以卖点的方式展示它：只做文案，不做解释。
- `guides/concepts.md` 不涉及它：本页解释产物（规范、变更、增量），并链接到快速开始了解循环。磁盘路径随所属概念内联出现，绝不单独作为布局一节。
- `start/installation.md` 负责安装；`start/setup.md` 负责 init 及其写入的内容。快速开始以一行前置条件开篇，链接到这两者，然后从 explore 开始。

**指南与参考。** `reference/skills.md` 保存每个技能的约定：参数、创建什么，以及如何响应。指南页面（Using 和 Adopting 子分组）负责某项任务中人的判断，包括何时使用每个技能，可以跨越多个技能，且绝不重述技能机制。`reference/architecture/` 是 Reference 的"查阅"标准的唯一例外：它是解释性内容，在只有三个页面时暂放在这里。如果它增长（例如吸收贡献者内部细节），考虑给它自己的文件夹和标签页。

**参考是查阅，并以此命名。** `reference/schemas/` 和 `reference/configuration/` 是约定：键、值、类型、默认值和位置，放在表格和代码块中。任何解释性内容（模式是什么、config.yaml 里放什么）都位于 Customize 或 Guides 中并被链接，绝不重述。命名遵循三条规则。参考文件夹的落地页标题为"概览"；文件夹标签已经命名了该分组，重复它会让侧边栏双重嵌套。记录单个文件的页面在标题中同时包含概念和文件名，概念在前，其中概念命名该文件的用途，而不仅仅是其范围（"项目配置（config.yaml）"、"CLI 设置（config.json）"）：左侧边缘是眼睛在侧边栏中区分的内容，而文件名让标题与读者搜索和磁盘上看到的内容保持一致。文件名本身就是读者使用的术语时，标题只保留文件名（`schema.yaml`）；负责一个产品术语的页面以该术语为标题（`spec-driven`）；涵盖多个文件的页面只取概念（存储），并在职责行中列出其文件。

**FAQ 只写一句话。** 每个 FAQ 条目都是简短回答，最多几行，或指向负责该主题页面的路由链接。操作类内容绝不放在 FAQ 中：当答案超出一句话时，它移到指南或参考页面，FAQ 条目变成指针。

## 页面索引：每个页面的职责

下面的每个目标都是页面 `>` 引用块的原文，因此这里的承诺就是读者看到的承诺。页面恰好交付其目标：内容超出目标意味着拆分页面或在两处重写目标，绝不让它们漂移。

### Start：从"这是什么？"到你的第一个已归档变更

| 页面 | 目标 |
|---|---|
| [概览](start/overview.md) | _TODO：2026-08-21 清空以从头重写，并从站点撤下（`/docs` 暂时重定向到 Installation）；旧的目标句因说服力太弱而被弃用。任务说明在 Notes.md。_ |
| [安装](start/installation.md) | 在你的机器上安装 `openspec` CLI、更新它并卸载它。 |
| [设置项目](start/setup.md) | 把 OpenSpec 添加到项目：运行 init、查看它写了什么，并进行调整。 |
| [快速开始](start/quickstart.md) | 在新项目或现有项目中的第一个变更，从想法到归档。 |

### Guides：理解系统、用好它、把它带到你的代码库和团队

| 页面 | 目标 |
|---|---|
| [理解 › 概念](guides/concepts.md) | 两种产物分别是什么，以及变更如何描述相对于当前规范的差异。 |
| [使用 › 探索想法](guides/explore.md) | 在提交提案之前，先和智能体一起把它想清楚。 |
| [使用 › 评审计划](guides/review-the-plan.md) | 两分钟的检查，在错误变成代码之前抓住它。 |
| [使用 › 应用变更](guides/apply.md) | 执行计划：节奏把控、上下文窗口，以及如何从上次中断处继续。 |
| [使用 › 调整方向](guides/change-course.md) | 在变更进行中修订它，或判断重新开始是否更干净。 |
| [采用 › 现有代码库](guides/existing-codebases.md) | 把 OpenSpec 引入一个代码很多、却没有规范的代码库：从哪里开始、回填什么，以及规范如何从那里生长。 |
| [采用 › 团队](guides/teams.md) | 以团队方式运行 OpenSpec：提交什么、变更如何随 PR 流转，以及何时归档。 |
| [采用 › 跨仓库使用预设](guides/presets.md) | 在多个仓库中运行同一套 OpenSpec 配置：预设集合里放什么、如何推广，以及之后如何修改。 |

### Customize：让工作流适配你的项目

| 页面 | 目标 |
|---|---|
| [概览](customize/overview.md) | 自定义 OpenSpec 的各种选项。 |
| [配置档](customize/profiles.md) | 选择安装哪些工作流。 |
| [项目配置](customize/project-config.md) | 用 config.yaml 中的几行内容，让工作流按你想要的方式规划变更。 |
| [生命周期动作](customize/lifecycle-actions.md) | 在 OpenSpec 工作流的关键检查点添加可复用动作。 |
| [模式](customize/schemas.md) | 改变 OpenSpec 产出什么：产物、它们的顺序和模板。 |
| [预设](customize/presets.md) | 在多个项目中使用同一套 OpenSpec 配置。 |

### Multi-repo（beta）：跨仓库边界规划

| 页面 | 目标 |
|---|---|
| [存储（beta）](multi-repo/stores.md) | 规划跨仓库的变更：一个存储，多个仓库。 |
| [工作集（beta）](multi-repo/worksets.md) | 在一个编辑器窗口中打开存储及使用它的仓库，让智能体同时看到两者。 |

### Reference：查阅，精确而完整

| 页面 | 目标 |
|---|---|
| [技能](reference/skills.md) | 每个 OpenSpec 技能：参数、创建什么，以及如何响应。 |
| [CLI](reference/cli.md) | `openspec` 终端命令。 |
| [模式](reference/schemas/index.md) | 所有可用的工作流模式及其定义的产物。 |
| [模式 › schema.yaml](reference/schemas/schema-yaml.md) | 模式定义的每个字段，供阅读或编写模式时使用。 |
| [模式 › spec-driven](reference/schemas/spec-driven/index.md) | 默认工作流的产物：它们的顺序、格式，以及它们产生的变更文件夹。 |
| [配置](reference/configuration/index.md) | 所有会改变 OpenSpec 行为的文件和设置，以及它们各自的位置。 |
| [配置 › 项目配置（config.yaml）](reference/configuration/config-yaml.md) | openspec/config.yaml 的每个字段：本项目用于规划的模式、上下文和规则。 |
| [配置 › 变更元数据（.openspec.yaml）](reference/configuration/change-metadata.md) | 随每个变更存储的元数据所支持的字段和校验规则。 |
| [配置 › CLI 设置（config.json）](reference/configuration/config-json.md) | config.json 的每个字段：openspec CLI 在你机器上的行为。 |
| [配置 › 环境变量](reference/configuration/environment-variables.md) | OpenSpec 读取的每一个环境变量。 |
| [配置 › 存储](reference/configuration/stores.md) | 多仓库存储背后的文件：registry.yaml 和 store.yaml，以及命令使用哪个根目录。 |
| [支持的工具](reference/supported-tools.md) | OpenSpec 支持哪些 AI 编码工具，以及每个工具的命令语法。 |
| [术语表](reference/glossary.md) | 每个 OpenSpec 术语，各一行。 |
| [架构](reference/architecture/index.md)（起草完成前暂不发布到站点） | OPSX 是如何构建的：给好奇者的内部细节。 |
| [架构 › 工作流运行](reference/architecture/workflow-runs.md) | 一次工作流运行如何执行，从调用到写出产物。 |
| [架构 › 设计决策](reference/architecture/design-decisions.md) | OPSX 为什么这样工作。 |

### Help：摆脱困境（起草完成前暂不发布到站点，见未完成的 TODO）

| 页面 | 目标 |
|---|---|
| [常见问题](help/faq.md) | 用简短回答解决那些不需要单独成页的问题。 |
| [故障排查](help/troubleshooting.md) | 当 OpenSpec 没有按预期工作时：症状及其修复方法。 |
| [升级到 2.1](help/upgrade-to-2-1.md)（现已发布，位于 Upgrading 下，排在 Help 其余内容之前） | OpenSpec 2.1 支持为编码智能体全局安装技能。有哪些变化，以及该如何应对。 |
| [升级到 2.0](help/upgrade-to-2.md)（现已发布，位于 Upgrading 下，排在 Help 其余内容之前） | OpenSpec 2.0 有哪些变化，以及如何迁移项目。 |

### Legacy：安全地迁移旧工作流（起草完成前暂不发布到站点，见未完成的 TODO）

| 页面 | 目标 |
|---|---|
| [从旧版工作流迁移](help/legacy/migration.md) | 从旧的 `/openspec:*` 命令迁移到 OPSX。 |

### Community：示例与项目

| 页面 | 目标 |
|---|---|
| [社区](community/index.md) | 发现 OpenSpec 社区构建的工作流和工具。 |

## 旧文档

`docs/` 目录树是遗留内容，计划在 docs-lab 覆盖它所负责的内容后移除。它已经有点 AI 垃圾堆的样子，因此其中的任何文本都不会被照搬（见每个页面的标准）。在移除之前它保持不动：修复落在 docs-lab，绝不落在 `docs/`。迁移过来的社区目录只是指向已发布 Community 页面的纯链接指针，保留其旧的 GitHub 路径和标题。

[`sources.md`](sources.md) 把当前每个 `docs/` 页面映射到这里的去向：起草时是来源材料，切换时是重定向列表。切换步骤在该文件的[切换](sources.md#cutover)一节中。

## 未完成的 TODO

- 未开始：架构页面（`reference/architecture/index.md`、`workflow-runs.md`、`design-decisions.md`）。三者都只有标题，因此我们在 2026-08-21 把该分组从站点隐藏（文件夹条目在 `website/docs.sync.config.mjs` 中被注释掉）。文件保留在磁盘上并带有 WIP 注释。链接到它们的已发布页面（`reference/glossary.md` 到概览，`customize/project-config.md` 到工作流运行）在分组重新列出之前会回退到 GitHub 源文件。
- 未开始：Help 和 Legacy 页面（`help/faq.md`、`help/troubleshooting.md`、`help/legacy/migration.md`）。FAQ 只有一个答案，另外两个只有标题，因此我们在 2026-08-21 把两个小节都从站点隐藏（在 `website/docs.sync.config.mjs` 中被注释掉，机制与 Guides 相同）。文件保留在磁盘上并带有 WIP 注释。链接到它们的已发布页面（`start/setup.md` 到 FAQ，`reference/glossary.md` 到迁移）在小节重新列出之前会回退到 GitHub 源文件。
- 未开始：`start/overview.md` 故意为空。我们在 2026-08-21 清空了骨架（标题、叙述节拍、图表画廊），以从头重写落地页。旧的卖点（"在代码写出来之前提供一份共享、可评审的计划"）在计划模式无处不在的今天已经低估了 OpenSpec；重写应强调让较大的功能保持在正轨上并保持一致（团队、git 原生、预期行为与实现行为、控制回路框架）。任务说明在 `Notes.md`（"Start > Overview"）；图表候选随画廊一起消失，存在于 git 历史中。在重写落地之前该页面不在站点上：其条目在 `website/docs.sync.config.mjs` 中被注释掉，且 `/docs` 重定向到 Installation（`website/public/_redirects` 加上文档页面路由中的回退）。恢复它只需取消一处注释并移除两个重定向。只教一次的规则仍然适用：循环在这里只作为卖点出现。
- 产品反馈，不是文档任务：spec-driven 的设计 `instruction` 列出了六个小节（包括 Migration Plan 和 Open Questions），但 `schemas/spec-driven/templates/design.md` 只有四个标题。文档原样展示了两者；不一致属于上游。2026-08-14 在整合 spec-driven 页面时记录。
- 产品反馈，不是文档任务：`openspec store setup --remote` 把 URL 写入 `store.yaml`，但从不配置 git `origin`，因此"setup --remote，然后 `git push -u origin main`"按字面会失败；存储页面改为展示 `git remote add`。`openspec doctor` 中可粘贴的缺失存储修复由 `references:` 远程驱动，而不是 `store.yaml`。2026-08-21 在移植存储页面时记录。
- 风格指南后续（`.agents/skills/write-openspec-docs/writing.md`），来自存储页面的评审轮次，2026-08-21：绝不使用页面尚未展示过的术语（说"`store:` 行"，而不是"指针"；先展示产物再定义）；当行为取决于读者的起始状态时，枚举这些状态并逐一走到结果；句子的主语是你、OpenSpec 或你的智能体，绝不是实现单元（"解析器选择"）或一类事物（"仅存储项目会……"）；当已定义的术语在一节之后再次使用时，在使用点用一句括号重新解释。
- 代码块约定后续，2026-08-21：存储页面把命令放在带一行 `#` 注释的 `bash` 代码块中，把 OpenSpec 输出放在单独的 `yaml` 代码块中。`customize/schemas.md` 仍使用带 `$` 提示符的 `console` 代码块（第 78、114、137、145 行；提示符在第 24 和 115 行）；风格指南应命名该约定，该页面应采用它。
- Monorepo：message-map 第 37 行仍是一个缺口。"把包当作独立仓库"之后可能落在存储页面；不属于当前页面。

- `reference/cli.md` 已完整起草：命令表加上每个真实命令一节，事实来自工作区运行（2026-08-11）。start/setup.md 的"技能、命令或两者"一节所设置的 `delivery` 键在那里只作为命令输出出现；它的字段级归属页 `reference/configuration/config-json.md` 已起草（2026-08-14）。
- 遥测未记录。`OPENSPEC_TELEMETRY=0` 在目录树中任何地方都没有出现；Deno 安装命令授予 `--allow-net=edge.openspec.dev` 却没有解释（遥测说明被有意撤下，等待一个真正的归属页）。现在归属页已存在：编写 `reference/configuration/environment-variables.md`（环境变量、收集什么、退出选项、CI 自动禁用），然后让 Deno 一节链接到它来解释该标志。2026-08-07 记录；归属页于 2026-08-10 确定。
- 产品反馈，不是文档任务：init 不会说明全局配置档何时改变了它写入的内容。一台 `profile: custom` 的机器会静默安装与标准机器不同的工作流集合，而 init 输出中没有任何内容指明塑造它的配置档。2026-08-05 在验证 installation.md 时记录；跟踪上游，不要在正文中掩盖。
- 产品反馈，不是文档任务：从默认集合中移除 sync-specs 技能；它的职责读起来像参考内容而非工作流，并且它让每个读者都要扫描的技能列表变长。2026-08-08 在编写 start/setup.md 的工作流树时记录。
- 产品反馈，不是文档任务：让共享的 `.agents/` 文件夹成为每个工具的默认安装目标，工具专属文件夹（`.claude/` 等）作为例外。文档在示例中已经偏好 `.agents/`；产品应与之匹配。2026-08-08 记录。
- `help/troubleshooting.md` 的骨架没有安装时失败（`command not found`、Node 版本错误、PATH）的小节。旧的 `docs/troubleshooting.md` 涵盖了它们；`start/installation.md` 内联承载了注意事项，但没有症状到修复的归属页。添加一个小节或 installation.md 的锚点。2026-08-10 在旧文档信息审计时记录。
- 缺失的指南：迭代流程。new/continue/fast-forward 没有负责判断的页面：该流程是什么、何时选择它而不是 propose，以及 ff 与 continue 的区别。旧的 `docs/workflows.md` 涵盖了它（Two Modes、When to Use What）；`sources.md` 把该页面的机制路由到 `guides/apply.md`，把约定路由到 `reference/skills.md`，因此选择本身无处落地。可能是一个 Guides › Using 页面，插在 Explore 和 Review the plan 之间，并指向 `customize/profiles.md`（这些技能是核心集合之外的可选工作流）。只保留 ff 与 continue 的经验法则；workflows.md 的其余部分未经验证。2026-08-11 记录。相关：message-map 第 29 行把 apply.md 的节奏问题表述为起草时的节奏，即同一个创建阶段的选择；当本指南落地时修正该行的措辞或归属。2026-08-14 记录。
- 缺失的指南：与 git 协作。OpenSpec 从不提交或创建分支，因此每个 git 决策都落在读者身上而没有页面回答：是在 propose 之前还是之后创建分支、一个任务是否单独提交、PR 里放什么、归档提交落在哪里。`guides/teams.md` 负责归档与 PR 的顺序；其余无归属。可能是 Adoption 分组中的一个 `guides/` 文件。2026-08-08 记录。
- `customize/skills.md` 已搁置：骨架保留在磁盘上，但不在页面索引、侧边栏和同步配置中。编辑已安装的技能提示目前还没有好的答案（`openspec update` 会覆盖修改）；message-map 把该问题保留为缺口。当产品对如何在更新后保留修改有了真正的方案时再恢复。2026-08-14 搁置。
- `guides/examples.md` 已搁置：骨架保留在磁盘上，但不在页面索引、侧边栏和同步配置中。对本产品而言，刻意编造的示例会教错东西；当来自真实使用的已归档变更可以填充它时再恢复该页面。内容计划（弱草稿与评审后草稿的对照、已归档变更画廊）在文件的注释中。2026-08-11 搁置。
- 产品反馈，不是文档任务："expanded" 仍存在于产品字符串中，且 update 工作流在选择器中没有标签。唯一存储的配置档值是 core 和 custom，但 `src/core/templates/workflows/update-change.ts` 写着 "expanded-profile workflow"，而 `WORKFLOW_PROMPT_META`（`src/commands/config.ts`）没有 `update` 条目，因此 `openspec config` 工作流选择器会把一个核心工作流渲染为原始的 `update` / "Workflow: update"。文档已统一使用 core/custom，并以"扩展集合"作为动词（2026-08-12）。2026-08-12 在术语表产品扫描时记录。
- 产品反馈，不是文档任务：尽快收敛到只有技能。一个工作流的技能和命令是相同的指令，Claude Code 已在上游把命令合并进技能，而设置部分花了整整一小节解释为什么存在两种形式。命令消失后每个页面都会更简单。2026-08-08 在编写 start/setup.md 时记录。
- 网站体验待办，属于站点构建而非正文：i18n；在现有关键词搜索之上叠加 AI 搜索（一个"问文档"的答案框，而不仅仅是匹配）；把 Survey 调色板（DESIGN.md 令牌）带入明暗两种模式的正式主题，而不是默认的暗色主题。同一轮可打包的候选：`llms.txt` 加上每页的"复制为 Markdown"按钮以便智能体摄取页面、代码块上的复制按钮，以及"在 GitHub 上编辑此页"链接。2026-08-11 记录。
