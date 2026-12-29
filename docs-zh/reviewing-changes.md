# 审查变更

OpenSpec 的全部承诺在于：你与你的 AI **在编写任何代码之前就就构建什么达成一致。** 只有当你真正阅读了 AI 起草的内容，这种一致才有意义。本页讲的就是你进行这项工作的两分钟——打开什么、按什么顺序、以及要留意什么。

这个赌注很简单：在一段话的计划中发现错误方向几乎不花成本。在 300 行代码中发现同样的错误方向则不然。审查就是你兑现这个赌注的地方。

## 你进行审查的两个时刻

恰好有两个：

```
/opsx:propose ──► REVIEW THE PLAN ──► /opsx:apply ──► REVIEW THE CODE ──► /opsx:archive
                  (before any code)                    (/opsx:verify)
```

1. **在 `/opsx:propose`（或 `/opsx:ff`）之后**、`/opsx:apply` 之前——趁计划还只是文字时阅读它。
2. **在构建之后**，使用 `/opsx:verify`——检查代码是否真正实现了计划所说的内容。

第一次审查最能为你省下成本，也是人们最常跳过的一次。本页大部分篇幅都花在这里。

## 按这个顺序阅读

一个 change 是 `openspec/changes/<name>/` 下的一组纯 Markdown 文件。按能让你在发现错误时尽早退出的顺序阅读这些文件：

```
openspec/changes/add-dark-mode/
├── proposal.md      1. the intent and scope   ← if this is wrong, stop here
├── specs/…/spec.md  2. the requirements       ← the heart of the review
├── design.md        (only for bigger changes) — the technical approach
└── tasks.md         3. the plan of work
```

你不需要阅读每一行。你需要回答三个问题，每个文件一个。

## 提案：这是正确的问题吗？

先打开 `proposal.md`。它记录了"为什么"和"做什么"——意图、范围，以及一两段话描述的方法。

**好的样子：** 一个清晰的意图、一个你认可的范围，以及现在值得做这件事的理由。

**危险信号：**

- 它解决的是与你要求的问题略有*不同*的问题。
- 范围膨胀了——你要求一个主题切换开关，提案却"顺便"也动了认证。
- 它很模糊。"改进设置页面"不是一个范围；"添加一个遵循操作系统偏好的深色模式开关"才是。

**要回答的问题：** *这是否符合我实际要求的内容，有没有什么东西偷偷混进来？* 如果答案是否定的，停下——不要继续读，修正提案（见[提出异议](#提出异议成本很低)）。

## spec delta：是否正确定义了"完成"？

这是审查的核心。`specs/` 下的 delta spec 说明了变更交付后什么会*成立*——以 requirement 和证明它们的 scenario 的形式：

```markdown
## ADDED Requirements

### Requirement: Dark Mode Toggle
The system SHALL let a user switch between light and dark themes.

#### Scenario: Respects the OS preference on first load
- GIVEN a user who has never set a theme
- WHEN they open the app on a device set to dark mode
- THEN the app renders in dark mode
```

**好的 requirement 的样子：** 一条清晰的 `SHALL`/`MUST` 陈述，你可以直接交给测试人员，以及至少一个真正检验该陈述的 GIVEN/WHEN/THEN scenario。

**危险信号：**

- **模糊的 requirement。** "系统 SHALL 很快"无法构建也无法测试。多快算快？
- **没有 scenario 的 requirement**，或者 scenario 没有测试它所属的 requirement。
- **最有价值的发现：遗漏了什么。** AI 忠实地写下了你*说*的内容。你的工作是注意到你*忘记*说的内容。如果你最关心操作系统偏好这种情况，却没有 scenario 提到它，那这次审查就值回票价了。

阅读 delta 时问自己：*如果系统恰好——且仅仅——做到这些，我会满意吗？* 这里还不涉及代码，所以修改成本仍然很低。

## 任务：工作计划是否合理？

最后打开 `tasks.md`。这是 AI 将逐项完成的实现清单。

**好的样子：** 有序的步骤，每一步都可追溯到某个 requirement，没有神秘之处。

**危险信号：**

- 没有对应 requirement 的任务（这是从哪来的？）。
- 一个巨大的"实现该功能"任务，掩盖了所有真正的决策。
- 触及你刚刚批准的范围之外的任务。

你在这里不是在做估算或微观管理——你是在检查计划是否与你已经接受的 requirement 一致。

## 提出异议成本很低

如果三个问题中任何一个的答案是否定的，就说出来。没有阶段划分，也没有任何东西被锁定——你修正它然后继续。有两种方式，与[编辑变更](editing-changes.md)中完全一样：

- **自己编辑文件。** 它就是纯 Markdown；修改范围那一行、收紧一个 requirement、删除一个任务。
- **告诉 AI 哪里不对**，让它修改：*"去掉认证相关的改动——超出范围，"* *"添加一个用户已经手动选择主题时的 scenario，"* *"把任务 3 拆成 schema 和 UI。"*

然后重新阅读你修改的部分。反复起草，直到它成为一份你愿意签名的计划。这种来回*正是*产品在发挥作用。

## 代码之后：验证

工作构建完成后，`/opsx:verify` 是你的第二次审查。它会重新阅读产出物和代码，并从三个维度报告不匹配之处：

| 维度 | 检查内容 |
|-----------|----------------|
| **完整性** | 每个任务都已完成、每个 requirement 都已实现、scenario 都已覆盖 |
| **正确性** | 实现符合 spec 的意图，边界情况已处理 |
| **一致性** | 设计决策确实体现在代码中 |

```
You: /opsx:verify

AI:  Verifying add-dark-mode...

     COMPLETENESS
     ✓ All 8 tasks in tasks.md are checked
     ✓ All requirements in specs have corresponding code
     ⚠ Scenario "Respects the OS preference on first load" has no test coverage
```

它会将问题标记为 CRITICAL、WARNING 或 SUGGESTION，并且**不会**阻止归档——它只是暴露差距，把决定权留给你。这就是"AI 是否写了代码"与"它是否构建了我们一致同意的东西"之间的区别。

`/opsx:verify` 属于扩展 profile。如果你没有它，用 `openspec config profile` 开启（然后运行 `openspec update`），或者自己重新阅读 change 和 diff。

## 合理把握审查的规模

并非每个 change 都值得完整走一遍。一个单文件的拼写错误修复只需二十秒扫一眼。触及认证、支付或无法恢复的数据的 change 则值得回答上面的每一个问题。重点从来不是形式——而是把注意力花在错误代价高昂的地方，在代价不高的地方快速浏览。

## 两分钟检查清单

- [ ] 提案的意图与我要求的一致。
- [ ] 没有额外的东西混入范围。
- [ ] 每个 requirement 都足够具体，可以测试。
- [ ] 每个 requirement 都有一个真正检验它的 scenario。
- [ ] 我最关心的那种情况已被覆盖。
- [ ] 任务与 requirement 对应；没有神秘或超出范围的内容。
- [ ] 如果 AI 恰好构建这些且仅此而已，我会感到满意。

如果七项全部通过，放心运行 `/opsx:apply`。如果有任何一项未通过，那不是挫折——而是这两分钟在发挥作用。

## 接下来去哪里

- [编写好的 Spec](writing-specs.md) — 另一面：如何起草值得批准的 requirement 和 scenario。
- [编辑与迭代变更](editing-changes.md) — 开始之后修改计划的机制。
- [工作流](workflows.md) — 审查在更大循环中的位置。
