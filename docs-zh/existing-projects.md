# 在现有项目中使用 OpenSpec

**你不需要一开始就为整个代码库写文档。你只为即将变更的部分编写 specs。** 这是在现有项目上采用 OpenSpec 最重要的一点，也是 OpenSpec 以棕地优先（brownfield-first）方式构建的原因。

一种常见的担忧是这样的："我的应用有 80,000 行老代码。难道我要为全部代码写完 specs，OpenSpec 才有用吗？"不用。你会讨厌那样，我们也是。OpenSpec 一次一个变更地增长你的 specs。第一个变更记录它触及的那一片，下一个变更记录它那一片，几个月后，你的 specs 会围绕你实际做的工作自然充实起来。

本指南展示如何在第一天就开始，而不必一口吃成胖子。

## 三十秒版本

```bash
$ cd your-existing-project
$ openspec init          # adds openspec/ and your AI tool's commands
```

然后，在你的 AI 聊天中：

```text
/opsx:explore            # optional: have the AI read the area you'll touch
/opsx:propose <a real, small change you actually need>
/opsx:apply
/opsx:archive
```

现在你的 specs 精确描述了该变更触及的那部分系统，仅此而已。这就对了。你不用再为另外 80,000 行操心。

## 为什么 delta 优先就是全部诀窍

OpenSpec 变更以 **delta** 形式编写：`ADDED`、`MODIFIED`、`REMOVED`。delta 描述的是相对于当前行为的变化，而不是整个系统。

这正是棕地工作所需要的。你很少是从零构建。你是在加一个字段、修一个重定向、收紧一个超时。delta 让你能精确地说明那一处变更，而不必先写一份 40 页的周边系统 spec。

所以你的 `openspec/specs/` 目录一开始并不是完整齐全的。它几乎为空，然后逐渐累积。每个归档的变更都会把它的 delta 合并进来。`auth/` 的 spec 只有在你做过几次 auth 变更之后才会变得详尽，而那正是你希望它详尽的时候。

如果想了解更深入的机制，参见 [概念：Delta Specs](concepts.md#delta-spec)。

## 在真实代码库上的第一个变更

挑一件小而真实的事。不要玩具，不要重写。选一个你这周本来就要做的变更。小的首次变更能以低风险教会你工作流。

**第 1 步：让 AI 阅读相关区域。** 在陌生或庞大的代码库上，这正是 `/opsx:explore` 发挥价值的地方。把它指向你即将触及的部分，让它在提案之前先梳理清楚运作方式。

```text
You: /opsx:explore

AI:  What would you like to explore?

You: I need to add rate limiting to our public API, but I'm not sure
     how requests currently flow through the middleware.

AI:  Let me trace it... [reads the router, middleware stack, and config]
     Requests hit Express, pass through auth middleware, then your
     controllers. There's no rate-limiting layer today. The cleanest
     insertion point is a middleware right after auth. Want me to scope it?
```

注意，AI 现在理解了你的实际结构，所以它写的提案会贴合你的代码，而不是通用模板。在大型代码库上，这一个习惯能省下最多痛苦。参见 [先探索](explore.md)。

**第 2 步：提案变更。** 提案及其 delta spec 只记录这一个变更。

```text
You: /opsx:propose add-api-rate-limiting
```

**第 3 步：构建并归档**，使用 `/opsx:apply` 和 `/opsx:archive`，与任何变更一样。归档之后，你就有了关于限流行为的真实 spec，它源自你本来就需要的一个变更。

## 更喜欢有人带路？使用 onboard

如果你更想看着整个循环在你自己的代码上带讲解地发生，扩展命令 `/opsx:onboard` 正是这么做的：它扫描你的代码库寻找一个小而安全的改进，然后带你完成提案、构建和归档，并解释每一步。

先开启扩展命令：

```bash
$ openspec config profile      # select the expanded workflows
$ openspec update              # apply them to this project
```

然后在聊天中：

```text
/opsx:onboard
```

这是在真实项目上最温和的入门方式，最后会留下一个真实的（小的）变更，你可以保留或丢弃。参见 [命令：`/opsx:onboard`](commands.md#opsxonboard)。

## "但我已经有需求文档了"

也许你有 PRD、SRS、正式 spec，甚至 TLA+ 模型。很好。你不需要整体导入它们，也不需要把它们扔掉。

把现有文档当作**探索的素材**，而不是要转换的 specs。开始一个变更时，把相关章节粘贴给 AI 或指向它，让它从中提炼出聚焦的 OpenSpec delta。delta 以 OpenSpec 可测试的需求与场景形式，记录你现在正在改变的行为。你的原始文档留在原处作为背景。

实话实说的原因：OpenSpec specs 刻意以行为为先，并且限定在变更范围内。40 页的 PRD 是另一种产物，承担另一种职责。强行做一次性批量转换，往往会产生一份庞大、过时、没人信任的 spec。让 specs 从真实变更中生长，才能保持准确。

```text
You: /opsx:explore
You: Here's the section of our PRD about checkout. I'm implementing the
     "guest checkout" requirement next.
     [paste the relevant requirement]
AI:  [reads it, asks clarifying questions, then helps scope a change]
You: /opsx:propose add-guest-checkout
```

## 在大型代码库中组织 specs

Specs 位于 `openspec/specs/` 下，按**领域（domain）**分组：领域是一个逻辑区域，与你的团队思考系统的方式相符。你不必预先设计整个分类体系。当某个区域的第一个变更需要时，再创建对应的领域文件夹。

常见的领域划分方式：

- **按功能区域：** `auth/`、`payments/`、`search/`
- **按组件：** `api/`、`frontend/`、`workers/`
- **按限界上下文：** `ordering/`、`fulfillment/`、`inventory/`

选一个让新人看了会点头的就行。之后可以再细化。参见 [概念：Specs](concepts.md#spec)。

## Monorepo 与跨仓库的工作

对于 monorepo，最简单的模型是在仓库根目录放一个 `openspec/` 目录，领域对应你的各个包或服务。这覆盖了大多数团队。

如果你的工作确实跨越**多个仓库**（或几个你当作独立项目对待的包），OpenSpec 有一个 beta 的 **stores** 功能：规划放在它自己的独立仓库中，你的任何代码仓库都可以引用它，这样计划不必住在某一个仓库的 `openspec/` 文件夹里。它还是 beta，所以请把它的命令和状态视为仍在演进。先从 [Stores 用户指南](stores-beta/user-guide.md) 了解心智模型和最小可用路径。

## 几点坦诚的提醒

- **克制回填一切的冲动。** 为你不打算改动的代码写 specs 感觉很有产出，但通常并非如此。那些 specs 会过时，因为没有任何东西迫使它们跟上现实。让真实变更驱动你的 specs。
- **让早期变更保持小。** 你最初的几个变更既是交付，也是在学节奏。紧凑的范围让循环更快，教训也更便宜。
- **把 `openspec/` 提交到 git。** 你的 specs 和 archive 应该与它们描述的代码一起纳入版本控制。
- **给 AI 上下文。** 在约定很强的大型代码库上，填写 `openspec/config.yaml` 的 `context:`，让每个提案都尊重你的技术栈和模式。参见 [自定义](customization.md#项目配置)。

## 接下来去哪里

- [先探索](explore.md) - 在改动代码之前先理解它的关键习惯
- [入门](getting-started.md) - 完整的首次变更演练
- [编辑与迭代变更](editing-changes.md) - 随着理解加深调整变更
- [概念：Delta Specs](concepts.md#delta-spec) - 为什么 delta 让棕地工作更干净
- [自定义](customization.md) - 让 OpenSpec 了解你项目的约定
