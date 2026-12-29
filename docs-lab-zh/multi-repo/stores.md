# 存储（beta）

> 规划跨仓库的变更：一个存储，多个仓库。

OpenSpec 通常位于一个仓库内：一个 `openspec/` 文件夹，紧挨着它所规划的代码。存储把这个文件夹移到一个独立的仓库中，多个代码仓库可以共享它。

在每台机器上做一次设置后，`status`、`new change` 和 `archive` 等命令就可以从任何目录在存储中工作。

```
         team-plans  (a store: OpenSpec in its own repo)
         ├── .openspec-store/store.yaml   the store's name
         └── openspec/
             ├── specs/
             └── changes/
                   ▲
                   │ set up once on each machine,
                   │ shared by pushing and cloning like any repo
     ┌─────────────┼─────────────┐
     │             │             │
 web-app       api-server     mobile-app
(code repo)   (code repo)    (code repo)
```

你用 git 共享存储，就像共享代码一样：自己提交、推送、拉取和评审它。规范和变更像代码一样获得分支和拉取请求。

## 何时需要存储

使用存储的两个常见原因：

- **前端和后端在独立仓库中**：一个功能同时触及两者，计划需要一个单一的归属，而不是两半。

  ```
        shop-plans  (store)
        └── openspec/changes/add-discounts/    one plan for the feature
                  ▲
        ┌─────────┴─────────┐
        │                   │
    storefront             api
  (frontend repo)     (backend repo)
  ```

- **一个产品，多个客户端仓库**：Android、iOS 和 Web 从各自的仓库发布，但共享一个预期行为。规范描述行为而非实现，因此一份规范服务于三者。

  ```
          product-specs  (store)
          └── openspec/specs/checkout/spec.md    the expected behavior
                    ▲
      ┌─────────────┼─────────────┐
      │             │             │
  android-app    ios-app       web-app
  (code repo)   (code repo)   (code repo)
  ```

你可以有多个存储，不过我们建议保持数量少。

## 设置存储

一个人创建存储，然后其他人加入它。

1. **创建存储**（一个人，每个团队一次）。运行 `openspec store setup` 并回答提示：

   ```bash
   # run from anywhere; it asks what to create and where
   openspec store setup
   ```
   
   它会问三个问题：
   
   - **存储名称**：`team-plans`
   - **这个存储应放在哪里？**：预填为 `~/openspec/<name>`，按回车接受它或输入另一个路径
   - **创建这个存储？**：显示它即将创建的内容，回答 `Yes`
   
   然后它报告创建了什么：
   
   ```yaml
   Store ready: team-plans
   Location: ~/openspec/team-plans
   OpenSpec root: ready
   Registry: registered
   
   Next: run normal OpenSpec commands against this store, for example:
     openspec new change <change-id> --store team-plans
   Share this store by committing and pushing it like any Git repo.
   ```

2. **把它推送到你的 git 主机。** 先在你的主机上创建一个空的 `team-plans` 仓库。设置不会添加 git 远程，因此把存储连接到该仓库，然后推送：

   ```bash
   # connect the store to the empty repo on your git host
   cd ~/openspec/team-plans
   git remote add origin git@github.com:acme/team-plans.git

   # publish it
   git push -u origin main
   ```
   
3. **加入存储**（每位队友，每台机器一次）：
   
   ```bash
   # get the store onto your machine
   git clone git@github.com:acme/team-plans.git ~/openspec/team-plans
   
   # tell OpenSpec where it lives
   openspec store register ~/openspec/team-plans
   ```

   ```yaml
   Store registered: team-plans
   Location: /Users/you/openspec/team-plans
   OpenSpec root: ready
   Registry: registered
   ```
   
   注册告诉你的机器这个存储位于哪里。存储的名称已经提交在它内部的 `.openspec-store/store.yaml` 中。设置已经注册了创建者的副本，因此只有克隆的副本需要这一步。
   
4. **确认成功**，从任何目录：
   
   ```bash
   # any OpenSpec command reaches the store by name
   openspec status --store team-plans
   ```

   ```yaml
   Using OpenSpec root: team-plans (/Users/you/openspec/team-plans)
   No active changes. Create one with: openspec new change <name> --store team-plans
   ```
   
## 设置类型

OpenSpec 有三种设置。本页其余部分使用这些名称：

- **repo-local**：OpenSpec 在你的仓库内，没有存储。默认。
- **store-only**：你的仓库不保留自己的规范或变更。一切都在存储中。
- **store-optional**：你的项目有自己的 `openspec/` 文件夹，并在你要求时也访问一个存储。

### 默认：OpenSpec 在你的仓库内（`repo-local`）

`openspec init` 在你的代码旁边放一个 `openspec/` 文件夹，该仓库的规范和变更就位于那里。不涉及存储。这是[设置你的项目](../start/setup.md)所教的设置，大多数项目永远不需要另一种。

```
web-app  (code repo)
└── openspec/
    ├── specs/
    └── changes/
```

### OpenSpec 在你的仓库之外，位于存储中（`store-only`）

仓库不保留自己的规范或变更。它规划的一切都位于存储中，仓库配置中的一行连接两者。

当一个团队构建所有仓库并在一处规划时很常见。[上面的示例](#when-you-need-one) 都是这种形态。

```
team-plans  (store)
└── openspec/
    ├── specs/       the repo's specs live here
    └── changes/     its changes too
          ▲
          │ store: team-plans   (the connecting line)
web-app  (code repo)
└── openspec/
    └── config.yaml    nothing else
```

### OpenSpec 在你的仓库和存储中（`store-optional`）

仓库对自己的工作保持 repo-local，而存储保存共享的规范和变更。在仓库内，OpenSpec 使用你项目的 `openspec/` 文件夹，只有在你传入 `--store` 时才访问存储。

当一个仓库在存储存在之前就使用了 OpenSpec，或当一个基本独立的仓库只偶尔触及共享工作时很常见。

```
team-plans  (store)
└── openspec/          the shared specs and changes
          ▲
          │ only when you pass --store team-plans
web-app  (code repo)
└── openspec/          this repo's own
    ├── config.yaml
    ├── specs/
    └── changes/
```

仓库可以从 repo-local 开始，之后把它的规范和变更移到存储中。[把仓库的规范和变更移到存储中](#move-a-repos-specs-and-changes-into-the-store) 展示了如何做。

## 使用存储时产物创建在哪里

当你使用存储时，OpenSpec 还必须决定产物创建在哪里。这取决于你的设置：

- **store-only**（你的项目只写入存储）：每个产物都创建在存储中。下面的 `store:` 行记录了这一点。
- **store-optional**（你的项目有自己的 `openspec/` 文件夹，也使用存储）：产物创建在你的项目中，除非你在请求中指定存储或为该变更传入 `--store`。你的智能体随后会在工作流的其余部分携带该标志。

OpenSpec 把产物写到两个位置之一：你项目的 `openspec/` 文件夹，或存储的。它按此顺序选择，第一个适用的选项胜出：

1. **命令上的 `--store <id>`。** 选择指定的存储。OpenSpec 使用该存储的当前检出目录，然后（如果需要）使用项目的[专用检出目录](#using-stores-with-git-worktrees)，否则使用已注册的检出目录。如果所需的专用检出目录不可用，命令会失败。
2. **你项目的 `openspec/` 文件夹。** 如果你的项目有自己的 `specs/` 或 `changes/` 文件夹，OpenSpec 使用它们。
3. **你项目中的 `store:` 行。** store-only 项目记录其存储的方式。
4. **你机器上的 `defaultStore`。** 以上都不适用时的回退。

如果这些都不适用且你已注册存储，命令会失败并列出它们。当一个存储的 id 与你的仓库在其 `origin` 远程中的名称匹配时，错误会指出该存储以及选择它的 `store:` 行。OpenSpec 从不自行按名称选择存储，因为不同组织中的仓库可能共享一个名称。

当 OpenSpec 选择一个存储时，它会在命令输出之前打印 `Using OpenSpec root: ...`。

### `store:` 行（store-only 项目）

在你项目的 `openspec/config.yaml` 中声明存储：

```yaml
# web-app/openspec/config.yaml
store: team-plans
```

你或你的智能体在项目内运行的一切现在都使用该存储，无需输入标志：

```bash
# inside web-app, connected
openspec status
```

```yaml
Using OpenSpec root: team-plans (/Users/you/openspec/team-plans)
No active changes. Create one with: openspec new change <name> --store team-plans
```

- **没有该行**：在 store-only 项目中运行普通命令，OpenSpec 会停止并报错，列出你已注册的存储。
- **提交它**：克隆你项目的队友也会获得存储设置。使用默认的共享检出目录时，他们需要在机器上注册该存储（[设置存储的第 3 步](#set-up-a-store)）。对于单独的检出目录，见[在 Git worktree 中使用存储](#using-stores-with-git-worktrees)。
- **与真实文件夹并存**：如果你的项目也有 `specs/` 或 `changes/` 文件夹，OpenSpec 会使用它们并忽略该行，同时给出警告。

### 在 store-only 仓库中安装集成

从代码仓库的根目录运行 init，以安装 AI 工具集成文件，而不把规划移回该仓库：

```bash
# inside web-app, at the repository root
openspec init --scope project --tools claude
```

- **集成文件**：写在代码仓库中。没有 `--scope project`，新设置会把技能放到你的机器上，仓库什么也得不到。
- **`openspec/config.yaml`**：逐字节保留，包括 `store:` 行。
- **`openspec/specs/` 和 `openspec/changes/`**：不会在代码仓库中创建。

OpenSpec 拒绝从代码仓库的子目录运行此命令。请从仓库根目录运行。

OpenSpec 在这里也拒绝 `--language`，因为语言属于外部存储的配置。请在存储根目录运行 init 或直接编辑该配置。

### 在 Git worktree 中使用存储

默认情况下，store-only 项目的 Git worktree 使用存储的同一个检出目录。两个智能体在 `web-app` 中分别处理 `feat/auth` 和 `feat/billing` 时，可能都在 `team-plans` 的 `main` 上编辑规范和变更。

**共享存储检出目录（默认）**

```
web-app worktrees                Store checkout

Session A (feat/auth)    ──┐
                           ├── team-plans (main)
Session B (feat/billing) ──┘
```

使用专用检出目录时，每个 worktree 可以使用自己的存储检出目录。你的智能体可以在两个仓库中处理不同的分支。

**专用存储检出目录**

```
web-app worktrees                Store checkouts

Session A (feat/auth)    ───── team-plans (feat/auth)

Session B (feat/billing) ───── team-plans (feat/billing)
```

存储分支不必与代码分支匹配。你或你的智能体选择使用哪些分支。

#### 启用专用检出目录

你项目 `openspec/config.yaml` 中的 `checkout` 设置有两个可能的值：

| 值 | 使用存储的哪个检出目录？ |
| --- | --- |
| `shared`（默认） | 在你机器上注册的检出目录。 |
| `dedicated` | 为此 worktree 或克隆设置的检出目录。 |

省略 `checkout` 或使用 `store: team-plans` 会保持共享检出目录。

要使用专用检出目录，请先[升级 OpenSpec 并刷新你的智能体技能](../start/installation.md#updating)。运行 `openspec update` 刷新技能。较早的 CLI 版本不支持 `store:` 的映射形式。

然后在你的代码仓库中设置并提交以下内容：

```yaml
# web-app/openspec/config.yaml
store:
  id: team-plans
  checkout: dedicated
```

继续像往常一样让智能体提案、应用和归档变更。第一次在 worktree 或克隆中使用 OpenSpec 时，你的智能体会设置一个存储检出目录。OpenSpec 会为该项目目录记住该检出目录，因此同一目录中的新会话会复用它。

如果设置失败或之前绑定的检出目录丢失，你的智能体会报告问题。OpenSpec 不会回退到共享检出目录。

#### 使用专用检出目录工作

你和你的智能体仍然在存储仓库中提交、拉取、推送和合并变更。OpenSpec 不会同步仓库或清理检出目录。

**移除 worktree 之前：** 让智能体检查其存储检出目录中是否有未提交或未推送的变更并保留它们。如果存储检出目录位于 worktree 内，移除 worktree 可能也会删除它。

如果你想手动选择或更改检出目录，见 [`openspec store bind`](../reference/cli.md#openspec-store-bind) 和 [`openspec store unbind`](../reference/cli.md#openspec-store-unbind)。

### 你机器上的 `defaultStore`

如果你工作的每个项目都使用同一个存储，设置一次即可。当 OpenSpec 找不到标志、本地 `openspec/` 文件夹和 `store:` 行时，会回退到它：

```bash
# use team-plans whenever nothing else names a store
openspec config set defaultStore team-plans

# undo it
openspec config unset defaultStore
```

**保持本地的命令。** `init`、`update`、`templates`、`schemas` 以及 `openspec schema` 子命令只作用于当前目录，不接受 `--store`。

## 把仓库的规范和变更移到存储中

要把仓库从 repo-local 变为 store-only：

1. 把仓库 `openspec/specs/` 和 `openspec/changes/` 中的所有内容移到存储中的相同文件夹。
2. 删除现在为空的文件夹，使仓库的 `openspec/` 文件夹只保留 `config.yaml`。
3. 把 `store:` 行添加到该 `config.yaml`。

仓库内的 `openspec status` 现在以 `Using OpenSpec root: team-plans` 开头。

## 在存储中工作

工作流不会改变，对你和你的智能体都是如此。Propose、apply 和 archive 照常运行。唯一的区别是产物创建在哪里，[上面一节](#where-artifacts-get-created-when-using-stores) 涵盖了这一点。

从 store-only 仓库内创建变更，它会落在存储中：

```bash
# inside web-app; the store: line routes this to team-plans
openspec new change add-login
```

```yaml
Using OpenSpec root: team-plans (/Users/you/openspec/team-plans)
Created change 'add-login' at /Users/you/openspec/team-plans/openspec/changes/add-login/
Schema: spec-driven
Next: openspec status --change add-login --store team-plans
```

- **它去了哪里**：进入存储仓库，而不是你的代码旁边。
- **共享它**：在你提交并推送存储仓库之前，该变更只存在于你的检出目录中。队友拉取后才会看到它。工作流写入的每个产物也是如此。
- **文档中的路径**：凡是文档展示 `openspec/` 路径的地方，在存储设置中该文件夹就是存储的。

当产物创建在你意想不到的地方时，`openspec doctor` 会检查你的设置而不改变任何东西，并为每个发现打印修复方法：

```bash
# check the current root and its stores
openspec doctor
```

```yaml
Doctor

Root
  Location: /Users/you/openspec/team-plans
  OpenSpec root: ok
  Store: team-plans (metadata ok)

References
  (none declared)
```

`openspec context` 列出你当前目录使用的根目录和存储，当你想要同样的画面而不做检查时。

要在一个编辑器窗口中打开存储和一个仓库，让智能体可以读取两者，见[工作集（beta）](worksets.md)。

## 从另一个存储读取规范

你的仓库可以保留自己的 `openspec/` 文件夹，同时仍让智能体读取另一个存储的规范。在仓库的 `openspec/config.yaml` 中的 `references:` 下声明该存储：

```yaml
# api-server/openspec/config.yaml
references:
  - team-plans
```

引用是只读的。你的工作留在你的仓库中，引用只改变告诉智能体的内容。OpenSpec 从已注册的检出目录读取被引用的存储，即使你的项目使用专用检出目录。

当工作流创建产物时，其指令会获得被引用存储的规范索引，每个都有一行摘要和获取它的确切命令：

```xml
<referenced_stores>
<!-- Read-only upstream context. Fetch what you need; cite what you use. -->
Store team-plans (/Users/you/openspec/team-plans):
  - payments: Rules for charging and refunding customers.
  Fetch: openspec show <spec-id> --type spec --store team-plans
</referenced_stores>
```

引用还可以携带存储的克隆 URL，用于尚未拥有该存储的机器：

```yaml
references:
  - team-plans
  - { id: design-system, remote: "git@github.com:acme/design-system.git" }
```

声明了 URL 后，`openspec doctor` 会把缺失的存储变成可粘贴的修复：

```yaml
# output wrapped to fit
References
  - team-plans: ok (/Users/you/openspec/team-plans)
  - design-system: Referenced store 'design-system' is not registered on this machine.
    Fix: git clone -- git@github.com:acme/design-system.git '/Users/you/openspec/design-system' &&
         openspec store register '/Users/you/openspec/design-system' --id design-system
```

## Beta 限制

- **形态可能改变**：命令名称、标志和文件格式可能在发布版本之间改变。升级后请重新阅读本页。
- **按设计不同步**：OpenSpec CLI 不会克隆、拉取或推送你的存储。过时的检出目录会显示过时的规范，直到你拉取，引用从磁盘上的内容读取。
- **每个存储名称一个已注册检出目录**：在已注册的名称下注册第二个文件夹会失败，并提示先运行 `openspec store unregister`。专用检出目录不需要注册。
