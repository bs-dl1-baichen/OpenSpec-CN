# 示例与配方

真实的变更，从头到尾。每个配方都展示你会输入的命令以及会看到的返回，方便你把自身情况对应到某个模式并照搬。这些示例使用默认的 **core** 命令（`propose`、`explore`、`apply`、`update`、`sync`、`archive`）；在扩展命令集更有帮助的地方会特别注明。

开始之前提醒一句：像 `/opsx:propose` 这样的斜杠命令输入在**你的 AI 助手的聊天**中，而 `openspec` 命令输入在**终端**中。如果这对你来说是新的，请先阅读 [命令如何工作](how-commands-work.md)。在下面的对话记录中，`You:` 和 `AI:` 是聊天，以 `$` 开头的行是终端。

> **还不确定要构建什么？** 如果你先用 `/opsx:explore` 想清楚，这些配方大多会更精准。[配方 3](#配方-3动手之前先探索) 展示了它的实际用法，[先探索](explore.md) 指南给出了完整论证。

## 配方 1：小功能，快速路径

**何时使用：** 你知道自己想要什么，而且它是一块范围有限的工作。这是最常见的配方。

整个过程就是三条命令。提案、构建、归档。

```text
You: /opsx:propose add-logout-button

AI:  Created openspec/changes/add-logout-button/
     ✓ proposal.md — why and what
     ✓ specs/      — the new requirement and its scenarios
     ✓ design.md   — technical approach
     ✓ tasks.md    — implementation checklist
     Ready for implementation. Run /opsx:apply.
```

现在读一读计划。打开提案和 delta spec。这正是 OpenSpec 存在的意义：在错误假设还只是一段话、而不是 400 行代码的时候发现它。如果有不对的地方，直接编辑任意产物，然后继续。

```text
You: /opsx:apply

AI:  Working through tasks...
     ✓ 1.1 Add logout button to header
     ✓ 1.2 Clear session on click
     ✓ 1.3 Add confirmation dialog
     All tasks complete!

You: /opsx:archive

AI:  Archiving add-logout-button...
     ✓ Merged specs into openspec/specs/auth/spec.md
     ✓ Moved to openspec/changes/archive/2026-06-22-add-logout-button/
     Done. Ready for the next change.
```

就这样。登出行为现在成了你 specs 的一部分，而这个变更连同完整上下文被归档保存。

## 配方 2：缺陷修复

**何时使用：** 有东西坏了，你希望把修复记录为一次有意的行为变更，而不是一个来路不明的提交。

缺陷修复和功能开发完全一样。区别在于你如何组织提案：描述*正确*的行为，而不只是"修复这个 bug"。

```text
You: /opsx:propose fix-login-redirect-loop

AI:  Created openspec/changes/fix-login-redirect-loop/
     The proposal captures the current broken behavior and the
     intended behavior. The delta spec MODIFIES the redirect
     requirement so it's now precise and testable.
     Ready for implementation.
```

因为修复以带新场景的 `MODIFIED` 需求形式落地，下一个人（或下一个 AI 会话）看到的不只是你修好了它，还有"正确"意味着什么。然后照常运行 `/opsx:apply` 和 `/opsx:archive`。

提示：对于修复，一个好的场景就是用文字写成的回归测试。"GIVEN 一个已登出的用户，WHEN 他们提交有效凭据，THEN 他们进入仪表盘且不会被再次重定向。"写下它，实现就有了明确目标。

## 配方 3：动手之前先探索

**何时使用：** 你有问题但还没有计划。你不确定要构建什么，或者哪种方法是对的。

从 `/opsx:explore` 开始。它是一个没有固定结构的思考伙伴。它从不写代码，也不会写其他任何东西，除非你要求它记录你们的决定，或者它主动提议时你表示同意。它会阅读你的代码库并帮你做决定。

```text
You: /opsx:explore

AI:  What would you like to explore?

You: Page loads feel slow but I don't know where the time goes.

AI:  Let me look... I found three likely culprits:
     1. Large unoptimized images on the product list
     2. Synchronous data fetching that blocks render
     3. Re-renders triggered by context changes
     Which should we tackle first?

You: The data fetching one.

You: /opsx:propose optimize-product-list-fetching

AI:  Created the change, with a proposal informed by what we just
     found. Ready for implementation.
```

探索会在你为一个想法投入一次变更*之前*理清思路。当洞察成形时，去提案，AI 会把上下文带过去。

## 配方 4：同时处理两个变更

**何时使用：** 你正在做某个功能，一个紧急修复插了队。

变更是相互独立的文件夹，所以并行工作不会冲突。开始修复、交付它，然后回到功能开发，从你停下的地方继续。

```text
You: I'm partway through add-dark-mode, but I need to fix a login bug now.

You: /opsx:propose fix-login-redirect

AI:  Created openspec/changes/fix-login-redirect/. Ready for implementation.

You: /opsx:apply

AI:  Implemented the fix. All tasks complete.

You: /opsx:archive

AI:  ✓ Archived fix-login-redirect.

You: Back to dark mode.

You: /opsx:apply add-dark-mode

AI:  Resuming add-dark-mode. Picking up at task 2.3: Update Header...
```

在 `/opsx:apply add-dark-mode` 中指定变更名，就是在有多个活跃变更时把 AI 指向某个特定变更。因为 tasks 在 `tasks.md` 中记录完成情况，AI 确切知道你停在哪里。

当多个变更同时完成时，扩展命令 `/opsx:bulk-archive` 会把它们一起归档，并通过检查实际实现来消解 spec 冲突。参见 [工作流](workflows.md#并行变更)。

## 配方 5：不改变行为的重构

**何时使用：** 你在重构代码，而外部可见的行为应保持不变。

这是个有意思的情形，因为纯重构*没有任何东西要加到 specs 里*。行为契约不变，只有实现变了。所以工作体现在 design 和 tasks 中，spec delta 为空或不存在。

```text
You: /opsx:propose refactor-payment-module

AI:  Created the change. The proposal states the goal (split the
     payment module, no behavior change) and the design captures
     the new structure. No spec changes, since behavior is identical.
     Ready for implementation.
```

通过在变更的 `.openspec.yaml` 中设置 `skip_specs: true` 来显式声明空的 delta：

```yaml
schema: spec-driven
skip_specs: true
```

没有这个标记时，`openspec validate` 会拒绝零 delta 的变更（这样遗漏 specs 阶段仍会被发现）；有了它，校验通过，`openspec status` 会把 specs 阶段显示为显式跳过而不是待处理。如果重构最终确实改变了行为，从 `.openspec.yaml` 中移除 `skip_specs` 并编写 delta specs —— 校验会把该标记与 spec 文件同时存在视为冲突，所以过时的标记不会悄悄残留。

归档带标记的变更不需要额外参数（没有 delta 需要合并）。另外，`--skip-specs` 参数告诉终端命令显式跳过 spec 步骤：

```bash
$ openspec archive refactor-payment-module --skip-specs
```

同一个参数对工具脚本、CI 和纯文档变更也很方便。原则是：specs 描述行为，所以如果行为没变，spec 也不该变。参见 [概念](concepts.md#spec-是什么以及不是什么)。

## 配方 6：逐步控制（扩展命令）

**何时使用：** 复杂或有风险的变更，你希望在继续之前逐个评审每个产物。

核心的 `/opsx:propose` 会一次性起草所有内容。如果你更想一步一步来，开启扩展命令：

```bash
$ openspec config profile      # select the expanded workflows
$ openspec update              # apply them to this project
```

现在你可以增量地搭建和构建：

```text
You: /opsx:new add-2fa

AI:  Created openspec/changes/add-2fa/. Ready to create: proposal.

You: /opsx:continue

AI:  Created proposal.md. Now available: specs, design.

You: /opsx:continue

AI:  Created specs/auth/spec.md. Now available: design.
```

每个产物落地时评审它，随意编辑，满意后继续。当你希望剩下的内容一次性起草时，`/opsx:ff` 会快进完成剩余的规划产物。归档之前，`/opsx:verify` 会检查实现是否真的与 specs 一致。参见 [工作流](workflows.md#opsxff-vs-opsxcontinue)。

## 配方 7：动手学习完整循环

**何时使用：** 你已经安装了 OpenSpec，想在自己的代码上*感受*工作流，而不是玩具示例。

开启扩展命令（见配方 6），然后：

```text
You: /opsx:onboard

AI:  Welcome to OpenSpec! I'll walk you through a complete change
     using your actual codebase. Let me scan for a small, safe
     improvement we can make together...
```

`/opsx:onboard` 会找到一个真实的（小的）改进，为它创建变更、实现它并归档，同时讲解每一步。它需要 15 到 30 分钟，最后会留下一个你可以保留或丢弃的真实变更。这是最温和的学习方式。参见 [命令](commands.md#opsxonboard)。

## 从终端检查你的工作

任何时候，你都可以在终端中查看当前状态：

```bash
$ openspec list                      # active changes
$ openspec show add-dark-mode        # one change in detail
$ openspec validate add-dark-mode    # check structure
$ openspec view                      # interactive dashboard
```

这些是读取和检查工具。提案和构建仍然通过聊天中的斜杠命令完成。完整细节见 [CLI 参考](cli.md)。

## 接下来去哪里

- [先探索](explore.md)：不确定时推荐的起点
- [工作流](workflows.md)：上面的各种模式，以及何时使用各自的决策指导
- [命令](commands.md)：详解每一条斜杠命令
- [入门](getting-started.md)：标准的首次变更演练
- [概念](concepts.md)：为什么这些部分会以这种方式组合在一起
