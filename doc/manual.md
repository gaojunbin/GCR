# GCR 使用手册

> **GCR — Make Your Shell More Powerful**  
> 官方网站：[https://gcr.junbingao.com](https://gcr.junbingao.com) · GitHub：[gaojunbin/GCR](https://github.com/gaojunbin/GCR)

GCR 是一套基于 Oh My Zsh 与 Powerlevel10k 深度定制的现代终端效率套件与服务器管理中心。它提供原生键盘交互菜单、实时模糊搜索、多选批量安装、AI 编程助手一站式管理、终端拖拽文件传输、安全回收站以及 35+ 一键安装工具，开箱即用。

---

## 1. 一键安装

在终端中直接执行：

```sh
curl -fsSL https://gcr.junbingao.com/install.sh | sh
```

如果官网镜像不可达，可直接从 GitHub 安装：

```sh
curl -fsSL https://raw.githubusercontent.com/gaojunbin/GCR/master/install_gcr.sh | sh
```

安装器会自动检测当前系统并高亮推荐选项，同时检测本机是否已有 `zsh`（可选择直接复用，跳过编译与 `sudo`）：

| 目标环境 | `GCR_TARGET` 值 | 说明 |
| --- | --- | --- |
| macOS | `macos` | 直接使用系统自带 Zsh |
| Ubuntu / Debian (有 sudo) | `ubuntu` | 可选复用现有 Zsh 或通过 `apt` 安装 |
| Ubuntu / Debian (无 sudo) | `ubuntu-nosudo` | 无 root 权限时自动源码编译 Zsh 5.9 到 `~/zsh` |
| NUS HPC / Medicine HPC | `hpc` | 无 root 编译并写入 `~/.bash_profile` |
| NSCC Singapore | `nscc` | 完整保留 Cray `module` 环境支持 |

**无人值守 / 指定参数安装示例：**

```sh
# 直接指定目标环境，跳过交互菜单
GCR_TARGET=nscc curl -fsSL https://gcr.junbingao.com/install.sh | sh

# 复用现有 Zsh（不触发 apt/编译/chsh）
GCR_TARGET=ubuntu GCR_SKIP_ZSH=1 curl -fsSL https://gcr.junbingao.com/install.sh | sh
```

安装完成后，按提示重启终端或执行 `exec zsh -l` 即可进入 GCR。

---

## 2. 交互体验与快捷键

GCR 采用清晰的双入口设计，无需死记硬背几十个命令名：

- **`ohmyshell`**：日常 Shell 增强中心（工具箱、Git、Conda、Pip、GPU、权限、更新）
- **`ohmytool`**：分类清晰、可全局模糊检索的一键软件安装目录（10 大分类、35+ 工具）

所有 GCR 交互菜单统一支持以下快捷键：

| 按键 | 功能 |
| --- | --- |
| `↑` / `↓` 或 `j` / `k` | 上下移动光标 |
| `PgUp` / `PgDn` 或 `g` / `G` | 翻页 / 跳至顶部或底部 |
| `1` - `9` | 数字快捷选中（超过 9 项支持连续输入两位数） |
| `/` | 进入实时模糊搜索（支持多词匹配，显示匹配计数） |
| `Ctrl-U` / `Esc`（搜索中） | 清空搜索词 / 退出搜索模式 |
| `Space` / `Tab`（多选菜单） | 勾选或取消当前项 |
| `a`（多选菜单） | 全选 / 取消全选当前可见项 |
| `Enter` | 确认执行 |
| `q` / `Esc` | 返回上一级菜单（原地无痕重绘）或取消 |
| `Ctrl-C` | 随时干净退出，不残留乱码或隐藏光标 |

---

## 3. 推荐必装核心套件

完成 GCR 安装后，强烈建议依次配置以下 5 组核心效率工具：

### 3.1 AI 编程助手全家桶（`install_aicoding` & `install_herdr`）

一站式检测版本、批量安装与更新 **Claude Code、Codex、Cursor CLI、Grok Build、Antigravity CLI、Pi agent**，并提供极速启动命令（自动跳过繁琐权限弹窗，未安装时自动询问安装）：

```sh
# 批量检测、安装或更新所有 AI 编程工具
install_aicoding

# 可选：安装 Herdr 终端 Agent 运行环境
install_herdr

# 配置自定义 OpenAI 兼容端点与 API Key（先校验 /models，通过后再写入）
cx_init    # 配置 Codex (~/.codex/config.toml & auth.json)
pi_init    # 配置 Pi 并自动发现可用模型 (~/.pi/agent/)

# 极速启动
cc         # Claude Code (--dangerously-skip-permissions)
cx         # Codex (--dangerously-bypass-approvals-and-sandbox)
cursor     # Cursor CLI (--yolo)
google     # Antigravity CLI (--dangerously-skip-permissions)
grok       # Grok Build (--yolo)
pi         # Pi agent（使用 /model 随时切换模型）
```

### 3.2 Tssh & trzsz — 智能 SSH 集群登录与终端文件传输

用可视化模糊检索取代死记 IP/别名，同时支持拖拽上传与交互式文件下载：

```sh
# 本地电脑安装 SSH 客户端
install_tssh

# 远程服务器安装文件传输工具
install_trzsz
```

常用操作：

```sh
tssh                        # 交互式搜索并登录服务器（支持拖拽文件上传）
upload                      # 选择上传文件或文件夹
download                    # 交互式选择当前目录文件/文件夹下载到本地
download file1 dir2         # 直接指定文件/文件夹下载
```

推荐 `~/.ssh/config` 模板（完全兼容原生 SSH 与 `listen` 主机列表）：

```sshconfig
Host *
    # 配合 code 命令远程编辑文件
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

### 3.3 Autojump & fzf — 智能目录跳转与模糊搜索

```sh
install_base    # 一次多选安装 autojump、fzf、trzsz、safe-rm
```

- `j <关键词>`：自动学习访问频率，输入目录片段秒跳（如 `j gcr`）
- 内置 `zsh-myincr` + `zsh-autosuggestions`：大小写不敏感、任意位置匹配的实时命令补全，按 `→` 采纳建议

### 3.4 safe-rm — 安全删除与回收站保护

取代高危的原生 `rm`，删文件和删文件夹统一使用 `del`，误删可随时从回收站找回：

```sh
install_safe_rm

del file_or_dir     # 安全移动到回收站（支持同名自动加时间戳，>10GB 自动提醒）
delf file_or_dir    # 永久删除（等同于 /bin/rm -rf）
empty_trash         # 查看回收站占用并交互式清空全部或 30 天前的文件
```

### 3.5 code（discard-vim）— 终端无缝远程编辑

在远程服务器直接输入 `code config.yaml`，自动用本机 VS Code 或 Sublime 打开并实时同步保存，告别在服务器上痛苦折腾 Vim：

```sh
# 1. 服务器端执行（按卡片提示配置本地 ~/.ssh/config 与编辑器插件）
install_discard_vim

# 2. 日常使用（本地/远程自动识别）
code filename
```

---

## 4. `ohmyshell` 命令完整手册

直接运行 `ohmyshell` 进入交互主菜单，或直接输入任意命令名调用。

### 4.1 日常工具 (`mytool`)

| 命令 | 参数 | 说明 |
| --- | --- | --- |
| `jp` | `[port]` | 启动 Jupyter Lab（无浏览器模式，自动检测端口占用） |
| `listen` | 无 | SSH 端口转发（`-L` 本地 / `-R` 远程 / `-D` SOCKS5），支持从 `~/.ssh/config` 菜单检索主机 |
| `listen_vpn` | `[host] [port]` | 转发远程 Clash 控制台到本地，同样支持 SSH 主机列表选择 |
| `pathadd` | `[dir]` | 将目录加入 `PATH`（默认当前目录，立即生效且可选持久化写入，自动去重） |
| `condainit` | `[path]` | 自动探测本机 Conda 安装路径并配置 Shell 初始化（自动去重并立即加载） |
| `sz` | `[path] [depth]` | 查看磁盘占用、按大小排序目录体积，以及精准统计目录内文件/文件夹/软链接数量 |
| `download_googledrive` | `[url\|id]` | 通过 `gdown` 下载 Google Drive 文件或文件夹（自动识别完整链接与文件夹 URL） |
| `vpstest` | 无 | 使用 NodeBench 一键测试服务器性能与网络 |

### 4.2 Git 工作流 (`mygit`)

| 命令 | 参数 | 说明 |
| --- | --- | --- |
| `gita` | `[files...]` | 无参数时打开交互式多选列表勾选要暂存的文件；带参数等同 `git add` |
| `gitaa` | 无 | `git add .` |
| `gitc` | `[message]` | 交互式提交（若暂存区为空自动询问是否先 `git add .`） |
| `gitch` | `[branch]` | 交互式搜索并切换本地分支 |
| `gitps` | `[args...]` | 无参数时自动推送当前所在分支至 `origin`（兼容 `main`/`master`/特性分支） |
| `gitpl` | 无 | `git pull` |
| `gitst` | 无 | `git status` |
| `gitb` | 无 | `git branch` |
| `gitl` | `[args...]` | `git log` |
| `gitr` | `[args...]` | `git reset` |
| `gc` | `[url]` | 克隆仓库（无参数时交互输入仓库地址） |

### 4.3 Conda 环境管理 (`myenv`)

| 命令 | 参数 | 说明 |
| --- | --- | --- |
| `env` | `[name]` | 交互式列表激活或退出 Conda 环境（带参数直接激活） |
| `lenv` | 无 | 列出所有已安装的 Conda 环境 (`conda info -e`) |
| `cenv` | `[name]` | 创建全新环境（默认 Python 3.11 + 自动注册 Jupyter Kernel）或克隆现有环境，创建后可直接激活 |
| `denv` | 无 | 交互选择并二次确认删除指定 Conda 环境（内置保护防止误删 `base`） |

### 4.4 Python Pip 管理 (`mypip`)

| 命令 | 参数 | 说明 |
| --- | --- | --- |
| `pipset` | 无 | 切换 Pip 镜像源（清华 / 阿里云 / 腾讯云 / 中科大 / 恢复官方 PyPI），顶部显示当前源 |
| `pipbase` | 无 | 多选批量安装 GCR 常用 Python 包（`pygments`、`gpustat`、`jupyterlab`、`tensorboard`、`woaigpu`、`gdown`、`shell-gpt`） |
| `pipl` | `[pkg]` | 无参数列出全部已安装包，带参数查看包详情 (`pip show`) |
| `pipi` | `[pkgs...]` | 自动检测当前目录 `requirements*.txt` 并询问安装，或直接输入包名安装 |
| `pipu` | `[pkgs...]` | 无参数时弹出可搜索的多选包列表批量卸载 |

### 4.5 GPU 与权限管理 (`mygpu` / `mypermission`)

| 命令 | 参数 | 说明 |
| --- | --- | --- |
| `gpu` | 无 | `gpustat -i 0.2 -p` 实时查看各用户 GPU 占用 |
| `nvidia` | 无 | `watch -n 0.2 nvidia-smi` 实时监控显卡 |
| `pid` | 无 | 查看占用 GPU 的进程 PID (`fuser -v /dev/nvidia*`) |
| `gpus` | 无 | 输出 `CUDA_VISIBLE_DEVICES` 环境变量名便于快速复制 |
| `mychmod` | `[path] [mode]` | 交互修改文件或目录权限（自动区分是否加 `-R` 及是否使用 `sudo`） |
| `mychown` | `[path] [owner]` | 交互修改文件或目录所有者 |
| `passwd` | 无 | 修改当前账户密码 |

### 4.6 独立快捷命令与维护

| 命令 | 参数 | 说明 |
| --- | --- | --- |
| `myupdate` | `[--no-restart]` | 从 GitHub 拉取并原子更新 GCR（支持语法校验与失败自动回滚） |
| `gcr_repair_prompt` | 无 | 手动修复/安装 Powerlevel10k `gitstatusd` 依赖 |
| `show_GCR_info` | 无 | 展示 GCR Logo、版本信息与核心命令速查 |
| `sc` | 无 | 立即重新加载 Shell 配置文件 (`source ~/.zshrc`) |
| `cl` | 无 | 清屏 (`clear`) |
| `l` | 无 | 若已安装 `joshuto` 则启动终端文件管理器 |
| `pcat` | `<file>` | 语法高亮查看代码文件 (`pygmentize -g`) |
| `tb` | `[logdir] [port]` | 启动 TensorBoard |
| `startvpn` / `stopvpn` | `[socks] [http] [https]` | 一键开启/关闭当前终端的代理环境变量 |
| `dockeradd` | `[user]` | 将用户加入 `docker` 用户组实现免 `sudo` 运行 Docker |
| `uview` | `[file.bam]` | 使用 `samtools` 快捷查看 `.bam` 文件 |
| `icloudfix` | 无 | macOS 专用：重启 `bird` 与 `cloudd` 解决 iCloud 同步卡死 |

---

## 5. `ohmytool` 一键安装目录

直接运行 `ohmytool` 即可按 10 大分类浏览，或进入 **`all`** 分类按 `/` 模糊检索任意安装器。所有 Docker 类工具自动兼容 `docker compose` (v2) 与 `docker-compose` (v1)，且不会改变你的当前工作目录。

| 分类 | 命令 | 说明 |
| --- | --- | --- |
| **AI Coding Tools** | `install_aicoding` | 检测、安装与更新 Claude Code、Codex、Cursor CLI、Grok Build、Antigravity CLI、Pi agent |
| | `install_herdr` | 安装 Herdr 编码 Agent 终端运行环境 |
| **Essential Tools** | `install_base` | 多选一键安装 `autojump`、`fzf`、`trzsz`、`safe-rm` |
| | `new_vps_help` | 新服务器初始化推荐顺序指南 |
| **Development Tools** | `install_discard_vim` | 安装 `rmate`，在远程服务器用本地 VS Code / Sublime 编辑文件 |
| | `install_autojump` | 安装智能目录跳转 `j` |
| | `install_fzf` | 安装命令行模糊搜索与交互式 `cd` |
| | `install_joshuto` | 安装 Rust 编写的现代终端文件管理器 (`l`) |
| | `install_spacevim` | 安装增强版 Vim / SpaceVim |
| | `install_htop_wo_sudo` | 无 root 权限安装 `htop` 进程监控 |
| **Infrastructure** | `install_docker` | 安装 Docker Engine、Compose 插件与可选 NVIDIA GPU 工具包（Ubuntu） |
| | `install_nginxproxy` | 部署 Nginx Proxy Manager（自动 SSL 证书与可视化反代） |
| | `install_frp` | 交互生成配置并部署 FRP 服务端 (`frps`) 或客户端 (`frpc`) |
| **Network & Proxy** | `install_vpn` | Docker 部署 Clash 代理服务（Linux） |
| | `install_xui` | 海外服务器部署 X-UI 面板 |
| | `install_xrayr` | 海外服务器部署 XrayR |
| | `install_buildvpn` | 旧版 Trojan 脚本（推荐使用 `install_xui`） |
| **File Management** | `install_trzsz` | 安装终端文件传输工具 (`trz` / `tsz`) |
| | `install_tssh` | 安装支持分组检索与拖拽传输的 SSH 客户端 |
| | `install_safe_rm` | 安装安全回收站 (`del` / `delf` / `empty_trash`) |
| **Web Applications** | `install_homeweb` | 部署 HomeWeb 个人主页 |
| | `install_newtab` | 部署 NewTab 浏览器起始页 |
| | `install_deepl` | Docker 部署 DeepL 翻译服务 |
| | `install_chatgpt` | 部署 ChatGPT Web 界面 |
| **Storage & Media** | `install_cloudreve` | 部署 Cloudreve 私有云盘 |
| | `install_qbittorrent` | 部署 qBittorrent（Docker 或 Seedbox） |
| | `install_jellyfin` | 部署 Jellyfin 私人影视库 |
| | `install_image` | 部署 Lsky-Pro 兰空图床 |
| **Productivity & Monitoring** | `install_overleaf` | 一键生成配置部署开源 Overleaf 协作平台 |
| | `install_copypaste` | 部署 MicroBin 加密文本分享服务 |
| | `install_serverstatus` | 部署 Ward 单机状态监控面板（端口 4000） |
| | `install_webmonitor` | 部署 WebMonitor 网页变动监控 |
| | `install_vncdocker` | 部署网页版 Ubuntu VNC 远程桌面 |
| **System & Research** | `install_PBShelper` | 安装 HPC / NSCC 集群 PBS 作业助手 |
| | `install_server-administration` | 安装服务器管理员常用工具集 |
| | `install_samtools` | 一键安装生信工具 `samtools`（支持 Conda / Homebrew / APT） |
| | `install_colorls` | 安装图标高亮版 `ls`（需 Ruby >= 2.6） |

---

## 6. 个性化配置与环境变量

你可以在 `~/.zshrc` 中设置以下变量来定制 GCR 行为（建议将个人环境变量集中写入独立文件如 `~/.myenv.zsh`，再在 `~/.zshrc` 中 `source ~/.myenv.zsh`）：

| 变量名 | 默认值 | 说明 |
| --- | --- | --- |
| `SHOW_GCR_INFO` | `false` | 设为 `true` 时每次打开终端自动显示 GCR 欢迎信息与速查 |
| `CHECK_GCR_UPDATE` | `true` | 后台静默检查更新（绝不阻塞终端启动）；设为 `false` 可关闭 |
| `AUTO_GCR_UPDATE` | `false` | 设为 `true` 时检测到新版在后台自动静默升级 |
| `SAFE_RM_TRASH` | `$HOME/.Trash` | `safe-rm` 回收站目录路径 |
| `RmatePort` | `52698` | `code` 远程文件编辑转发端口 |
| `JupyterPort` | 空（默认询问 `8888`） | `jp` 命令默认监听端口 |
| `TensorboardPort` | 空 | `tb` 命令默认监听端口 |
| `GCR_NO_ANIM` | `0` | 设为 `1` 关闭 Logo 扫光与加载动画 |
| `NO_COLOR` | 空 | 设置任意非空值即可关闭全部终端彩色输出 |
| `CODEX_HOME` | `$HOME/.codex` | `cx_init` 写入 Codex 配置的目录 |
| `PI_CODING_AGENT_DIR` | `$HOME/.pi/agent` | `pi_init` 写入 Pi 配置的目录 |
| `HERDR_INSTALL_DIR` | `$HOME/.local/bin` | `install_herdr` 安装目录 |

---

## 7. 常见问题

**Q1：终端里的图标显示成方框或问号怎么办？**  
请在本地终端（iTerm2、Ghostty、WezTerm、Tabby、VS Code 等）安装并启用任意 **Nerd Font**（推荐 `MesloLGS NF` 或 `JetBrainsMono Nerd Font`）。仓库内 `fonts/` 目录也附带了字体文件。

**Q2：提示 Git 状态信息不可用，或离线安装后提示符缺少 Git 分支状态？**  
为了保证弱网或离线时终端启动秒开，GCR 启动阶段绝不自动联网下载依赖。连网后手动运行一次：
```sh
gcr_repair_prompt
```
重启终端即可恢复完整 Powerlevel10k Git 提示符。

**Q3：之前在 `~/.bashrc` 里配置了很多环境变量，安装 GCR 后如何迁移？**  
原 `~/.zshrc` 备份保存在 `~/.zshrc.gcr-backup`。建议将原先 `~/.bashrc` 中自定义的 `export`、`alias` 整理进 `~/.custom.zsh`，然后在 `~/.zshrc` 末尾追加一行 `source ~/.custom.zsh`。

**Q4：GCR 这个名字有什么含义？**  
项目创立之初作者刚从微软离职，微软内部集群工具名为 GCR，念起来顺口便沿用了这个名字。
