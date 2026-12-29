# 编写好的 Spec

你很少从空白页面开始写 spec。你用通俗语言描述一个 change，`/opsx:propose` 起草 requirement 和 scenario，然后你让它们变好。本页讲的就是最后这部分——"好"是什么样子，以及如何引导 AI 朝这个方向走。

它是[审查变更](reviewing-changes.md)的姊妹篇：审查是发现草稿中的薄弱点，编写是了解一份强有力的草稿由什么构成。

## Spec 是行为，不是代码

Spec 说明你的系统*做什么*，用任何人都能检查的术语——而不是它如何构建。它由 **requirement**（行为陈述）和 **scenario**（证明它们的具体示例）组成。

```markdown
### Requirement: Session Timeout
The system SHALL expire a session after 30 minutes of inactivity.

#### Scenario: Idle timeout
- GIVEN an authenticated session
- WHEN 30 minutes pass with no activity
- THEN the session is invalidated and the user must re-authenticate
```

将*如何做*——队列、库、表 schema——留在 `design.md` 或代码中。当行为和实现混入同一个 requirement 时，requirement 就不再可测试，并且会在代码变化的那一刻开始过时。

## 什么构成好的 requirement

好的 requirement 是一个行为，陈述得如此清晰，你可以直接交给别人去测试。

- **一条陈述，一个 `SHALL`/`MUST`。** 如果一个 requirement 有三个"并且还"从句，它实际上是三个 requirement。拆分它们。
- **可观察。** 代码之外的人应该能够判断它是否成立。"系统 SHALL 在上传超过 10 MB 时显示错误横幅"是可观察的。"系统 SHALL 优雅地处理大文件上传"则不是。
- **恰当的强度。** OpenSpec 使用 RFC 2119 关键词，它们含义不同：

  | 关键词 | 含义 |
  |---------|---------|
  | `MUST` / `SHALL` | 硬性要求。不可协商。 |
  | `SHOULD` | 强烈建议，但允许有正当理由的例外。 |
  | `MAY` | 真正可选。 |

  默认使用 `MUST`/`SHALL`。仅当你确实想表达"除非有充分理由不这样做"时才使用 `SHOULD`。

对 requirement 的检验：*一个从未见过代码的测试人员能否判断它是否通过？* 如果不能，它就需要打磨。

## 什么构成好的 scenario

Scenario 是 requirement 证明其价值的地方。每个 scenario 都是一个具体的 GIVEN / WHEN / THEN，可以变成自动化测试。

- **它检验其 requirement。** 只是用其他话重述 requirement 的 scenario 什么也测试不了。让它成为一个具有特定结果的具体情况。
- **覆盖重要的情况，而不仅仅是顺利路径。** 有效登录很容易。空输入、过期 token、第二次点击、出错的情况——这些才是 bug 所在，也是 scenario 最有价值的地方。
- **在标题中命名该情况。** "Scenario: Rejects an expired token"让审查者一眼看出覆盖了什么；"Scenario: Test 2"则不然。

一个有用的习惯：在批准之前，问自己*我最不愿意看到被破坏的那一种情况是什么？*——并确保有一个 scenario 命名了它。

## 选择正确类型的 delta

一个 change 用三种部分类型描述它对 spec 的编辑。使用正确的类型能让归档后的 spec 保持诚实：

- **`## ADDED Requirements`** — 之前不存在的新行为。
- **`## MODIFIED Requirements`** — 已经存在且正在变化的行为。包含完整的新版本；关于变化内容的简短说明有助于审查者。
- **`## REMOVED Requirements`** — 正在移除的行为，并附一行说明原因。

归档时，ADDED 会被追加到主 spec，MODIFIED 替换旧版本，REMOVED 从中删除。移除某个 capability 的最后一个 requirement，你就将其退役：与其留下一个空无一物的 spec，归档会删除 `openspec/specs/<capability>/spec.md`。由于这是归档中唯一会移除文件的步骤，它必须被明确要求——在 change 的 `.openspec.yaml` 中添加 `retire_capabilities: true`，与文件已经需要的 `schema:` 并列。没有它，归档会中止并告知你。退役会删除整个文件，因此当 spec 包含标题、`## Purpose` 和 requirement 块之外的任何内容时也会被拒绝——一个 `## Notes` 部分、requirement 下的注释。中止会指出那些行；将它们移到 `## Purpose` 或某个 requirement 中，或者手动删除该 spec。对于调用者检出中的 spec，归档输出还会指出恢复已提交文件的 `git checkout`；选中的 store 则收到检出范围的恢复指引。如果你把真正的 change 标记为 ADDED，你会得到两个相互竞争的 requirement；如果你把新行为描述为 MODIFIED，则没有可替换的内容。拿不准时，打开当前 spec 看看该 requirement 是否已经存在。

还有一个部分值得了解。当你的 delta 创建一个尚不存在的 capability 时，用 `## Purpose` 开头——用一两句话说明该 capability 的用途。归档会将其用作它创建的主 spec 的 Purpose；跳过它，你会得到一个 `TBD` 占位符需要手动填写。现有 spec 已经有 Purpose，因此 delta 的 Purpose 在那里会被忽略——直接编辑 `openspec/specs/<capability-path>/spec.md` 来更改它。这里，`<capability-path>` 是相对于 `specs/` 的目录，例如扁平项目中的 `user-auth`，或按领域组织的项目中的 `identity/user-auth`。

## 合理把握变更的规模

最常见的编写错误不是措辞糟糕的 requirement——而是一个试图成为三个 change 的 change。

**一个好的 change 有一个你能用一句话说出的意图。** "添加一个深色模式开关。""对登录端点限流。""将会话从 cookie 迁移出去。"如果描述这个 change 需要很多"并且还"，那就是拆分的信号。

Change 过大的迹象：

- 提案的范围读起来像一份不相关功能的列表。
- 审查它需要一下午，所以没人会去审查。
- 两个人无法在不冲突的情况下处理它。
- 一半的任务可以单独交付。

更小的 change 更容易审查，更容易在一个专注的会话中构建，也更容易在六个月后只剩归档时进行推理。你总是可以并行运行多个 change——见[编辑与迭代](editing-changes.md)和[工作流](workflows.md)。

相反的情况也会发生：一行拼写错误修复不需要三个 requirement 和一份设计文档。让形式与风险相匹配。

## 如何引导 AI 写出好的草稿

由于 `/opsx:propose` 负责初稿，你得到的结果质量取决于你给它的质量。你不必手写 requirement——你必须很好地引导 AI：

- **说明意图和边界。** *"添加一个首次加载时遵循操作系统设置的深色模式开关——不要动现有的主题 API。"* 范围之外的那一半与范围之内的一半同样重要。
- **命名你关心的情况。** *"确保有一个针对已经手动选择主题的用户的 scenario。"* AI 会覆盖你指出的内容。
- **然后编辑。** 它就是纯 Markdown。收紧模糊的 `SHALL`、删除什么也不测试的 scenario、添加它遗漏的情况——或者让 AI 来做：*"超时 requirement 很模糊，把它固定为 30 分钟。"*

起草、打磨、重复。几轮之后就会产生一份你会信任的 spec，这正是全部意义所在。

## 快速检查清单

- [ ] 每个 requirement 都是一个带有 `SHALL`/`MUST` 的可观察行为。
- [ ] requirement 中没有混入实现细节。
- [ ] 每个 requirement 至少有一个真正检验它的 scenario。
- [ ] 重要的边界和错误情况都有 scenario，而不仅仅是顺利路径。
- [ ] Delta 相对于当前 spec 正确使用了 ADDED / MODIFIED / REMOVED。
- [ ] 整个 change 有一个你能用一句话说出的意图。

## 接下来去哪里

- [审查变更](reviewing-changes.md) — 发现遗漏内容的两分钟流程。
- [概念](concepts.md) — spec、change 和 delta 背后的更深层模型。
- [示例与配方](examples.md) — 从头到尾的真实 change。
