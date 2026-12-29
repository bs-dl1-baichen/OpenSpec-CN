# 安装

## 安装

OpenSpec 是单个文件。它不需要 Node.js 或任何其他东西（在 Alpine Linux 上，先运行 `apk add libstdc++ libgcc`）。

macOS 和 Linux：

```bash
curl -fsSL https://raw.githubusercontent.com/Fission-AI/OpenSpec/main/scripts/binary/install.sh | sh
```

Windows（PowerShell）：

```powershell
irm https://raw.githubusercontent.com/Fission-AI/OpenSpec/main/scripts/binary/install.ps1 | iex
```

安装程序会选择文件全部附齐的最新发布版本以及适合你机器的文件，用该发布版本的 `SHA256SUMS` 校验它，并将其安装到 `~/.local/bin`（Windows：`%LOCALAPPDATA%\Programs\openspec`，会添加到你的用户 `PATH`）。设置 `OPENSPEC_INSTALL_DIR` 可选择其他文件夹，或设置 `OPENSPEC_VERSION=v1.15.0` 来固定某个发布版本。更喜欢 npm 或其他包管理器？参见[包管理器](#包管理器)。

要手动安装，请从[最新发布版本](https://github.com/Fission-AI/OpenSpec/releases/latest)下载你平台的文件，将其重命名为 `openspec`（Windows 上为 `openspec.exe`），在 macOS 和 Linux 上使其可执行（`chmod +x openspec`），并把它放到你的 `PATH` 中：

| 平台 | 文件 |
|---|---|
| macOS 13+（Apple Silicon / Intel） | `openspec-darwin-arm64` / `openspec-darwin-x64` |
| Linux（glibc 2.17+） | `openspec-linux-x64` / `openspec-linux-arm64` |
| Alpine 3.17+（需要 `apk add libstdc++ libgcc`） | `openspec-linux-x64-musl` / `openspec-linux-arm64-musl` |
| Windows 10+ | `openspec-windows-x64.exe` / `openspec-windows-arm64.exe` |

在 macOS 上，通过浏览器下载的文件会被阻止，直到你运行 `xattr -d com.apple.quarantine openspec`；安装脚本会避免这个问题。在 Windows 上，首次从资源管理器运行时 SmartScreen 可能会发出警告。

## 使用你的 AI 助手安装

不想手动操作？把下面的提示词粘贴到任何能运行 shell 命令的编码助手中——Claude Code、Codex、Cursor、Gemini CLI、Copilot，以及其余[支持的工具](supported-tools.md)。它会安装 CLI、初始化本项目，并回报实际发生了什么。

下面的手动步骤是事实来源——提示词只是替你运行它们。如果你的助手停下来并把某些事情交还给你，这是有意设计的：它在任何需要特权的操作之前都会询问，并且从不编辑你的 shell 启动文件。请你自己用[安装](#安装)和[故障排查](troubleshooting.md)完成那些部分。

```text
Install OpenSpec in this project and set it up for me. Follow these steps in
order, and stop where a step tells you to stop.

1. INSTALL. Run `openspec --version` first. If it prints a version, OpenSpec is
   already installed: run `openspec version --check`, which prints the update
   command for how it was installed when it can tell (otherwise update it the
   way it was installed, e.g. `brew upgrade openspec`), offer to run that, and
   skip to step 3. If I installed it with a package manager, mention once that
   `openspec install` switches to the standalone install, but only switch if I
   ask; never switch it to a different install method on your own. Otherwise install
   the standalone OpenSpec binary, which needs no Node.js. Show me the command
   for my OS and run it only once I confirm, then skip to step 3:
     macOS / Linux:        curl -fsSL https://raw.githubusercontent.com/Fission-AI/OpenSpec/main/scripts/binary/install.sh | sh
     Windows (PowerShell): irm https://raw.githubusercontent.com/Fission-AI/OpenSpec/main/scripts/binary/install.ps1 | iex
   If I'd rather use a package manager, or the installer fails, go to step 2.

2. PACKAGE MANAGER (only if step 1 did not install it). Run `node --version`:
   this needs Node.js 22.20.0 or higher. If Node is missing or older, say so and
   stop — don't install Node, switch versions, or reconfigure my version
   manager for me. Otherwise use whichever package manager is already on my
   PATH, preferring npm:
     npm install -g @fission-ai/openspec@latest
     pnpm add -g @fission-ai/openspec@latest
     bun add -g @fission-ai/openspec@latest
     yarn global add @fission-ai/openspec@latest   (Yarn 1.x only)
   Don't pick based on this project's lockfile — a global install has nothing to
   do with how this repo's own dependencies are installed. If none of those four
   is available, stop and tell me — don't improvise an install. (If I'm on Nix,
   point me at the Nix section of the OpenSpec installation docs instead.)
   Show me the exact command and let me confirm before you run it; this installs
   software outside the project, and I may want a different package manager to
   own it.
   Stop and ask me again if the install needs sudo or admin rights, fails with a
   permissions error, or reports that its global bin directory is missing or
   unconfigured. Never edit my shell startup files (.bashrc, .zshrc, .profile,
   fish, PowerShell profile), and never run a setup command that edits them for
   me — show me the change and let me make it.

3. PATH. Run `openspec --version`. If the command isn't found, it may just be
   missing from this shell: tell me where it was installed (the standalone
   installer prints the folder, ~/.local/bin by default; a package manager has
   its own global bin folder) and how to add that folder to PATH for my shell
   and OS, then stop until I confirm. On Windows the standalone installer adds
   it for me; a new terminal picks it up. If it prints an older version than the one the install just
   reported, an earlier copy is shadowing it on PATH — tell me both versions
   instead of continuing. If I use a version manager, say so rather than editing
   PATH around it: with nvm or fnm the CLI is tied to the Node version that was
   active when you installed it, and with asdf or volta a shim may need
   regenerating.

4. INITIALIZE. Ask me which AI coding tool or tools I use and map each to an id
   from `openspec init --help` (Copilot is `github-copilot`, Zoo Code is
   `roocode`). `--tools` takes a comma-separated list, so name all of them.
   `openspec init --tools <ids>` deletes leftovers from older OpenSpec versions
   automatically, without asking — including `opsx-*.md` prompt files in my home
   directory (Codex keeps them in ~/.codex/prompts). Before you run it, look for
   those: `.../commands/openspec/` folders, OpenSpec marker blocks in files like
   CLAUDE.md or AGENTS.md, and home-directory `opsx-*.md` prompts. List whatever
   you find and wait for my go-ahead; if you find nothing, say so and carry on
   without asking. An existing `openspec/` folder is not a problem — init
   refreshes it and leaves my specs and changes alone.
   Confirm I'm in the right folder too: init creates `openspec/` wherever it
   runs, including inside a monorepo package.
   Then run: openspec init --tools <ids>

5. REPORT. Don't assume what should exist — tell me what init actually printed:
   how many skills and/or commands it created and where, the config file line,
   any "Setup required" note, and what to restart or reload. Some tools are
   skills-only and correctly create zero command files, so missing commands is
   not a failure on its own. If init said nothing was generated, relay the fix
   it suggested instead of retrying. Finish by telling me how to invoke OpenSpec
   in my tool, and take the exact spelling from the files init created rather
   than from its summary line: the punctuation differs per tool (/opsx:propose
   in some, /opsx-propose in others, @opsx-propose in Amazon Q), and tools that
   get skills instead of commands are invoked by skill name (/openspec-propose,
   or $openspec-propose in Codex, or /skill:openspec-propose in Kimi Code).
```

提示词中没有任何厂商特定的内容：它只是普通指令加上本页记录的相同命令。它适用于 macOS、Linux 和 Windows，并且当某一步需要你的许可时，它会刻意停下来而不是自行发挥。你的助手确实需要能够运行 shell 命令——少数 IDE 集成做不到这一点。

## 包管理器

使用包管理器安装需要 **Node.js 22.20.0 或更高版本**（用 `node --version` 检查）。

### npm

```bash
npm install -g @fission-ai/openspec@latest
```

### pnpm

```bash
pnpm add -g @fission-ai/openspec@latest
```

### yarn

```bash
yarn global add @fission-ai/openspec@latest
```

Yarn 2 及更高版本（Berry）移除了 `global` 命令。在这些版本上，请改用 npm、pnpm 或 bun 安装 OpenSpec——全局 CLI 不需要与你的项目共用同一个包管理器。

### deno

Deno 有时在解析 @latest 标签时会遇到问题，但我们可以在初次安装时指定版本。
如果发生这种情况，你可以尝试把 @latest 标签换成版本号，类似 `@^1.3.1`

```bash
deno install --global \
  --allow-read --allow-write --allow-env --allow-sys=cpus,homedir --allow-net=edge.openspec.dev \
  npm:@fission-ai/openspec@latest
# or
deno install --global \
  --allow-read --allow-write --allow-env --allow-sys=cpus,homedir --allow-net=edge.openspec.dev \
  npm:@fission-ai/openspec@^1.3.1
```

注意：如果你的子命令会启动外部工具，例如 config edit、feedback 或 workspace open，你可能需要限定范围的 --allow-run=<program>。

### bun

Bun 可以全局安装 OpenSpec，但 OpenSpec 目前运行在 Node.js 上。
你仍然需要在 `PATH` 中拥有 Node.js 22.20.0 或更高版本。

```bash
bun add -g @fission-ai/openspec@latest
```

## Nix

无需安装即可直接运行 OpenSpec：

```bash
nix run github:Fission-AI/OpenSpec -- init
```

或者将其添加到你的 profile：

```bash
nix profile add github:Fission-AI/OpenSpec
```

如果 `add` 不可用，请改用 `nix profile install github:Fission-AI/OpenSpec`。

或者在 `flake.nix` 中添加到你的开发环境：

```nix
{
  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
    openspec.url = "github:Fission-AI/OpenSpec";
  };

  outputs = { nixpkgs, openspec, ... }: {
    devShells.x86_64-linux.default = nixpkgs.legacyPackages.x86_64-linux.mkShell {
      buildInputs = [ openspec.packages.x86_64-linux.default ];
    };
  };
}
```

## 验证安装

```bash
openspec --version
```

## 从 npm 切换到独立安装

你的设置和项目会保留下来；只有程序本身发生变化。

1. 运行 `openspec install`。它会安装独立副本，并打印移除旧副本的命令。
2. 运行该命令，例如 `npm uninstall -g @fission-ai/openspec`（Homebrew：`brew uninstall openspec`）。在此之前，旧副本仍会在你的 PATH 中优先运行。
3. 在新的终端中运行 `openspec version`。它应该打印 `OpenSpec <version> (standalone)`。如果它显示的是某个包管理器，说明你的 PATH 中还有另一个副本：`which -a openspec`（Windows：`where.exe openspec`）会列出它们。

## 更新

再次运行[安装命令](#安装)来升级 CLI（使用包管理器时：`npm install -g @fission-ai/openspec@latest` 或其 pnpm/yarn/bun 等价命令）。在 Nix 上，请改用 `nix profile upgrade OpenSpec`，因为再次运行安装命令会保持已安装的版本。然后刷新每个项目的生成文件：

```bash
openspec update   # run inside each project
```

`openspec update` 会为你已配置的工具重新生成 skill 和命令文件，使你的斜杠命令与已安装版本保持同步。它还会检查是否发布了更新的 CLI 并提供升级选项，因为升级正是让新工作流可用的前提——参见 [CLI 参考](cli.md#openspec-update)。

## 卸载

没有 `openspec uninstall` 命令，因为 OpenSpec 只是一个程序加上你项目中的一些文件。移除它需要几个手动步骤，这里没有任何操作会触及你的源代码。

**1. 移除 CLI。** 删除安装程序放置的文件：`~/.local/bin/openspec`，或在 Windows 上删除 `%LOCALAPPDATA%\Programs\openspec\openspec.exe`（并从用户 `PATH` 中移除该文件夹）。如果你是用包管理器安装的：

```bash
npm uninstall -g @fission-ai/openspec   # or: pnpm rm -g / yarn global remove / bun rm -g
```

在 Nix 上：`nix profile remove OpenSpec`。

当该目录可写时，独立二进制文件还会在你的 OpenSpec 数据目录下保留一份内置 schema 的副本（macOS 和 Linux 上为 `~/.local/share/openspec/binary-schemas`，Windows 上为 `%LOCALAPPDATA%\openspec\binary-schemas`），你也可以删除它。

**2. 从项目中移除 OpenSpec（可选）。** 如果你不再需要它的 spec 和 change，删除 `openspec/` 目录：

```bash
rm -rf openspec/
```

做之前请三思：`openspec/specs/` 和 `openspec/changes/archive/` 是系统如何行为以及为何变更的记录。如果你可能想要那段历史，即使卸载后也请保留该文件夹（或将其保留在 git 中）。

**3. 移除生成的 AI 工具文件（可选）。** OpenSpec 会把 skill 和命令文件写入各工具的目录，如 `.claude/skills/openspec-*/`、`.cursor/commands/opsx-*` 等。删除你已配置工具的 `openspec-*` skill 和 `opsx-*` 命令。各工具的确切路径列在[支持的工具](supported-tools.md)中。

如果你在 `CLAUDE.md` 或 `AGENTS.md` 之类的文件中还有 OpenSpec 标记块，请手动移除这些块；这些文件中你自己的内容归你保留。

## 后续步骤

安装完成后，在你的项目中初始化 OpenSpec：

```bash
cd your-project
openspec init
```

完整走查请参见[快速开始](getting-started.md)。
