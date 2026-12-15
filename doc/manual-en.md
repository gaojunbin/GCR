# GCR User Manual

> **GCR — Make Your Shell More Powerful**  
> Website: [https://gcr.junbingao.com](https://gcr.junbingao.com) · GitHub: [gaojunbin/GCR](https://github.com/gaojunbin/GCR)

GCR is an all-in-one Zsh productivity suite and server toolkit built on Oh My Zsh and Powerlevel10k. It combines a keyboard-driven interactive TUI, real-time fuzzy filtering, multi-select batch installers, unified AI coding agent launchers, drag-and-drop terminal file transfer, trash-safe deletion, and 35+ one-click tool installers.

---

## 1. One-Click Install

Run a single command in your terminal:

```sh
curl -fsSL https://gcr.junbingao.com/install.sh | sh
```

If the primary mirror is unreachable, install directly from GitHub:

```sh
curl -fsSL https://raw.githubusercontent.com/gaojunbin/GCR/master/install_gcr.sh | sh
```

The installer automatically detects your environment and highlights the recommended target. On Linux, if `zsh` is already available, it offers to reuse it directly (skipping `sudo`, source compilation, and login-shell edits):

| Target Environment | `GCR_TARGET` | Notes |
| --- | --- | --- |
| macOS | `macos` | Uses the built-in system Zsh |
| Ubuntu / Debian (with sudo) | `ubuntu` | Reuses existing Zsh or installs via `apt` |
| Ubuntu / Debian (no sudo) | `ubuntu-nosudo` | Compiles Zsh 5.9 into `~/zsh` without root |
| NUS HPC / Medicine HPC | `hpc` | Builds Zsh without root and hooks `~/.bash_profile` |
| NSCC Singapore | `nscc` | Builds Zsh while preserving Cray `module` support |

**Non-interactive / custom installation examples:**

```sh
# Skip the menu by setting GCR_TARGET directly
GCR_TARGET=nscc curl -fsSL https://gcr.junbingao.com/install.sh | sh

# Reuse existing zsh without prompt (1 = reuse, 0 = install)
GCR_TARGET=ubuntu GCR_SKIP_ZSH=1 curl -fsSL https://gcr.junbingao.com/install.sh | sh
```

Once finished, restart your terminal or run `exec zsh -l` to enter GCR.

---

## 2. Interactive TUI & Keybindings

GCR is organized around two primary hubs so you never need to memorize dozens of command names:

- **`ohmyshell`** — Daily shell enhancement hub (Utilities, Git, Conda, Pip, GPU, Permissions, Updates)
- **`ohmytool`** — Categorized, searchable catalog of 35+ one-click tool and service installers

All GCR menus share consistent keyboard shortcuts:

| Key | Action |
| --- | --- |
| `↑` / `↓` or `j` / `k` | Move cursor up / down |
| `PgUp` / `PgDn` or `g` / `G` | Page scroll / jump to top or bottom |
| `1` - `9` | Instant jump (supports two digits for lists > 9 items) |
| `/` | Live fuzzy search (multi-word match with live count) |
| `Ctrl-U` / `Esc` (filtering) | Clear search query / exit filter mode |
| `Space` / `Tab` (multi-select) | Toggle current item |
| `a` (multi-select) | Toggle all visible items |
| `Enter` | Confirm selection |
| `q` / `Esc` | Go back to parent menu (redraws cleanly in place) or cancel |
| `Ctrl-C` | Exit cleanly at any time with cursor restored |

---

## 3. Essential Stack (Recommended)

After installing GCR, we strongly recommend setting up these five core workflows:

### 3.1 AI Coding Agents (`install_aicoding` & `install_herdr`)

Check versions, install, and update **Claude Code, Codex, Cursor CLI, Grok Build, Antigravity CLI, and Pi agent** from one screen, then launch them in fast bypass/YOLO mode (if missing, launchers offer to install them automatically):

```sh
# Check, install, or update all AI coding agents
install_aicoding

# Optional: install Herdr terminal runtime for coding agents
install_herdr

# Configure custom OpenAI-compatible endpoints & API keys (validates /models first)
cx_init    # Configure Codex (~/.codex/config.toml & auth.json)
pi_init    # Configure Pi and auto-discover available models (~/.pi/agent/)

# Fast launchers
cc         # Claude Code (--dangerously-skip-permissions)
cx         # Codex (--dangerously-bypass-approvals-and-sandbox)
cursor     # Cursor CLI (--yolo)
google     # Antigravity CLI (--dangerously-skip-permissions)
grok       # Grok Build (--yolo)
pi         # Pi agent (use /model inside Pi to switch models)
```

### 3.2 Tssh & trzsz — Smart SSH Login & Terminal File Transfer

Search and connect to grouped servers visually, drag files directly onto the terminal to upload, and use an interactive picker to download files back to your machine:

```sh
# Local machine
install_tssh

# Remote server
install_trzsz
```

Daily usage:

```sh
tssh                        # Interactive searchable SSH login (with drag-and-drop upload)
upload                      # Upload files or folders
download                    # Interactive picker for current directory
download file1 dir2         # Download specific files or folders directly
```

Recommended `~/.ssh/config` template (100% compatible with native `ssh` and `listen`):

```sshconfig
Host *
    # Port forwarding for remote `code` editing
    RemoteForward 52698 127.0.0.1:52698
    #!! EnableDragFile Yes

Host nscc*
    #!! GroupLabels NUS
    #!! GroupLabels NSCC

Host nscc
    HostName aspire2a.nus.edu.sg
    User your_username
    ServerAliveInterval 60
    PreferredAuthentications publickey
    IdentityFile ~/.ssh/nus/nscc
    #!! HideHost yes

Host nscc-nus01
    HostName asp2a-login-nus01
    User your_username
    IdentityFile ~/.ssh/nus/nscc
    ProxyJump nscc
```

### 3.3 Autojump & fzf — Instant Directory Navigation & Fuzzy Completion

```sh
install_base    # Multi-select install: autojump, fzf, trzsz, safe-rm
```

- `j <keyword>`: Learns directory frequency and jumps instantly with partial fuzzy names (e.g., `j gcr`)
- Built-in `zsh-myincr` + `zsh-autosuggestions`: Case-insensitive, anywhere-substring command completion; press `→` to accept

### 3.4 safe-rm — Trash-Protected File Deletion

Replaces destructive `rm` with a unified `del` command for both files and folders, storing deleted items safely in your trash bin:

```sh
install_safe_rm

del file_or_dir     # Move file or directory to trash (auto-timestamps duplicates; warns > 10GB)
delf file_or_dir    # Permanently delete (equivalent to /bin/rm -rf)
empty_trash         # View trash size and clear everything or items older than 30 days
```

### 3.5 code (`discard-vim`) — Seamless Local & Remote Editing

Run `code config.yaml` on a remote server to open and edit it in your local VS Code or Sublime Text with automatic save-back synchronization:

```sh
# 1. On the remote server (follow the printed local SSH & editor plugin card)
install_discard_vim

# 2. Daily usage (automatically detects local vs remote sessions)
code filename
```

---

## 4. Complete `ohmyshell` Reference

Run `ohmyshell` for the interactive hub, or invoke any command directly.

### 4.1 Daily Utilities (`mytool`)

| Command | Args | Description |
| --- | --- | --- |
| `jp` | `[port]` | Launch Jupyter Lab (`--no-browser`) with port validation & busy-port warning |
| `listen` | None | SSH port forwarding (`-L` local / `-R` remote / `-D` SOCKS5) with searchable `~/.ssh/config` host picker |
| `listen_vpn` | `[host] [port]` | Forward a remote Clash dashboard locally with SSH host picker |
| `pathadd` | `[dir]` | Add a directory to `PATH` (defaults to `$PWD`, applies immediately, optional deduplicated save to RC) |
| `condainit` | `[path]` | Auto-detect local Conda installations, configure shell profile, and load immediately |
| `sz` | `[path] [depth]` | Inspect mounted disks, sorted folder sizes, and accurate directory entry counts |
| `download_googledrive` | `[url\|id]` | Download Google Drive files/folders via `gdown` (auto-detects folder URLs & share links) |
| `vpstest` | None | Benchmark server CPU, disk, and network using NodeBench |

### 4.2 Git Shortcuts (`mygit`)

| Command | Args | Description |
| --- | --- | --- |
| `gita` | `[files...]` | Interactive multi-select file staging when called without args; passes through to `git add` otherwise |
| `gitaa` | None | `git add .` |
| `gitc` | `[message]` | Interactive commit (offers `git add .` if nothing is staged yet) |
| `gitch` | `[branch]` | Interactive branch picker & checkout |
| `gitps` | `[args...]` | Pushes the current branch to `origin` automatically (works on `main`, `master`, and feature branches) |
| `gitpl` | None | `git pull` |
| `gitst` | None | `git status` |
| `gitb` | None | `git branch` |
| `gitl` | `[args...]` | `git log` |
| `gitr` | `[args...]` | `git reset` |
| `gc` | `[url]` | `git clone` (prompts for URL when invoked without arguments) |

### 4.3 Conda Environment Management (`myenv`)

| Command | Args | Description |
| --- | --- | --- |
| `env` | `[name]` | Interactively pick and activate/deactivate a Conda environment |
| `lenv` | None | List all Conda environments (`conda info -e`) |
| `cenv` | `[name]` | Create a fresh environment (default Python 3.11 + Jupyter kernel registration) or clone an existing one |
| `denv` | None | Interactively delete a Conda environment (protects `base` from accidental deletion) |

### 4.4 Python Pip Management (`mypip`)

| Command | Args | Description |
| --- | --- | --- |
| `pipset` | None | Switch pip index mirror (Tsinghua / Aliyun / Tencent / USTC / Official PyPI), displaying current index |
| `pipbase` | None | Multi-select install of GCR helper packages (`pygments`, `gpustat`, `jupyterlab`, `tensorboard`, `woaigpu`, `gdown`, `shell-gpt`) |
| `pipl` | `[pkg]` | List installed packages (`pip list`) or inspect a package (`pip show`) |
| `pipi` | `[pkgs...]` | Auto-detects `requirements*.txt` in the current directory or prompts for package names |
| `pipu` | `[pkgs...]` | Searchable multi-select uninstaller for installed pip packages |

### 4.5 GPU & Permissions (`mygpu` / `mypermission`)

| Command | Args | Description |
| --- | --- | --- |
| `gpu` | None | Real-time per-user GPU usage (`gpustat -i 0.2 -p`) |
| `nvidia` | None | Real-time `watch -n 0.2 nvidia-smi` |
| `pid` | None | List processes holding GPUs (`fuser -v /dev/nvidia*`) |
| `gpus` | None | Print `CUDA_VISIBLE_DEVICES` for quick copy-paste |
| `mychmod` | `[path] [mode]` | Interactive file or directory `chmod` (auto-applies `-R` only for directories, optional `sudo`) |
| `mychown` | `[path] [owner]` | Interactive file or directory `chown` |
| `passwd` | None | Change account password |

### 4.6 Standalone Utilities & Maintenance

| Command | Args | Description |
| --- | --- | --- |
| `myupdate` | `[--no-restart]` | Fetch, syntax-verify, and atomically update GCR from GitHub with rollback safety |
| `gcr_repair_prompt` | None | Manually install/repair Powerlevel10k `gitstatusd` helper |
| `show_GCR_info` | None | Display GCR banner and quick command reference |
| `sc` | None | Reload your shell profile (`source ~/.zshrc`) |
| `cl` | None | Clear terminal (`clear`) |
| `l` | None | Launch `joshuto` terminal file browser (when installed) |
| `pcat` | `<file>` | Syntax-highlighted file viewer (`pygmentize -g`) |
| `tb` | `[logdir] [port]` | Launch TensorBoard |
| `startvpn` / `stopvpn` | `[socks] [http] [https]` | Enable or disable proxy environment variables for the current shell |
| `dockeradd` | `[user]` | Add a user to the `docker` group for rootless CLI usage |
| `uview` | `[file.bam]` | Inspect `.bam` alignments via `samtools` |
| `icloudfix` | None | macOS only: restart `bird` and `cloudd` to resolve stalled iCloud syncing |

---

## 5. Complete `ohmytool` Catalog

Run `ohmytool` to browse all 10 categories or open **`all`** and press `/` to fuzzy-search every installer. Docker-based installers automatically support both `docker compose` (v2) and `docker-compose` (v1) without changing your working directory.

| Category | Command | Description |
| --- | --- | --- |
| **AI Coding Tools** | `install_aicoding` | Check, install, and update Claude Code, Codex, Cursor CLI, Grok Build, Antigravity CLI, Pi agent |
| | `install_herdr` | Install Herdr terminal runtime for coding agents |
| **Essential Tools** | `install_base` | Multi-select install for `autojump`, `fzf`, `trzsz`, and `safe-rm` |
| | `new_vps_help` | Step-by-step setup guide for freshly provisioned servers |
| **Development Tools** | `install_discard_vim` | Install `rmate` to edit remote files using local VS Code / Sublime |
| | `install_autojump` | Smart directory navigation (`j`) |
| | `install_fzf` | Command-line fuzzy finder & interactive `cd` |
| | `install_joshuto` | Modern Rust terminal file browser (`l`) |
| | `install_spacevim` | Enhanced Vim / SpaceVim setup |
| | `install_htop_wo_sudo` | Install `htop` without root permissions |
| **Infrastructure** | `install_docker` | Install Docker Engine, Compose plugin, and optional NVIDIA Container Toolkit (Ubuntu) |
| | `install_nginxproxy` | Deploy Nginx Proxy Manager (auto SSL & reverse proxy UI) |
| | `install_frp` | Generate config and deploy FRP server (`frps`) or client (`frpc`) |
| **Network & Proxy** | `install_vpn` | Deploy Clash proxy container (Linux) |
| | `install_xui` | Deploy X-UI panel on overseas servers |
| | `install_xrayr` | Deploy XrayR backend |
| | `install_buildvpn` | Legacy Trojan installer (`install_xui` is recommended) |
| **File Management** | `install_trzsz` | Install `trz` / `tsz` terminal file transfer |
| | `install_tssh` | Install interactive SSH client with drag-and-drop transfer |
| | `install_safe_rm` | Install trash-backed `del` / `delf` / `empty_trash` |
| **Web Applications** | `install_homeweb` | Deploy HomeWeb personal homepage |
| | `install_newtab` | Deploy NewTab browser start page |
| | `install_deepl` | Deploy DeepL translation container |
| | `install_chatgpt` | Deploy ChatGPT web interface |
| **Storage & Media** | `install_cloudreve` | Deploy Cloudreve private cloud storage |
| | `install_qbittorrent` | Deploy qBittorrent (Docker or Seedbox) |
| | `install_jellyfin` | Deploy Jellyfin media server |
| | `install_image` | Deploy Lsky-Pro image hosting |
| **Productivity & Monitoring** | `install_overleaf` | Generate config and deploy Overleaf Community Edition |
| | `install_copypaste` | Deploy MicroBin encrypted pastebin |
| | `install_serverstatus` | Deploy Ward server status dashboard (port 4000) |
| | `install_webmonitor` | Deploy WebMonitor uptime & change watcher |
| | `install_vncdocker` | Deploy Ubuntu VNC web desktop |
| **System & Research** | `install_PBShelper` | Install PBS cluster job helper for HPC / NSCC |
| | `install_server-administration` | Install server administration toolkit |
| | `install_samtools` | Install bioinformatics `samtools` via Conda, Homebrew, or APT |
| | `install_colorls` | Install icon-enhanced `colorls` (requires Ruby >= 2.6) |

---

## 6. Configuration & Environment Variables

Customize GCR by setting variables in `~/.zshrc` (keep personal environment variables in a separate file such as `~/.custom.zsh` and `source` it from `~/.zshrc`):

| Variable | Default | Description |
| --- | --- | --- |
| `SHOW_GCR_INFO` | `false` | Set to `true` to display the GCR banner & reference on shell startup |
| `CHECK_GCR_UPDATE` | `true` | Background non-blocking update checks; set to `false` to disable |
| `AUTO_GCR_UPDATE` | `false` | Set to `true` to apply updates automatically in the background |
| `SAFE_RM_TRASH` | `$HOME/.Trash` | Trash bin location for `safe-rm` |
| `RmatePort` | `52698` | Reverse tunnel port used by remote `code` editing |
| `JupyterPort` | *(prompts `8888`)* | Default port for `jp` |
| `TensorboardPort` | *(unset)* | Default port for `tb` |
| `GCR_NO_ANIM` | `0` | Set to `1` to disable logo sweep and spinner animations |
| `NO_COLOR` | *(unset)* | Set to any value to disable ANSI colors |
| `CODEX_HOME` | `$HOME/.codex` | Config directory written by `cx_init` |
| `PI_CODING_AGENT_DIR` | `$HOME/.pi/agent` | Config directory written by `pi_init` |
| `HERDR_INSTALL_DIR` | `$HOME/.local/bin` | Binary installation directory for `install_herdr` |

---

## 7. Troubleshooting & FAQ

**Q1: Prompt icons show up as boxes or question marks.**  
Install and select a **Nerd Font** (such as `MesloLGS NF` or `JetBrainsMono Nerd Font`) in your local terminal (iTerm2, Ghostty, WezTerm, Tabby, VS Code). Font files are also bundled in the `fonts/` directory of the GCR repository.

**Q2: Git status is missing in the prompt after an offline install.**  
GCR intentionally never blocks shell startup on network downloads. Once online, run:
```sh
gcr_repair_prompt
```
and restart your shell.

**Q3: How do I migrate my previous `~/.bashrc` settings?**  
Your original `~/.zshrc` (if any) is backed up at `~/.zshrc.gcr-backup`. Copy the `export` and `alias` lines you want to keep into `~/.custom.zsh` and append `source ~/.custom.zsh` to `~/.zshrc`.

**Q4: Why is the project named GCR?**  
The project began right after the author left Microsoft, where an internal cluster tool was called GCR — the name rolled off the tongue and stuck.
