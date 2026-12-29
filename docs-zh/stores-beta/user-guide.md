# Stores：在独立仓库中规划

> **Beta。** Stores、references、working context 和 worksets 都是新功能。
> 命令名称、标志、文件格式和 JSON 输出在不同版本之间仍可能改变形态。
> 下面的每个演练都针对当前构建运行过，但升级后请重新阅读本指南。

## 它解决的问题

OpenSpec 通常位于一个代码仓库内：代码旁边的 `openspec/` 文件夹，保存该仓库的 spec 和 change。

当你的规划规模超过一个仓库时，这就不再适用：

- 你的工作跨越多个仓库——一个功能触及 API 服务器、Web 应用和一个共享库。计划应该放在谁的 `openspec/` 文件夹中？
- 你的团队在代码存在之前就进行规划，或者规划一些永远不会在*这个*仓库中变成代码的东西。
- 需求由一个团队拥有，由其他团队消费。wiki 版本会漂移，而且你的编码 agent 反正也读不了它。

**store** 就是答案：一个独立的仓库，其全部工作就是规划。它具有你已经熟悉的 `openspec/` 结构——spec 和 change——外加一个小型身份文件。你在自己的机器上按名称注册一次，然后每个普通的 OpenSpec 命令都可以从任何地方在其中工作。

## 形态

```
            team-plans  (a store: planning in its own repo)
            ├── .openspec-store/store.yaml     identity: "I am team-plans"
            └── openspec/
                ├── specs/      what is true
                └── changes/    what is in motion
                      ▲
                      │ registered on each machine by name;
                      │ shared by pushing/cloning like any repo
        ┌─────────────┼─────────────┐
        │             │             │
    web-app       api-server     mobile-app
   (code repo)   (code repo)    (code repo)
```

两条规则让这一切保持简单：

1. **store 就是一个 git 仓库。** 你自己提交、推送、拉取和审查它。OpenSpec 从不自行克隆、同步或推送 store。
2. **声明，而非机制。** 仓库可以*声明*它们与 store 的关系（如下所示）。声明改变的是 OpenSpec 能告诉你什么——从不改变你的命令在哪里执行。

## 五分钟创建你的第一个 store

两条命令就能让你从零开始到一个可用的、store 范围的 change：

```bash
openspec store setup team-plans --path ~/openspec/team-plans
```

```
Store ready: team-plans
Location: /Users/you/openspec/team-plans
OpenSpec root: ready
Registry: registered

Next: run normal OpenSpec commands against this store, for example:
  openspec new change <change-id> --store team-plans
Share this store by committing and pushing it like any Git repo.
```

```bash
openspec new change add-login --store team-plans
```

```
Using OpenSpec root: team-plans (/Users/you/openspec/team-plans)
Created change 'add-login' at /Users/you/openspec/team-plans/openspec/changes/add-login/
Schema: spec-driven
Next: openspec status --change add-login --store team-plans
```

这就是整个模型。从这里开始，生命周期与你所熟悉的完全一样——`status`、`instructions`、`validate`、`archive`——每条命令都加上 `--store team-plans`，并且每个打印的提示都会为你带上该标志。`Using OpenSpec root:` 行始终告诉你命令在哪里执行。

## 故事：一个团队，一个规划仓库

一个团队将其 spec 和 change 保存在 `team-plans` 中，而不是分散在各个代码仓库中。

**第一天（负责设置的人）：**

```bash
openspec store setup team-plans --path ~/openspec/team-plans \
  --remote git@github.com:acme/team-plans.git
git -C ~/openspec/team-plans push -u origin main
```

传入 `--remote` 会将克隆 URL 记录在 store 自己的身份文件（`.openspec-store/store.yaml`）中，位于初始提交里。每个未来的克隆在诞生时就知道它来自哪里，因此健康检查和错误消息可以为尚未拥有它的队友打印完整、可粘贴的修复方法。

**每个队友（每台机器一次）：**

```bash
git clone git@github.com:acme/team-plans.git ~/openspec/team-plans
openspec store register ~/openspec/team-plans
```

从那时起，每个人按名称在同一个规划仓库中工作：

```bash
openspec status --store team-plans --change add-login
openspec show add-login --store team-plans
```

**共享工作就是 git，这是有意为之。** 你创建的 change 在你提交并推送之前只存在于你的检出中——与代码相同。计划免费获得分支、pull request 和审查，因为 store 就是一个普通的仓库。

**连接团队的代码仓库。** 规划完全外部化的代码仓库只需要一行，位于 `openspec/config.yaml` 中：

```yaml
# web-app/openspec/config.yaml
store: team-plans
```

现在在 `web-app` 内运行的每个 OpenSpec 命令都无需任何标志即可作用于 `team-plans`：

```bash
cd ~/src/web-app
openspec status --change add-login
```

```
Using OpenSpec root: team-plans (/Users/you/openspec/team-plans)
...
```

该指针是回退，绝不是覆盖：显式的 `--store` 始终优先，如果仓库发展出自己的真实规划文件夹，那些文件夹优先（并警告移除过时的指针）。

**为你机器上的每个仓库设置一个默认值。** 如果你在多个都规划到同一个 store 的代码仓库中工作，请全局设置一次，而不是为每个仓库添加 `store:` 行：

```bash
openspec config set defaultStore team-plans
```

现在，在规划根目录之外运行的任何命令——且没有 `--store` 也没有项目指针——都会解析到 `team-plans`。它位于优先级列表的底部，因此 `--store`、本地根目录和项目 `store:` 指针仍然优先。根横幅和 JSON `root` 块会报告 `source: "global_default"` 及 store id，因此你始终可以区分机器范围的默认值和仓库自己的指针。使用 `openspec config unset defaultStore` 清除它。如果该 id 未注册，命令会报错并告诉你注册它或清除过时的默认值。

## 示例：一个功能，两个组件仓库

假设 `add-checkout-promo` 同时更改 `checkout-api` 和 `checkout-web`。团队想要一个共享的产品契约，而每个代码仓库仍然需要自己的实现任务、分支和审查。

使用两层：

1. 将共享行为保留在 `team-plans` 中。
2. 将实现计划保留在每个组件仓库中，并将 store 引用为只读的上游上下文。

首先，在 store 中规划共享契约：

```bash
openspec new change add-checkout-promo --store team-plans
openspec status --change add-checkout-promo --store team-plans
```

提案和 spec 应描述组件边界处的行为——例如，服务返回的促销字段以及前端如何处理不符合条件的结账。像审查任何其他分支和 pull request 一样在 store 仓库中审查这个 change。

### 规划能看到什么上下文？

选择 store 会改变 OpenSpec 根目录；它不会发现或读取使用该 store 的每个代码仓库。Store 指令看到的是 store 中的产出物和配置的上下文。只有当那些文件夹也对 agent 或编辑器可用并且 agent 读取它们时，它们才能看到组件代码。

Workset 是同时打开规划 store 和两个代码仓库的便捷方式：

```bash
openspec workset create checkout-promo \
  --member ~/openspec/team-plans \
  --member ~/src/checkout-api \
  --member ~/src/checkout-web \
  --tool code
openspec workset open checkout-promo
```

这使文件夹在一个 IDE 工作区中可见。它不会将源代码上下文复制到 store 中、选择受影响的仓库，或授予 agent 编辑它们的权限。将持久的跨组件事实放入共享 spec 中；不要依赖规划者记住它碰巧检查过的源代码。

### 每个仓库中的实现如何开始？

当没有显式的 `--store` 或更近的 `openspec/` 根目录适用时，`store: team-plans` 指针会将命令路由到该 store。它不会按调用 `apply` 的目录来拆分一个 store 的任务列表。OpenSpec 目前不会将任务路由到仓库。

当每个组件需要独立范围的 apply/review 周期时，给它一个本地 OpenSpec 根目录并引用中央 store，而不是指向它：

```yaml
# checkout-api/openspec/config.yaml (and likewise in checkout-web)
schema: spec-driven
references:
  - team-plans
```

在共享契约被批准并在 store 的主 spec 中可用之后，为组件的部分创建一个小型本地 change：

```bash
cd ~/src/checkout-api
openspec new change implement-checkout-promo-api

cd ~/src/checkout-web
openspec new change implement-checkout-promo-ui
```

每个仓库指令中的引用索引提供 store spec 的摘要和确切的 `openspec show ... --store team-plans` 获取命令。每个本地提案都引用该共享契约，其任务只描述该组件中的工作。然后在每个仓库中分别运行 `/opsx:apply`；根解析会将产出物和实现编辑限制在该仓库范围内。服务和前端的 change 现在可以独立测试、审查、合并和归档。

如果实现必须在共享 store change 仍处于活动状态时开始，请使用 `openspec show add-checkout-promo --store team-plans` 显式获取它；引用索引列出规范的 store spec，而不是活动的 store change。在 pull request 描述中链接 store 分支和组件分支，以便审查者可以看到每个实现遵循契约的哪个版本。

## 故事：跨越团队界限的需求

一个平台团队拥有需求。产品团队在自己的仓库中、用自己的设计针对这些需求进行构建。引用描述这种关系，而不移动任何人的工作。

```
   platform-reqs (store)                 api-server (code repo)
   owned by the platform team            owned by a product team
   ┌──────────────────────────┐          ┌──────────────────────────┐
   │ openspec/specs/          │ ◀────────│ openspec/config.yaml     │
   │   payments/spec.md       │ reads    │   references:            │
   │   auth/spec.md           │          │     - platform-reqs      │
   │                          │          │ openspec/specs/          │
   │ openspec/changes/        │          │   (their own designs)    │
   │   platform work          │          │ openspec/changes/        │
   │                          │          │   (their own work)       │
   │                          │          └──────────────────────────┘
   └──────────────────────────┘
```

**产品团队在其仓库的 `openspec/config.yaml` 中声明它所依赖的内容：**

```yaml
references:
  - platform-reqs
```

引用是只读上下文。仓库保留自己的 `openspec/` 根目录；工作留在那里。变化的是：该仓库中的 `openspec instructions` 现在包含被引用 store 的 spec 索引——每个都有一行摘要和确切的获取命令（`openspec show <spec-id> --type spec --store platform-reqs`）。在 `api-server` 中工作的 agent 可以找到上游支付需求、引用它们，并在仓库自己的根目录中编写其低级设计——无需任何人到处粘贴上下文。

引用可以携带其克隆源，因此尚未拥有该 store 的队友会得到完整的修复方法，而不是死胡同：

```yaml
references:
  - { id: platform-reqs, remote: "git@github.com:acme/platform-reqs.git" }
```

**当你想要计划和代码一起打开时，创建一个 workset。** 这是个人的且显式的：每个人选择他们实际在机器上使用的文件夹。这些本地检出路径的任何内容都不会提交到共享规划仓库。

```bash
openspec workset create platform \
  --member ~/openspec/platform-reqs \
  --member ~/src/api-server \
  --member ~/src/web-app
```

## 你随时可以问的两个问题

**"我的设置健康吗？"** — `openspec doctor` 以只读方式检查当前根目录及其引用的 store，并为每个发现提供可粘贴的修复方法：

```
Doctor

Root
  Location: /Users/you/src/api-server
  OpenSpec root: ok

References
  - platform-reqs: ok (/Users/you/openspec/platform-reqs)
  - design-system: Referenced store 'design-system' is not registered on this machine.
    Fix: git clone -- git@github.com:acme/design-system.git '/Users/you/openspec/design-system' && openspec store register '/Users/you/openspec/design-system' --id design-system

```

**"我在用什么？"** — `openspec context` 从 OpenSpec 声明中组装工作集：根目录及其引用的 store。

```
Working context for api-server (/Users/you/src/api-server)

OpenSpec root
  api-server  /Users/you/src/api-server

Referenced stores
  platform-reqs  /Users/you/openspec/platform-reqs
    Fetch: openspec show <spec-id> --type spec --store platform-reqs
```

两者都支持 `--json` 供 agent 使用。`openspec context --code-workspace <path>` 还会写入一个包含整个集合的 VS Code 工作区文件——这是该命令执行的唯一写入操作。

## Worksets：重新打开你一起工作的文件夹

与上述所有内容分开：大多数人每次会话都会一起打开同样的几个文件夹——规划仓库加上两三个代码仓库。**workset** 正是这些文件夹的个人命名视图，用一条命令在你选择的工具中重新打开。

```
  workset "platform"                 openspec workset open platform
  ├── team-plans   ~/openspec/team-plans         │
  ├── api-server   ~/src/api-server              ▼
  └── web-app      ~/src/web-app       all three open in your tool
```

```bash
openspec workset create platform \
  --member ~/openspec/team-plans --member ~/src/api-server \
  --tool code
openspec workset list
```

```
platform  (opens in VS Code)
  team-plans  /Users/you/openspec/team-plans
  api-server  /Users/you/src/api-server
```

然后 `openspec workset open platform` 启动保存的工具：编辑器（VS Code、Cursor）打开一个包含所有成员的窗口并返回。第一个成员是主成员。随时用 `--tool <id>` 覆盖工具。

Worksets 有意*不是*共享状态。它们存在于你的机器上，从不提交，也不对工作做任何声明——它们只记录你喜欢一起打开的内容。移除一个 workset 永远不会触碰成员文件夹。新工具是配置，不是代码：任何通过工作区文件或按文件夹附加标志启动的东西都可以添加到全局配置的 `openers` 键下（`openspec config edit`）。

## 命令如何决定在哪里执行

每个普通命令都以相同方式解析其根目录，顺序如下：

```
1. --store <id>          you said so explicitly        → that store
2. nearest openspec/     a real planning root here     → this repo
   (walking up from cwd)
3. store: pointer        config.yaml declares a store  → that store
4. defaultStore          global config sets a machine  → that store
                         default
5. none of the above     stores registered on this     → error with a
                         machine?                        selection hint
                         no stores registered?         → the current
                                                          directory
                                                          (classic behavior)
```

`Using OpenSpec root:` 行（以及 `--json` 输出中的 `root` 块）告诉你处于哪种情况。

## 已知限制

- **Beta 形态。** 本页上的所有内容都可能在不同版本之间变化——名称、标志、文件格式、JSON 键。
- **每台机器每个 store id 一个检出。** 在同一个 id 下注册第二个检出会失败，并提示先执行 `store unregister`。
- **从不同步——这是设计使然。** OpenSpec 从不克隆、拉取或推送 store。过时的检出会显示过时的 spec，直到*你*拉取；引用从磁盘上的内容实时索引。
- **空的规划文件夹可以不存在。** 新的 store 在 Git 中可能还没有 `openspec/changes/`、`openspec/specs/` 或 `openspec/changes/archive/`。这在 beta 期间是被接受的；一旦普通命令为它们创建文件，这些文件夹就会出现。
- **指针仓库保持为指针。** 一个仅配置的仓库，其 `openspec/config.yaml` 声明了 `store: <id>`，会被视为外部化规划，而不是要注册的 store 检出。如果你有意想将该仓库转换为本地 store 根目录，请先移除 `store:` 行。
- **某些命令留在原地。** `templates` 和已弃用的名词形式（`openspec change show` 等）仅作用于当前目录——没有 `--store`。`schemas` 遵循规范的根选择优先级并接受 `--store <id>`，同时保持其成功的 JSON 数组形态不变。
- **每台机器的状态是每台机器的。** Store 注册表和 worksets 是本地设置。你机器布局的任何内容都不会提交到共享规划中。
- **Worksets 有两种启动方式。** 无法通过工作区文件或按文件夹附加标志启动的工具不能添加为 opener。
- **Agent JSON 存在已知的大小写分裂**（store 系列的键为 snake_case，workflow 系列为 camelCase）。记录在 [agent 契约](../agent-contract.md)中；统一它被推迟到带版本的发布。

## 东西放在哪里

| 什么 | 哪里 | 共享？ |
|---|---|---|
| Store 的规划 | `<store>/openspec/`（spec、change） | 是——提交并推送它 |
| Store 的身份 | `<store>/.openspec-store/store.yaml` | 是——随 store 一起提交 |
| Store 注册表 | `<data dir>/openspec/stores/registry.yaml` | 否——仅此机器 |
| Worksets | `<data dir>/openspec/worksets/` | 否——仅此机器 |

`<data dir>` 在 macOS 和 Linux 上是 `~/.local/share/openspec`（或设置时的 `$XDG_DATA_HOME/openspec`），在 Windows 上是 `%LOCALAPPDATA%\openspec`。

## 参考

本页上每个命令的确切标志和 JSON 形态：
[CLI 参考](../cli.md)（Stores、Doctor、Working context、Personal worksets）和 [agent 契约](../agent-contract.md)。
