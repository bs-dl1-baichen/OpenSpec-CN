# 升级到 2.1

> OpenSpec 2.1 支持为编码智能体全局安装技能。有哪些变化，以及该如何应对。

**简而言之：** OpenSpec 现在可以全局安装它的技能，因此你机器上的每个项目都使用同一套技能。升级时，更新 CLI 并在每个仓库中运行 `openspec update`。它会问一个问题，在你回答之前不会有任何变化。

## 有哪些变化

随着越来越多团队采用 Vercel 的 `skills` 安装器，它正成为跨编码工具安装技能的常见方式。OpenSpec 也在采用它，这样我们就能少花时间维护安装器代码，多花时间改进技能本身。

迁移到 Vercel 的安装器让 OpenSpec 原生支持**全局技能安装**。你的编码智能体可以跨项目使用同一套 OpenSpec 技能。

## 你会看到什么

下次你在一个拥有自己 OpenSpec 技能的仓库中运行 `openspec update` 时，会看到这个选择：

```text
Where should OpenSpec keep this project’s skills?

❯ Keep in this project   Keep the skills in this repo.
  Switch to global       Install the skills globally, for every project on this machine.
```

在你做出选择之前不会有任何变化。在 CI 中或由智能体运行时不会提问：update 会在技能当前所在的位置刷新它们。

## 保留在此项目中

按回车。技能留在你的仓库中。

1. 提交 `openspec/config.yaml`。它记录你的选择，这样队友就不会被询问。

如果 GitHub 托管的 Copilot 智能体从仓库读取技能，请选择这一项。之后可以用 `openspec init --scope global` 切换。

## 切换到全局

我们推荐大多数团队这样做。技能会全局安装到你的机器上，仓库中的副本会被删除。

1. 提交被删除的文件。
2. 每位队友拉取后运行 `openspec update`，并在它提议在其机器上设置技能时回答 **Yes**。

在脚本中，用 `openspec init --tools <ids>` 代替第 2 步。在切换仓库之前先升级所有人的 CLI：较早的版本只认识项目级技能。

## 如果你的仓库由脚本设置

在 2.0 中，在新仓库里运行 `openspec init --tools claude` 会把技能写入该仓库。现在它会全局安装。要保留在项目仓库中，请加上 `--scope project`：

```bash
openspec init --scope project --tools claude
```

## 更新之前

- **编辑过内置技能？** update 会替换内置技能文件夹。请先保存你的修改，以及你在其中添加的任何文件。`openspec update --dry-run` 会显示将发生哪些变化。
- **已经运行过 `npx skills add`？** 保留该安装并运行 `openspec update`。

从 1.x 过来？[升级到 2.0](upgrade-to-2.md) 涵盖了其余内容。
