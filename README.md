# JCW · Jiachen Workshop

**Windows x64** · [简体中文](#简体中文) · [English](#english) · [Releases](https://github.com/JiachenLiu1117/JCW/releases/latest)

## 简体中文

JCW 是独立开发的 Windows 编程工作台。一个 EXE 内置简体中文和 English，首次启动选择语言，以后可在设置中切换。它使用本地 Codex CLI 引擎，并非 OpenAI 官方应用。

### 安装与连接

1. 打开 [最新版本](https://github.com/JiachenLiu1117/JCW/releases/latest)，只下载 **JCW-版本号.exe**。无需单独安装 Python，无需下载 latest.json 或 Source code。
2. 在 Windows 10 或 11 x64 上运行。需要 .NET Framework 4.8。内置浏览器需要 [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)，Git 功能需要 [Git for Windows](https://gitforwindows.org/)。
3. 按 **Ctrl+K** 打开本地工具，或在输入框输入「打开项目」「打开浏览器」「启动记事本」。连接模型时，请在设置里使用自己的 API Key。分享程序只需复制 EXE，切勿分享密钥或用户数据目录。

### 使用指南

| 操作 | 快捷键或输入示例 |
| --- | --- |
| 本地命令菜单、隐藏侧栏 | Ctrl+K、Ctrl+B |
| 打开项目、查找项目文件 | Ctrl+O、Ctrl+P |
| 浏览网页、引用选区到草稿 | Ctrl+T、网页中的“引用选区” |
| 列出网页链接和按钮 | 网页操作 |
| 启动软件、读取 Windows 可访问控件 | 应用与窗口、电脑操作 |
| PowerShell 单次命令、版本管理 | Ctrl+J、Git |
| 查找对话内容、搜索最近任务 | Ctrl+F、Ctrl+Shift+F |
| 新任务、切换权限、推理强度 | Ctrl+N、切换到只读、推理强度 高 |
| 运行时排队下一条模型任务 | Ctrl+Enter，核对后加入队列 |
| 定时任务 | 每周一早上九点检查项目 |

**本地与联网**　工具菜单和已识别的界面指令默认在本地处理，不调用模型。自由输入由规则识别，普通任务会发送给模型。只做界面操作时可用 Ctrl+K。模型任务、AI 推荐和定时运行可能产生 API 费用。定时任务需要应用运行、已配置密钥且空闲。网页访问和更新需要网络。

**安全与更新**　只打开可信项目。终端使用当前 Windows 账户权限，独立于模型沙箱。电脑操作只支持 Windows 可访问控件，网页操作只列出支持的链接和按钮。首次使用新版和检测到更新时会弹出日志。点击下载后自动校验签名与文件完整性，重新打开生效。更新清单签名不等于 Windows 代码签名。

## English

JCW is an independent Windows coding workspace powered by a local Codex CLI engine. It is not an official OpenAI app. **One executable includes English and Simplified Chinese.** Pick a language on first launch or switch in Settings.

### Install and connect

1. Open the [latest release](https://github.com/JiachenLiu1117/JCW/releases/latest) and download only **JCW-version.exe**. Python is bundled. You can skip latest.json and the source archives.
2. Run on Windows 10 or 11 x64 with .NET Framework 4.8. The browser requires [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/). Git tools require [Git for Windows](https://gitforwindows.org/).
3. Press **Ctrl+K** to explore local tools. Try “open project”, “open browser” or “launch Notepad”. For AI tasks, enter your own API key in Settings. Share only the EXE. Keep keys and local app data private.

### Quick reference

| Action | Shortcut or example |
| --- | --- |
| Command menu, toggle sidebar | Ctrl+K, Ctrl+B |
| Open project, find files | Ctrl+O, Ctrl+P |
| Browse, quote a selection into your draft | Ctrl+T, Quote |
| List page links and buttons | Page actions |
| Launch apps, inspect accessible Windows controls | Apps, Computer use |
| Run a single PowerShell command, manage changes and worktrees | Ctrl+J, Git |
| Find in chat, search recent tasks | Ctrl+F, Ctrl+Shift+F |
| New task, permissions, reasoning | Ctrl+N, read only, effort high |
| Queue a follow-up during a run | Ctrl+Enter and confirm |
| Preview a schedule | Every Monday at 9 am check tests |

**Local controls and online services**　Local tools and recognized interface commands run without a model request. Free text is matched by rules. Regular prompts go to the model. Use Ctrl+K for explicit local controls. Model tasks, AI suggestions and scheduled runs can incur API fees. Schedules require an open, idle app with a configured key. Browsing and updates require network access.

**Safety and updates**　Open trusted projects only. The shell uses your Windows account outside the model sandbox. Desktop actions require accessible Windows controls. Page actions list supported links and buttons. Release notes remain open until dismissed. Click Download to verify and install an update, then reopen JCW. Release manifest signatures are separate from Windows code signing.
