# 先探索

**`/opsx:explore` 是你的思考伙伴。只要你有问题但还没有计划，就用它。** 它会调查你的代码库，与你一起权衡选项，并厘清你真正想要什么，这一切都发生在写下任何一行代码之前。当图景清晰后，它会把工作交给 `/opsx:propose`。

如果你要从这些文档中带走一个习惯，就带走这个：**不确定时，先探索再提案。**

为什么这很重要。AI 编程助手很急切。你含糊地问，它们会自信地构建出*某个东西*，只是可能不是你需要的那个。探索就是解药。它是一场没有风险的对话，你和 AI 在其中一起找出正确的方向，这样当你提案时，提的就是对的东西。

## 何时探索

探索作为第一步的适用场合比人们想象的要多。以下任一情况成立时就用它：

- 你知道*问题*但不知道*解决方案*。（"页面感觉慢。""认证一团糟。""我们老是收到重复订单。"）
- 你在几种方法之间做选择，希望结合实际代码把权衡摆出来。
- 你刚接触一个代码库，需要在改动之前理解某处是怎么工作的。
- 需求还很模糊，你想在投入之前把它们理清。
- 你怀疑工作量比看起来更大或更小，想诚实地划定范围。

只有当你已经确切知道要什么以及怎么做时，才跳过探索。那种情况下直接去 [`/opsx:propose`](commands.md#opsxpropose)。

## 它做什么（以及不做什么）

探索是一场**对话**，不是生成器。

**它会：**
- 阅读并搜索你的代码库来回答真实问题。
- 比较选项并指出各自的权衡。
- 画图让设计变得清晰可读。
- 帮你把模糊的想法收窄成具体、可构建的范围。
- 在你要求或接受它的提议时记录探索：它用 `openspec new change` 搭建变更骨架，并写入你指定的规划产物，或更新现有变更的产物。
- 准备好时过渡到 `/opsx:propose`。

**它不会：**
- 编写或修改代码。探索在任何路径下都不写代码，包括记录时。
- 设计或编辑你的 schema 或模板。塑造那些属于变更，而不是思考。
- 自行启动变更或写入产物。除非你要求，或它提议时你同意，否则它什么都不写；而且只写你同意的内容，加上启动变更所需的设置文件（见下文）。
- 推着你去记录。当思考成形时它会提议；由你决定。

这就是重点。探索不花你任何成本，在你表态之前也不让你承诺任何事。你可以探索三条死胡同，从每条中学到东西，然后只提案那条活下来的路径。

## 它已经装好了

好消息：`/opsx:explore` 随默认的 **core** 配置一起提供，与 `propose`、`apply`、`update`、`sync` 和 `archive` 并列。你不需要启用任何东西。如果你的项目已经设置好 OpenSpec，探索就在你的 AI 聊天中可用。（与所有 `/opsx:*` 命令一样，你在助手的聊天中输入它，而不是终端。参见 [命令如何工作](how-commands-work.md)。）

## 一个完整示例

看看一个模糊的担忧如何变成一个精准、可构建的变更。

```text
You: /opsx:explore

AI:  What would you like to explore?

You: Our checkout sometimes creates duplicate orders. I don't know why
     and I don't know how to fix it safely.

AI:  Let me dig into the checkout path...
     [reads the order service, the payment webhook handler, and the
      client submit logic]

     Here's what I found. There are two ways a duplicate can happen:

     1. The client can submit twice (double-click, retry on slow network).
        Nothing debounces it.
     2. The payment webhook can fire more than once, and the handler
        creates an order each time. There's no idempotency key.

     Cause #2 is the dangerous one: it can charge and fulfill twice.

     Three ways to fix it, roughly in order of robustness:
     - Idempotency key on the order-creation endpoint (handles both causes)
     - Dedup on the webhook by payment-intent id (handles #2 only)
     - Client-side debounce (handles #1 only, papers over the real bug)

     Given your code already stores the payment-intent id, the
     idempotency-key approach is a small change with the biggest payoff.
     Want me to scope that?

You: Yes, let's do the idempotency key.

You: /opsx:propose add-order-idempotency-key

AI:  Created openspec/changes/add-order-idempotency-key/, with a proposal
     and delta spec grounded in what we just found. Ready for implementation.
```

注意发生了什么。起点是"有东西不对，我不敢碰它"。二十秒的探索把它变成了一个明确的根因、三个排序后的选项、一个结合现有代码的建议，以及一个精确的变更。随后的提案之所以精准，是因为思考先发生了。

## 交接给提案

探索不会归档到任何地方。准备好时，你只需启动一个变更，AI 会把对话中的上下文带入产物。

```text
explore  ──►  propose  ──►  apply  ──►  archive
 (think)     (agree)       (build)     (record)
```

你可以用平实的语言说（"我们把它变成一个变更吧"），也可以直接运行 `/opsx:propose <name>`。无论哪种方式，你刚做的探索都会成为提案的基础，而不是用完即弃的聊天。

你也可以让探索在不离开对话的情况下记录变更本身："为这个启动一个变更"会搭建文件夹，"把提案也写了"则只写入你指定的产物。搭建骨架还会写入变更自身的元数据，并补齐你项目顶层缺失的东西（`openspec/specs/`、`openspec/changes/archive/`、`config.yaml`）。

这与交接到达的是同一个终点，只有一个区别：propose 会写入你的 schema 达到可实施状态所需的整套产物，而记录只写入你指定的产物。

如果你使用扩展命令集，探索可以改为交接给 `/opsx:new`，以便逐步创建产物。参见 [工作流](workflows.md)。

## 做好探索的建议

- **带来问题，而不是解决方案。** "登录感觉慢"给 AI 留出了调查空间。"加个 Redis 缓存"则让你预先承诺了一个尚未验证的答案。
- **把权衡问出来。** "每个选项的缺点是什么？"会得到更诚实的比较。
- **先让它读。** 最好的探索始于 AI 真正查看你的代码，而不是猜测。如果有帮助，把它指向相关区域。
- **中途放弃也没关系。** 如果探索表明这个想法不值得做，那也是胜利。你以很低的成本学到了这一点。
- **在变更中途再次探索。** 在 `/opsx:apply` 期间卡住了？你可以退回来探索一个子问题，然后再返回。

## 坦诚的权衡

**你得到的：** 探索能在成本最低的时刻发现错误方向，就在你承诺任何事之前。它在陌生代码中尤其强大，AI 阅读和总结系统的能力能为你省下一个下午的摸索。

**它的代价：** 一点耐心。探索是一场对话，所以比直接发出 `/opsx:propose` 然后祈祷要慢。对于你已经真正理解的工作，这一步是纯粹的开销，应该跳过。

经验法则：任务越模糊，探索越值得；任务越清晰，越可以直接提案。

## 接下来去哪里

- [命令：`/opsx:explore`](commands.md#opsxexplore)：精确参考
- [工作流](workflows.md)：探索作为日常循环的一部分
- [示例与配方](examples.md#配方-3动手之前先探索)：完整演练中的探索
- [入门](getting-started.md)：首次变更指南，包含探索
