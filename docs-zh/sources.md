# 当前每个页面的去向

新旧映射：起草时每个 `docs-lab/` 页面的来源材料，以及切换时的重定向列表。目标结构是 [README.md](README.md) 中的页面索引。

| 当前（`docs/`） | 去向 |
|---|---|
| README.md（索引） | `start/overview.md`，重写为卖点和路由 |
| getting-started.md | `start/quickstart.md` |
| installation.md | 拆分：`start/installation.md`（机器级：矩阵、更新、卸载）· `start/setup.md`（项目级：init、init 写入什么、技能与命令的交付方式、存储路由） |
| how-commands-work.md | `start/quickstart.md`（内联标签）· `help/faq.md` · `help/troubleshooting.md` |
| existing-projects.md | `guides/existing-codebases.md`（"现有代码库"）；演练部分移到 `start/quickstart.md` |
| overview.md | `guides/concepts.md` |
| concepts.md | `guides/concepts.md`（核心）· 增量格式移到 `reference/schemas/spec-driven/index.md`（增量规范一节）· 内嵌术语表被删除 |
| explore.md | `guides/explore.md` |
| workflows.md | `guides/apply.md`（执行模式、continue/ff）· `reference/skills.md` |
| opsx.md | 拆成四份：配置移到 `customize/project-config.md` · 命令移到 `reference/skills.md` · 理念移到 `guides/concepts.md` · 架构移到 `reference/architecture/` |
| reviewing-changes.md + writing-specs.md | `guides/review-the-plan.md`（合并） |
| editing-changes.md | `guides/change-course.md` |
| team-workflow.md | `guides/teams.md` |
| examples.md | 搁置：`guides/examples.md` 骨架保留在索引和同步配置之外，直到存在真实的已归档变更（见 README TODO） |
| community.md | `community/index.md`（开源项目和提交指南） |
| customization.md | `customize/project-config.md` + `customize/schemas.md` + `customize/overview.md`（决策阶梯）· schema.yaml 字段移到 `reference/schemas/schema-yaml.md` · 社区目录移到 `community/index.md` |
| multi-language.md | `customize/project-config.md` §context，"另一种语言"说明 |
| stores-beta/user-guide.md | `multi-repo/stores.md` · 工作集一节移到 `multi-repo/worksets.md` |
| commands.md | `reference/skills.md`（旧版 `/openspec:*` 一节被移除） |
| cli.md | `reference/cli.md`（减去安装，安装移到 `start/installation.md`） |
| supported-tools.md | `reference/supported-tools.md` |
| glossary.md | `reference/glossary.md` |
| faq.md | `help/faq.md`（未发布模型的声明被删除；更新/卸载移到 `start/installation.md`） |
| troubleshooting.md | `help/troubleshooting.md`，全部 5 份副本的权威归属页，加上获取帮助 |
| migration-guide.md | `help/legacy/migration.md`（降级） |
| agent-contract.md | **off-site**，移到仓库侧的贡献者文档 |

没有单一当前来源的新页面：`customize/overview.md`、`customize/profiles.md`（目前：分散在 12 个页面中的两行片段），以及 `reference/schemas/` 和 `reference/configuration/` 小节（它们取代了计划中的 `reference/file-formats.md`）。

## 切换

把 `website/docs.sync.config.mjs` 指向这里，在 `website/public/_redirects` 中添加新旧重定向，并验证 `llms.txt` / `llms-full.txt` / 每页 markdown 路由。`docs/` 保持原位。迁移过来的社区目录包含指向新归属的链接；其余遗留页面保持不动。站点不再读取它们。
