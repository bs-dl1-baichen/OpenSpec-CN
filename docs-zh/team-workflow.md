# 团队中的 OpenSpec

其他指南中的所有内容，无论你是单打独斗还是二十人的团队，都同样适用。团队中变化的是边缘问题：spec 放在哪里、队友如何审查计划，以及这一切如何融入我们已有的 pull request 流程？

简短的回答：一个 change 就是文件，OpenSpec 从不提交、推送或拉取你的项目。因此它融入你现有的工作流，而不是取代它。本页详细说明了行之有效的约定。

## 一条规则：OpenSpec 不提交也不同步你的项目

OpenSpec 读写 `openspec/` 下的纯 Markdown。它从不提交、创建分支、推送或拉取你的项目——也从不自行克隆或同步 [store](stores-beta/user-guide.md)。这意味着：

- **你像提交任何源代码一样提交 `openspec/`。** Spec、活动 change 和归档都是项目历史的一部分。（是的，提交整个文件夹——见 [FAQ](faq.md#我应该把-openspec-文件夹提交到-git-吗)。）
- **一个 change 就是一个像代码一样进行版本控制的文件夹。** `openspec/changes/add-dark-mode/` 只是分支上的文件。
- **下面的一切都是约定，而非强制。** OpenSpec 不会强迫你这样做；它只是恰好契合。

## 日常循环

行之有效的工作流将一个 change 映射到一个分支和一个 pull request：

```
git switch -c add-dark-mode        start a branch, as usual
   │
/opsx:propose add-dark-mode        draft the plan (proposal + specs + tasks)
   │
REVIEW THE PLAN                    you read it before any code — see Reviewing a Change
   │
/opsx:apply                        build it; artifacts + code change together
   │
git commit && open a PR            the PR contains the spec delta AND the code
   │
teammate reviews, merges
   │
/opsx:archive                      fold the delta into specs/, move the change to archive/
```

计划和代码并排存在于同一个分支中，因此你的队友可以一起审查两者，而且六个月后归档的 spec 仍然能解释代码为何是现在这个样子。

## 在 pull request 中审查 spec

这是团队感受到回报的地方。当 PR 包含该 change 的 delta spec 时，审查者会得到原始 diff 永远无法提供的东西：**在阅读任何一行代码之前，先看到这个 change 应该做什么的通俗语言陈述**。

给审查者的良好审查顺序：

1. **阅读 `proposal.md`** — 这是正确的问题和范围吗？
2. **阅读 `specs/` 下的 delta** — "完成"是否被正确定义？（这就是[审查变更](reviewing-changes.md)的两分钟流程，现在发生在 PR 中。）
3. **然后阅读代码 diff** — 它是否恰好交付了那些 requirement？

不同意*方法*的审查者可以针对提案廉价地提出异议，而不是在 300 行代码中反复争论。将 delta spec 放在 PR 描述靠前的位置，或指引审查者查看 change 文件夹，让他们从那里开始。

## 何时归档

归档会将 change 的 delta 合并到主 `openspec/specs/` 中，并将 change 文件夹移动到 `openspec/changes/archive/YYYY-MM-DD-<name>/`。由于 `specs/` 是**共享的事实来源**，时机在团队中很重要。两种可行的约定：

- **在 PR 合并后归档（推荐）。** 分支承载活动 change；一旦合并到主分支，就在那里归档（通常是一个很小的后续提交或计划清理）。这确保共享的 `specs/` 只随真正交付的工作前进。
- **在 PR 内归档。** 对小型团队更简单：添加代码的同一个 PR 也进行同步和归档。代价是你的 `specs/` diff 和代码 diff 一起落地，这可能会让 PR 更嘈杂。

选择一种并保持一致。无论哪种方式，`/opsx:archive` 都会检查任务是否完成，并主动提出先同步，因此不会有半成品意外合并。

## 两个人，并行变更

由于 change 是独立的文件夹，它们不会冲突：

- **不同的 change，不同的人——没问题。** `add-dark-mode` 和 `rate-limit-login` 是不同分支上的不同文件夹；在两者都归档之前，它们互不接触。
- **一个 change，一个负责人。** 两个人编辑同一个 change 文件夹，就像两个人编辑同一个文件一样会冲突。让一个 change 只有一位作者，或者将其拆分为两个 change（这也是[合理把握规模](writing-specs.md#合理把握变更的规模)的另一个理由）。
- **唯一会出现冲突的地方是 `specs/`。** 如果两个 change 都修改了*同一个* requirement，归档第二个时会在 `openspec/specs/…/spec.md` 中冲突——像处理任何合并冲突一样解决它，保留反映现实的 requirement。这很少见，而且这是一个特性：这是 git 在告诉你两个 change 对系统应如何行为存在分歧。

## 当规划超出单个仓库

以上一切都假设计划位于代码仓库自己的 `openspec/` 文件夹中，这是正确的默认值。当你的规划真正跨越多个仓库或团队时——一个功能触及三个服务，或者需求由一个团队拥有、其他团队消费——这正是 beta 版 **stores** 功能的用途：规划拥有自己的仓库，任何代码仓库都可以指向它。从 [Stores 用户指南](stores-beta/user-guide.md)开始。

## 接下来去哪里

- [审查变更](reviewing-changes.md) — 审查流程，现在位于你的 PR 中。
- [编写好的 Spec](writing-specs.md) — 包括如何合理把握 change 的规模，使其适合一个分支。
- [Stores 用户指南](stores-beta/user-guide.md) — 跨越仓库和团队的规划。
