# 故障排除

针对具体问题的具体修复。每个条目都说明一个症状，用一句话解释可能的原因，并给出修复方法。如果你在这里没有看到你的问题，[FAQ](faq.md) 可能有帮助，而 [Discord](https://discord.gg/YctCnvvshC) 肯定会有帮助。

## 安装与设置

### `openspec: command not found`

CLI 未安装，或者你的 shell 找不到它。全局安装并检查：

```bash
npm install -g @fission-ai/openspec@latest
openspec --version
```

如果已安装但仍找不到，你的全局 npm bin 目录可能不在 `PATH` 中。运行 `npm prefix -g` 查看全局包所在位置：在 macOS 和 Linux 上，二进制文件位于该目录的 `bin/` 中，在 Windows 上则直接位于该目录中。确保该路径在 `PATH` 中。（`npm bin -g` 已在 npm 9 中移除。）

如果你使用了 [AI 辅助安装](installation.md#使用你的-ai-助手安装)，这是预期的交接点：该 prompt 会告诉你的助手向你展示 `PATH` 更改，而不是自行编辑你的 shell 启动文件。

### "Requires Node.js 22.20.0 or higher"

OpenSpec 运行在 Node 22.20.0+ 上（Node 20 已于 2026 年 4 月停止支持，不再受支持）。检查你的版本，必要时升级：

```bash
node --version
```

如果你使用 bun 安装 OpenSpec，请注意 OpenSpec 仍然*运行*在 Node 上，因此无论怎样你都需要在 `PATH` 中有 Node 22.20.0+。见[安装](installation.md)。

如果你无法升级 Node，请安装[独立二进制文件](installation.md)，它无需 Node 即可运行。Homebrew 是另一个选择：它仍然在 Node 上运行 OpenSpec，但会作为依赖为你安装和管理当前的 Node.js。

### `openspec init` 没有配置我的 AI 工具

Init 会询问要设置哪些工具。如果你跳过了你的工具或想添加另一个，只需再次运行它，或使用非交互式形式：

```bash
openspec init --tools claude,cursor
```

完整的工具 ID 列表见[支持的工具](supported-tools.md)。使用 `--tools all` 配置所有工具，使用 `--tools none` 跳过工具设置。

## 命令不显示

如果 `/opsx:propose`（或你的工具的等效命令）没有出现或不起作用，请按此列表逐项排查。它们按检查速度从快到慢排列。

1. **你可能在错误的地方。** 斜杠命令在你的 AI 助手的聊天中输入，而不是终端。如果你在 shell 中输入了 `/opsx:propose`，那就是问题所在。见[命令如何工作](how-commands-work.md)。

2. **重新生成文件。** 在项目根目录下：

   ```bash
   openspec update
   ```

   这会为你配置的每个工具重写 skill 和命令文件。

   指令文件来自*已安装*的 CLI，因此过时的 CLI 会报告一切已是最新，却从不写入更新的工作流。`openspec update` 现在会检查这一点并主动提出升级——如果你看到该提议，请接受它。

3. **重启你的助手。** 大多数工具在启动时扫描 skills 和命令。新窗口通常就能解决。

4. **确认文件存在。** 对于 Claude Code，检查 `.claude/skills/` 是否包含 `openspec-*` 文件夹。其他工具使用各自的目录，全部列在[支持的工具](supported-tools.md)中。

5. **检查你是否初始化了此项目。** Skills 是按项目写入的。如果你克隆了仓库或切换了文件夹，请在那里运行 `openspec init`（或 `openspec update`）。

6. **确认你的工具支持命令文件。** Codex、CodeArts、ForgeCode、Hermes、Kimi Code、Mistral Vibe、Zed Agent 以及共享的 `.agents` 目标不会获得生成的 `opsx-*` 命令文件；它们使用基于 skill 的调用，因此 `/opsx` 永远不会为它们自动补全。在 Codex 中输入 `$openspec-propose`，在 Kimi Code 中输入 `/skill:openspec-propose`，其余工具中输入 `/openspec-propose`。共享的 `.agents` 目标与厂商无关，因此 `/openspec-propose` 是常见形式而非保证形式——如果你的助手不响应它，请查阅其自己的文档了解如何调用 skill。Amazon Q 确实会获得命令文件，但会将其加载到 prompt 库而不是斜杠菜单中——在那里输入 `@opsx-propose`，而不是 `/opsx`。每个工具的形式都列在[如何调用](supported-tools.md#如何调用)中。

## 处理 change

### "Change not found"

命令无法判断你指的是哪个 change。明确命名它，或检查存在哪些：

```bash
openspec list                    # see active changes
/opsx:apply add-dark-mode        # name the change in chat
```

同时确认你在正确的项目目录中。

### "No artifacts ready"

每个产出物要么已经创建，要么被阻塞等待依赖。查看是什么在阻塞：

```bash
openspec status --change <name>
```

然后先创建缺失的依赖。记住顺序：proposal 启用 specs 和 design；specs 和 design 一起启用 tasks。

### `openspec validate` 报告警告或错误

校验会检查你的 spec 和 change 是否存在结构问题。阅读消息：它会指出文件和问题。

```bash
openspec validate <name>           # validate one item
openspec validate --all            # validate everything
openspec validate --all --strict   # stricter checks, good for CI
openspec validate --archived       # fail if archived changes have unchecked tasks
```

常见原因是缺少必需的部分（例如没有 scenario 的 spec）或格式错误的 delta 标题。修复文件并重新运行。[CLI 参考](cli.md#openspec-validate)记录了输出格式。

有一条消息值得单独说明：

```text
MODIFIED "<requirement>" omits scenario(s) the current spec still has: "<scenario>"
```

`MODIFIED` requirement 会替换整个 requirement 块，因此它必须包含变更后仍然存在的每个 scenario，而不仅仅是你编辑过的那些。将指定的 scenario 从 `openspec/specs/<capability-path>/spec.md` 复制回 delta，并保留路径中的任何领域目录。这通常出现在较旧的 change 上，因为别人的 change 向同一个 requirement 添加了 scenario——无论哪种情况归档都会拒绝该 change，而校验现在会在你实现之前就指出这一点。

### AI 创建了不完整或错误的产出物

AI 没有足够的上下文。几个手段会有帮助：

- 在 `openspec/config.yaml` 中添加项目上下文，以便你的技术栈和约定被注入到每个请求中。见[自定义](customization.md#项目配置)。
- 添加按产出物的 `rules:`，用于仅适用于（比如）spec 的指引。
- 在提出提案时提供更详细的描述。
- 使用扩展的 `/opsx:continue` 一次创建一个产出物并逐个审查，而不是让 `/opsx:ff` 一次性全部完成。

### 归档无法完成，或警告任务未完成

归档不会因未完成的任务而*阻塞*，但会警告你，因为归档通常意味着工作已完成。如果任务是有意保留的（你在提交一个部分 change），继续即可。否则先完成任务。如果你尚未同步，归档还会主动提出将你的 delta spec 同步到主 spec；除非你有理由不这样做，否则回答是。

### "User force closed the prompt with 0 null"

某个地方运行了 `openspec archive`，但那里没有任何东西能回答问题——AI agent 从工具中调用它、CI 任务，或任何 stdin 已关闭的 shell。归档最多会询问三次确认，而无法回答的确认过去会以那条原始消息失败。

传入 `--yes` 来预先回答它们：

```bash
openspec archive <change-name> --yes
```

保留你原本传入的任何标志——`--skip-specs` 和 `--no-validate` 会改变归档的行为，因此仅重新运行 `--yes` 并不是同一条命令。当前版本会为你命名该标志并打印一行可粘贴的 `Fix:`。如果你本意是从列表中选择，请显式传入 change 名称：选择器也需要一个答案。

如果你改为运行归档并将其输出重定向到文件或被工具捕获，并且*确实*通过管道传入了答案（`printf 'y\n' | openspec archive …`），旧版本在绘制 prompt 时会将终端转义码写入该捕获内容——在某些环境中足以使文件严重膨胀。当前版本在 stdout 不是终端时会将确认 prompt 作为纯文本读取，而无参数的 `openspec archive`（否则会绘制交互式 change 选择器）会要求你预先传入 change 名称，而不是将菜单渲染到捕获内容中。无论哪种方式，重定向和 agent 运行都能保持干净；传入 `--yes`（带 change 名称）会完全跳过 prompt。

## 配置

### 我的 `config.yaml` 没有生效

三个常见嫌疑：

1. **文件名错误。** 必须是 `openspec/config.yaml`，而不是 `.yml`。
2. **无效的 YAML。** 用任何 YAML 校验器运行它；CLI 也会报告带行号的语法错误。
3. **你以为需要重启。** 不需要。配置更改立即生效。

### "Unknown artifact ID in rules: X"

`rules:` 下的某个键与你的 schema 中的任何产出物都不匹配。对于默认的 `spec-driven` schema，有效的 ID 是 `proposal`、`specs`、`design`、`tasks`。要查看任何 schema 的 ID：

```bash
openspec schemas --json
```

### "Context too large"

`context:` 字段上限为 50KB，这是有意为之，因为它会被注入到每个请求中。请总结它，或链接到更长的文档而不是粘贴它们。精简的上下文也能产生更好、更快的结果。

### "Schema not found"

你引用的 schema 名称不存在。列出可用的并检查拼写：

```bash
openspec schemas                    # list available schemas
openspec schema which <name>        # see where a schema resolves from
openspec schema init <name>         # create a custom one
```

见[自定义](customization.md#自定义-schema)。

## 从旧版工作流迁移

### "Legacy files detected in non-interactive mode"

你在 CI 或非交互式 shell 中，OpenSpec 发现了需要清理的旧文件但无法提示你。自动批准：

```bash
openspec init --force
```

对于 Codex，OpenSpec 可能会在 `$CODEX_HOME/prompts` 或 `~/.codex/prompts` 中检测到旧的受管理 prompt 文件。该清理仅限于 OpenSpec 允许列表中的旧版 Codex prompt 文件名，非交互式 `openspec init` 只移除那些存在替代 `.agents/skills/openspec-*` skills 的文件。非交互式 `openspec update` 不会触碰任何旧版清理，除非你传入 `--force`。

### 迁移后命令没有出现

重启你的 IDE。Skills 在启动时被检测。如果它们仍未出现，运行 `openspec update` 并检查[支持的工具](supported-tools.md)中的文件位置。

### 我的旧 `project.md` 没有被迁移

这是有意为之。OpenSpec 从不自动删除 `project.md`，因为它可能包含你编写的上下文。将有用的部分移到 `config.yaml` 的 `context:` 部分，然后自己删除它。[迁移指南](migration-guide.md#将-projectmd-迁移到-configyaml)详细介绍了这一点，包括一个你可以交给 AI 来执行提炼的 prompt。

## 仍然卡住？

- **Discord：** [discord.gg/YctCnvvshC](https://discord.gg/YctCnvvshC)
- **GitHub Issues：** [github.com/Fission-AI/OpenSpec/issues](https://github.com/Fission-AI/OpenSpec/issues)
- **从你的终端：** `openspec feedback "what went wrong"` 会为你打开一个 issue。

当你报告问题时，请包含你的 OpenSpec 版本（`openspec --version`）、Node 版本（`node --version`）、你的 AI 工具，以及确切的命令和输出。这会让帮助快得多。
