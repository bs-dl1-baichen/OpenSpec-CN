# 安装

> 在你的机器上安装 `openspec` CLI、更新它并卸载它。


## 安装

在 macOS 或 Linux 上，在终端中：

```bash
curl -fsSL https://openspec.dev/cli/install.sh | sh
```

在 Windows 上，在 PowerShell 中：

```powershell
irm https://openspec.dev/cli/install.ps1 | iex
```

如果安装器打印了一行 `export PATH=...`，请运行它。然后[检查是否成功](#check-it-worked)。

## 用 AI 助手安装

把以下内容粘贴到你的 AI 聊天中：

```text
Fetch https://raw.githubusercontent.com/Fission-AI/OpenSpec/main/install.md and follow it.
```

或者，在终端中把它管道给 CLI 智能体（以 Claude Code 为例）：

```bash
curl -fsSL https://raw.githubusercontent.com/Fission-AI/OpenSpec/main/install.md | claude
```

这会获取[仓库根目录的 install.md](https://github.com/Fission-AI/OpenSpec/blob/main/install.md)，一份为任何能运行 shell 命令的智能体编写的提示（少数 IDE 集成做不到）。预期你的助手会：

1. 如果 CLI 已在你的机器上，跳过安装，并提议按它当初安装的方式更新。如果那是 npm 或 Homebrew，提一次 `openspec install` 会切换到独立安装，但不强推。否则，向你展示上面的安装命令，并在运行前等待你确认。
2. 仅在你要求或安装器失败时才改用 npm，并且如果你的 Node 早于 22.20.0 就停止。
3. 验证 `openspec` 在你的 PATH 上。
4. 说出它认为你指的文件夹，建议你正在对话的 AI 工具，并询问你还使用哪些其他工具，然后在那里运行 `openspec init`（[项目设置](setup.md)步骤）。
5. 报告 init 创建了什么，以及在你的工具中调用 OpenSpec 的确切写法。

它会在任何需要特权的操作之前停止，且从不编辑你的 shell 启动文件。上面的[安装命令](#install)和下面的[包管理器](#package-managers)是事实来源，该提示会为你运行它们。

这种安装方式是新推出的，结果可能因所用模型而异。只有在你愿意纠正 AI 的错误时才使用。否则我们建议遵循下面的标准方法。

## 包管理器

这些把 OpenSpec 作为 Node.js 包安装，因此需要 Node.js 22.20.0 或更新版本（Homebrew 和 Nix 自带）。在终端中：

```bash
node --version
```

如果打印 `v22.20.0` 或更高，用 npm 安装：

```npm
npm install -g @fission-ai/openspec@latest
```

如果不是，从 [nodejs.org](https://nodejs.org) 或通过你的版本管理器（nvm、fnm、asdf、volta）安装更新的 Node，或改用[独立安装](#install)。

### Homebrew

Homebrew 在 macOS 或 Linux 上安装 OpenSpec 及其 Node.js 依赖。在终端中：

```bash
brew install openspec
```

该 formula 发布在 [homebrew-core](https://formulae.brew.sh/formula/openspec)，因此你不需要添加 tap。

### Yarn

`yarn global add` 仅适用于 Yarn Classic（1.x）。现代 Yarn 移除了全局安装，因此请改用 npm、pnpm 或 bun。全局 CLI 不必与你的项目使用同一个包管理器。

### Bun

Bun 会安装 OpenSpec 但不会运行它，因此你仍然需要在机器上有 Node（见[包管理器](#package-managers)）。没有它，每条命令都会失败并报 `env: node: No such file or directory`。Bun 对[每个 Node CLI](https://bun.com/docs/pm/bunx#shebangs) 都是这样处理的。

### Deno

Deno 从 npm 安装 CLI，并需要显式的权限标志。在终端中：

```bash
deno install --global \
  --allow-read --allow-write --allow-env --allow-sys=cpus,homedir --allow-net=edge.openspec.dev \
  npm:@fission-ai/openspec@latest
```

有些命令会启动另一个程序：[`openspec config edit`](../reference/cli.md) 会打开你的编辑器。Deno 每次运行都会用权限提示打断它们。要停止询问，请在安装命令中添加限定范围的 `--allow-run=<program>`。

> [!NOTE]
> 如果 Deno 无法解析 `@latest`，请改为固定一个版本范围：`npm:@fission-ai/openspec@^1.7.0`。

### Nix

OpenSpec 仓库附带一个 Nix flake。把它添加到你的 profile。在终端中：

```bash
nix profile add github:Fission-AI/OpenSpec
```

如果 `add` 不可用，请改用 `nix profile install github:Fission-AI/OpenSpec`。

或者先运行一次性命令，而不安装：

```bash
nix run github:Fission-AI/OpenSpec -- --version
```

这不会在 PATH 上留下任何东西，因此之后没有安装需要检查。

要把 OpenSpec 放进项目的 dev shell，请把该 flake 添加为输入并使用其默认包；[flake.nix](https://github.com/Fission-AI/OpenSpec/blob/main/flake.nix) 列出了输出。

Nix 包在标准位置（`share/bash-completion/completions`、`share/fish/vendor_completions.d`、`share/zsh/site-functions`）附带 Bash、Fish 和 Zsh 补全脚本，因此它们随包加载，无需运行 `openspec completion install`。

## 检查是否成功

无论你使用哪种方法，在终端中：

```bash
openspec --version
```

如果打印出版本号，CLI 就在你的 PATH 上。它每台机器安装一次。

接下来，[设置你的项目](setup.md)。如果你的助手已经运行了 init，该页面展示了它写了什么以及如何调整。

## 安装选项

要选择版本或文件夹，在 `sh` 之前设置变量：

```bash
curl -fsSL https://openspec.dev/cli/install.sh | OPENSPEC_VERSION=v1.15.0 sh
```

- **`OPENSPEC_VERSION`**：要安装的发布版本，例如 `v1.15.0`。默认是最新发布版本。
- **`OPENSPEC_INSTALL_DIR`**：安装到的文件夹。默认是 `~/.local/bin`（Windows：`%LOCALAPPDATA%\Programs\openspec`）。

在 Windows 上，先设置变量：

```powershell
$env:OPENSPEC_VERSION = 'v1.15.0'
irm https://openspec.dev/cli/install.ps1 | iex
```

在 Alpine Linux 上，安装前运行 `apk add libstdc++ libgcc`。

### 手动下载

每个发布版本为每种计算机提供一个文件：

| 计算机 | 文件 |
|---|---|
| Mac，Apple silicon | `openspec-darwin-arm64.tar.gz` |
| Mac，Intel | `openspec-darwin-x64.tar.gz` |
| Linux，arm64 | `openspec-linux-arm64.tar.gz` |
| Linux，x64 | `openspec-linux-x64.tar.gz` |
| Alpine，arm64 | `openspec-linux-arm64-musl.tar.gz` |
| Alpine，x64 | `openspec-linux-x64-musl.tar.gz` |
| Windows，arm64 | `openspec-windows-arm64.zip` |
| Windows，x64 | `openspec-windows-x64.zip` |

1. 从[最新发布版本](https://github.com/Fission-AI/OpenSpec/releases/latest)**下载**你的文件。文件在发布版本发布几分钟后附加。如果你的文件尚未列出，请等待并重新加载，或从上一个发布版本获取。
2. **解包**它。在终端中：`tar -xzf openspec-darwin-arm64.tar.gz`。在 Windows 上，右键单击 `.zip` 并选择"全部解压缩"。
3. **在 macOS 上**，在你解包到的文件夹中运行 `xattr -d com.apple.quarantine openspec`。macOS 会阻止在浏览器中下载的文件，直到你这样做。
4. 把 `openspec` **移动**到 PATH 上的文件夹，例如 `~/.local/bin`。在 Windows 上，把 `openspec.exe` 移到用户 PATH 上的文件夹，例如 `%LOCALAPPDATA%\Programs\openspec`。

### 验证下载

要检查文件是否由 OpenSpec 发布工作流构建，请使用 [GitHub CLI](https://cli.github.com) 运行：

```bash
gh attestation verify openspec-darwin-arm64.tar.gz --repo Fission-AI/OpenSpec
```

如果工作流没有构建该文件，它会失败。安装命令已经根据发布版本的 `SHA256SUMS` 检查每次下载，因此这一步是可选的。

## 从 npm 切换到独立安装

切换是可选的；npm 继续可用。你的设置和项目会保留；只有程序改变。

**1. 安装独立副本。** 在终端中：

```bash
openspec install
```

它安装独立的 `openspec` 并打印移除你的 npm 或 Homebrew 副本的命令。

**2. 移除旧副本。** 它通常在你的 PATH 中排在前面，因此在它消失之前会继续运行。运行第 1 步打印的命令，例如：

```npm
npm uninstall -g @fission-ai/openspec
```

**3. 检查运行的是哪个副本。** 打开一个新终端：

```bash
openspec version
```

它应打印 `OpenSpec <version> (standalone)`。如果它显示的是某个包管理器，说明 PATH 上还有另一个副本：`which -a openspec`（Windows：`where.exe openspec`）列出每个副本，请移除其他的。

没有项目需要重新初始化。要切换回去，删除该文件并再次运行 npm 安装。

## 更新

在终端中：

```bash
openspec update
```

[`openspec update`](../reference/cli.md#openspec-update) 检查是否有更新的 CLI 版本，并可以为你安装。它还会刷新你的技能，技能不会自动更新。

- **全局技能：** 在项目之外运行一次 `openspec update`。
- **项目本地技能：** 在每个保留自己技能的项目中运行 `openspec update`。


> [!WARNING]
> 使用独立安装时，运行 `openspec install` 就地替换你的副本；`openspec update` 会在有更新版本时告诉你。在 Homebrew 上，运行 `brew upgrade openspec`。在 Deno 上，用 `-f` 重新运行 [Deno 安装](#deno)；没有它就不会覆盖已安装的命令。在 Nix 上，使用 `nix profile upgrade OpenSpec`。

> [!NOTE]
> 全局 npm 安装属于某一个 Node 安装。用 nvm 切换 Node 版本时 `openspec` 命令不会跟着走，因此请在新版本下重新安装。

## 卸载

要卸载 OpenSpec，请按以下步骤操作；它们都不会触碰你的源代码。你也可以把智能体指向这一节，让它处理移除。

**1. 移除 [shell 补全](../reference/cli.md#openspec-completion)**（如果你设置过），趁 CLI 还能做这件事。在终端中：

```bash
openspec completion uninstall
```

**2. 移除 CLI。** 对于独立安装，删除 `~/.local/bin/openspec`（Windows：`%LOCALAPPDATA%\Programs\openspec`，并从用户 PATH 中移除该文件夹）。对于 npm，在终端中：

```npm
npm uninstall -g @fission-ai/openspec
```

在 Homebrew 上：`brew uninstall openspec`。在 Deno 上：`deno uninstall --global openspec`。在 Nix 上：`nix profile remove OpenSpec`。你的 shell 应该不再找到 `openspec`。

**3. 删除剩余内容，或保留它们。**

- 为本机安装的技能：用 `npx skills remove --global` 移除它们，选择 `openspec-` 开头的那些，或删除 `~/.agents/skills/` 中的 `openspec-*` 文件夹以及工具文件夹（如 `~/.claude/skills/`）中的 `openspec-*` 链接。
- 每个项目生成的智能体文件：`.agents/skills/` 中的 `openspec-*` 技能和 `.openspec-target`，以及工具文件夹（如 `.claude/skills/`）中的 `openspec-*` 链接。[支持的工具](../reference/supported-tools.md) 列出了哪些工具会获得链接。
- 旧版本的遗留物：`CLAUDE.md` 或 `AGENTS.md` 中的标记块（删除该块，保留文件）以及 `~/.codex/prompts` 中的 `opsx-*.md` 提示。
- `openspec/` 文件夹：先暂停。`specs/` 和 `changes/archive/` 是你对系统的记录，是即使没有 OpenSpec 也能正常阅读的纯 Markdown。
- 每台机器的状态：`~/.config/openspec/` 中的设置和遥测 id；`~/.local/share/openspec/` 中的模式覆盖、存储注册、已下载的预设集合以及独立安装的内置模式（`binary-schemas/`）（Windows：`%APPDATA%\openspec`、`%LOCALAPPDATA%\openspec`）。注册只是指针；它们指向的存储仓库不受影响。
