# 跨仓库使用预设

> 在多个仓库中运行同一套 OpenSpec 配置：预设集合里放什么、如何推广，以及之后如何修改。

预设集合是一个 git 仓库，存放你团队的预设。每个代码仓库链接它使用的预设，并固定在你选择的某个提交上。

[预设](../customize/presets.md) 页面介绍如何创建和链接预设。本页讨论围绕它的决策。

## 选择预设、存储，还是两者都用

| 你想要 | 使用 |
| --- | --- |
| 每个仓库以相同方式规划变更 | 预设集合 |
| 为跨多个仓库的功能制定一份计划 | [存储](../multi-repo/stores.md) |
| 两者都要 | 链接了预设的存储 |

你可以在存储的 `openspec/config.yaml` 中为它添加预设。指向该存储的仓库无法在自己的 `config.yaml` 中链接预设。

## 决定预设里放什么

变更先获得预设的设置，再获得仓库自己的设置。按如下方式划分：

- **放在预设中**：每个仓库都遵循的模式、规则、操作指导和生命周期动作。
- **放在各仓库的 `openspec/config.yaml` 中**：描述该仓库的 `context`，以及只有该仓库需要的规则。

给预设的生命周期动作起一个仓库不会选用的名字，例如 `acme-run-tests`。如果预设和仓库使用了相同的名字，你的智能体会停下来并告诉你。

[将预设与项目设置合并](../customize/presets.md#combine-a-preset-with-your-projects-settings) 列出了各项设置如何合并。

## 为每种工作方式编写一个预设

一个变更使用一个预设。如果你的团队规划功能和修复的方式不同，就各写一个预设并同时链接：

```yaml
presets:
  - repo: https://github.com/acme/openspec-presets
    sha: 3f9c2e1a7b5d4c0e9f8a1b2c3d4e5f6a7b8c9d0e
    use: [strict-tdd, lightweight-tdd]
```

把大多数变更使用的预设放在第一位。新变更默认使用它，除非你[指定另一个](../customize/presets.md#choose-a-preset-for-a-change)。

把预设都放在同一个预设集合中。这样每个仓库只需跟踪一个提交即可覆盖全部预设。

要链接你后来添加到预设集合中的预设，请先在仓库中运行 `openspec preset update`，然后运行 `openspec preset add`。

## 推广到仓库

**1. 更新 OpenSpec。** 在该仓库中工作的每个人以及它的 CI 都必须更新。旧版本会忽略该链接且不给出警告。

**2. 授予访问权限。** 如果预设集合是私有的，每位开发者都需要用自己的 Git 凭据获得读取权限。CI 也需要，例如通过部署密钥。

**3. 从克隆中试用。** 从你机器上的文件夹链接预设，然后创建一个变更：

```bash
openspec preset add strict-tdd ../openspec-presets
openspec new change try-preset
```

输出中会有一行 `Preset:`，指明所用的预设。

**4. 链接仓库。** 用预设集合的 URL 再次运行该命令，并提交 `openspec/config.yaml`：

```bash
openspec preset add strict-tdd https://github.com/acme/openspec-presets
```

已经在进行中的变更保持不变。只有新变更使用该预设。

## 修改预设

仓库会一直保留它链接时固定的提交，直到有人更新它。对预设的修改通过各仓库自己的拉取请求到达每个仓库。

**1. 修改预设集合。** 像评审代码一样评审该拉取请求。智能体会遵循预设的指令，并无需询问地运行其 `auto` 生命周期动作。

**2. 更新每个仓库。** 在仓库中运行以下命令，并提交 `openspec/config.yaml`：

```bash
openspec preset update
```

它会打印预设中发生了哪些变化。把这些内容放进拉取请求。

**3. 合并。** 该仓库中正在进行的变更从此使用新版本。

不要重命名或删除已被仓库链接的预设。`openspec preset update` 会在这些仓库中停止，并保持 `openspec/config.yaml` 不变。
