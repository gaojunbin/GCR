![](doc/cover.png)

# GCR — Make Your Shell More Powerful

[![Website](https://badgen.net/badge/icon/gcr.junbingao.com?icon=chrome&label=Website)](https://gcr.junbingao.com)
[![License](https://badgen.net/badge/license/Apache%202.0/blue)](LICENSE)

GCR is an all-in-one Zsh productivity suite and server toolkit built on Oh My Zsh & Powerlevel10k, featuring a keyboard-driven interactive TUI, smart fuzzy completion, AI coding agent management (`cc`, `cx`, `cursor`, `google`, `grok`, `pi`), terminal file transfer, safe deletion, and 35+ one-click tool installers.

## One-Click Install

```sh
curl -fsSL https://gcr.junbingao.com/install.sh | sh
```

GitHub fallback (if the mirror site is unreachable):

```sh
curl -fsSL https://raw.githubusercontent.com/gaojunbin/GCR/master/install_gcr.sh | sh
```

The installer auto-detects your environment (`macOS`, `Ubuntu / Debian`, `Ubuntu no-sudo`, `NUS HPC`, `NSCC`) and reuses an existing `zsh` when available.

Non-interactive / custom options:

```sh
# Pick target directly: ubuntu | ubuntu-nosudo | macos | hpc | nscc
GCR_TARGET=nscc curl -fsSL https://gcr.junbingao.com/install.sh | sh

# Reuse existing zsh (1) or force zsh install (0)
GCR_TARGET=ubuntu GCR_SKIP_ZSH=1 sh ./install_gcr.sh
```

## Quick Start

After installation, start Zsh (`exec zsh -l`) and run:

- **`ohmyshell`** — Interactive shell command hub (`mytool`, `mygit`, `myenv`, `mypip`, `mygpu`, `mypermission`, `myupdate`)
- **`ohmytool`** — Categorized & searchable catalog of 35+ installers (AI coding agents, `tssh`, `trzsz`, `autojump`, `safe-rm`, `code`, Docker, Nginx Proxy Manager, etc.)
- **`install_aicoding`** — Check, install, and update Claude Code, Codex, Cursor CLI, Grok Build, Antigravity CLI, and Pi agent

## Documentation

- Website & Interactive Guide: [https://gcr.junbingao.com](https://gcr.junbingao.com)
- Full Manual: [中文手册](doc/manual.md) · [English Manual](doc/manual-en.md)

## License

Released under the Apache 2.0 License.

