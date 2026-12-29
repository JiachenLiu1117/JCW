# JCW · 更新日志 / Changelog

### Windows 3.0.26

#### 简体中文

- 对话内可编辑表格、切换 11 种图表、筛选与分组汇总。输入「本地报表」或直接粘贴 Excel 多列表格，无需模型。支持复制与导出 Excel、CSV、TSV、Markdown、JSON、PNG 和交互式 HTML。编辑副本保存在本机，不改原消息。

#### English

- Edit tables, switch between 11 chart types, filter and group data in chat. Type /report or paste a multi-column spreadsheet locally. Copy or export Excel, CSV, TSV, Markdown, JSON, PNG and interactive HTML. Local edits leave messages intact.

### Windows 3.0.25

#### 简体中文

- 明确要求持续执行的项目任务和巡检可在同一对话续跑。中间汇报不会直接标成任务完成。遇到人工停止、授权受限或重复无进展会停下并说明原因。新增累计推理用量，默认对支持的持续任务使用高推理，可手动调整。续跑按实际 API 用量计费。

#### English

- Explicit continuous tasks and inspections can continue in the same chat. Progress reports no longer imply success. Stops, denied access and repeated stalls end the run with a status. See cumulative reasoning usage. Supported continuous tasks default to high effort unless you choose another level. Extra turns incur API usage.

### Windows 3.0.24

#### 简体中文

- **定时任务**　在原对话输入「改成两小时」，正文会显示新的间隔和下次运行时间。「暂停定时」和「恢复定时」也有回执。普通追问立即发送，不会替换巡检指令。
- **内置浏览器**　按 Ctrl+L，输入网址直接打开，输入关键词后按回车使用 Google 搜索。搜索词会发送给 Google，无需模型调用。
- **升级**　Windows 3.0.1 及以上的 3.x 版本使用默认更新源时，会自动下载并校验此版本。看到「已安装 · 重启生效」后，退出 JCW 再打开。关闭窗口时选择最小化可保持定时任务运行。

#### English

- **Scheduled chats** — Type “change to 2 hours” in the original conversation. JCW replies with the new interval and next run. “Pause timer” and “resume timer” also show a reply. Ordinary follow-ups send immediately and leave the scheduled instructions intact.
- **Built-in browser** — Press Ctrl+L and enter a URL to open it directly. Enter keywords and press Enter to search Google. Search terms go to Google without a model call.
- **Updating** — Windows 3.x versions from 3.0.1 onward download and verify this release automatically on the default feed. When “Restart to apply” appears, quit and reopen JCW. Minimize instead of quitting to keep scheduled tasks running between updates.

### Windows 3.0.23

#### 简体中文

- 定时器直接挂在聊天正文下方，普通消息立即发送。定时执行复用同一条对话，忙时顺延，保留草稿和旧记录。

#### English

- Timers now live under the transcript. Chat normally, pause or edit the timer inline. Runs reuse the same thread, wait for busy turns and preserve drafts and history.

### Windows 3.0.22

#### 简体中文

- 巡检不再覆盖手动对话权限。可在任务和完整对话的权限菜单中确认后台权限，侧栏显示下次运行的权限。

#### English

- Scheduled runs preserve chat permissions. Set recurring access in the task or conversation menu and see the next run’s access in the sidebar.

### Windows 3.0.21

#### 简体中文

- 每个定时任务只保留一个侧栏入口。重复运行沿用同一对话，点任务查看最近结果和历史记录。恢复失败时报告错误，不重复建聊天。

#### English

- Recurring runs reuse one conversation under one sidebar entry. Open the schedule to see results and history. Resume errors are reported without creating duplicate chats.

### Windows 3.0.20

#### 简体中文

- 完全访问任务中输入「接管窗口」和目标，选择窗口并授权。支持视觉 API 截图、点击、拖动、滚动与导航键。Esc 或切换窗口停止。截图会发送到所选 API，按用量计费，可设置调用次数。

#### English

- Use /control in a full-access task. Select and authorize one window. Vision API actions include clicks, drags, scrolling and navigation keys. Esc or focus loss stops control. Screenshots go to your API. Usage charges and a configurable call limit apply.

### Windows 3.0.19

#### 简体中文

- 右键项目名，选择“从 Workshop 移除项目”。仅移除本机入口，共享和本地文件不变。项目菜单已取消文件夹删除功能。
- 原有对话显示在“聊天”下，重新添加相同路径后自动归组。删除任务只针对该条聊天。定时任务继续按原设置运行，如需停止请单独暂停。

#### English

- Right-click a project and choose Remove project from Workshop. Only the local shortcut is removed. Shared and local files remain intact. The project menu no longer offers folder deletion.
- Conversations remain under Chats. Reconnecting the same path regroups them. Deleting a task affects only that chat. Schedules retain their settings. Pause them separately if needed.

### Windows 3.0.18

#### 简体中文

右键左栏项目名或“管理 → 已移除”中的项目，选择“删除项目及本地文件…”，核对完整路径后点“移入回收站”。整个文件夹及其子目录将移入 Windows 回收站，同步盘可能同步删除。恢复文件请使用回收站。

#### English

Right-click a project in the sidebar or Manage → Removed. Choose Delete project and local files and check the full path before selecting Move to Recycle Bin. This includes all subfolders. Synced deletions can propagate. Restore files from the Windows Recycle Bin.

### Windows 3.0.17

#### 简体中文

左栏直接显示全部项目，包括空项目。点击项目名展开或收起，右键重命名或删除，点 + 在项目中新建任务。历史、并行和定时任务按项目分组。搜索临时展开结果，清空后恢复折叠状态。

#### English

The sidebar lists all projects, including empty folders. Click a name to expand or collapse, right-click to rename or remove, and use + to start a task. History, parallel tasks and schedules are grouped by project. Clearing search restores saved folds.

### Windows 3.0.16

#### 简体中文

- 点击“打开项目”旁的“管理”，直接删除或恢复项目。右键任务可分别选择“删除任务”和“删除项目（保留文件）”。
- 确认时显示完整路径。只隐藏对应路径的历史对话，暂停关联计划。磁盘文件、子目录和同名项目保留。临时聊天关闭后无法恢复。
- 在“管理 → 已移除”恢复项目，计划需手动启用。空项目和不可用路径也能管理。其他项目正在运行时仍可操作。

#### English

- Choose Manage beside Open project. Right-click a task to delete just the task or remove its project.
- Check the full path before confirming. Only matching chats are hidden and associated schedules paused. Files, nested projects and namesakes stay intact. Temporary chats cannot be recovered after closing.
- Restore projects under Manage → Removed. Resume schedules manually. Empty projects and offline paths can be managed while other projects run.

### Windows 3.0.15

#### 简体中文

- 确认和取消按钮在操作位置附近显示。按 Esc 取消，长说明可以滚动。
- 听写直接写入聊天框。再点麦克风保留文字，按 Esc 撤销本次听写。
- 左侧默认显示所有项目的历史任务。浏览器、设置和预览在右栏打开。
- 在聊天里输入“每天 09:30 检查项目”或“每半小时列出项目文件”。明确时间由本机解析，模糊时间可使用模型估算。请核对下次执行时间。保持 JCW 运行，最小化后仍可执行。
- 简单计算、定时提醒和项目顶层文件统计可在本机运行。输入“本地化统计”查看常用功能，“清除本机学习记录”重置。模型任务使用你自己的 API Key。
- 本次更新仅适用于 Windows x64。Mac 预览版保留在 2.10.0。

#### English

- Compact confirmations appear near the action. Press Esc to cancel and scroll for longer details.
- Dictate into the chat box. Click the microphone again to keep the text or press Esc to undo dictation.
- Task history includes all projects by default. The browser, settings and previews open alongside chat.
- Try “daily 09:30 check the project” or “every 30 minutes list project files”. JCW parses clear times locally and can ask the model to estimate vague times. Check the next run and keep JCW open or minimized.
- Basic arithmetic, reminders and top-level file reports can run locally. Type “local usage” to see frequent actions or “reset local usage” to clear the counters and time rules. Model tasks use your own API key.
- This update is for Windows x64. The Mac preview remains at 2.10.0.

### Windows 3.0.1

工作技能、WPS 模板、可选市场、输出偏好、按项目显示计划、JCW 标识与自动小版本更新。Mac 保持 2.10.0。

Work skills, WPS templates, market selection, style preferences, project-scoped schedules, revised JCW mark and automatic same-major updates. Mac remains at 2.10.0.


### [Windows 3.0.0](https://github.com/JiachenLiu1117/JCW/releases/tag/v3.0.0)

[下载 Windows x64 单文件版](https://github.com/JiachenLiu1117/JCW/releases/download/v3.0.0/JCW-3.0.0.exe) · [Mac 继续使用 2.10.0](https://github.com/JiachenLiu1117/JCW/releases/tag/v2.10.0)

- 新任务页把输入框放在中央。下方可以选择文件夹、切换默认目录或创建 Git 工作树。选择已有目录会保留草稿，权限重置为只读。
- 在设置中选择字体、对话字号（14–20）和缩放。Ctrl+B 收起侧栏，Ctrl+K 打开工具。滚动查看历史消息后可点向下箭头回到最新回复。
- 代码块可单独复制。点击聊天中的图片可缩放，蓝色文件链接定位到本地文件。默认图片格式为 PNG，保留已有设置。未指定子目录的下载放在下载文件夹下的 JCW 中。
- 这一版只升级 Windows。在应用内下载完整更新并重启即可。Mac 客户端保持原版。

### [Windows 3.0.0](https://github.com/JiachenLiu1117/JCW/releases/tag/v3.0.0)

[Download the Windows x64 executable](https://github.com/JiachenLiu1117/JCW/releases/download/v3.0.0/JCW-3.0.0.exe) · [Mac remains on 2.10.0](https://github.com/JiachenLiu1117/JCW/releases/tag/v2.10.0)

- Start in the centered composer and choose a folder, a default directory or a Git worktree. Selecting an existing folder keeps your draft and resets access to read-only.
- Settings now includes fonts, chat size (14–20) and zoom. Ctrl+B toggles the sidebar and Ctrl+K opens tools. Scroll back in a conversation and use the down arrow to return to the latest reply.
- Copy code blocks separately, zoom images and use blue file links to locate files. PNG is the default unless customized. Downloads without a subfolder go under Downloads/JCW.
- This is a Windows-only release. Download the full update in the app and restart.

## [2.10.0](https://github.com/JiachenLiu1117/JCW/releases/tag/v2.10.0)

- 试试「生成咖啡包装效果图，保存到下载/未命名文件夹/包装.png」。输入「图片保存在哪里」查看图库原件路径。「保存到下载/包装.webp」可本地转存。Windows 新版重复启动时唤起现有窗口，仍可并行执行任务。首次升级请退出所有旧版。Mac 可直接切换权限。未选项目时自动使用应用旁的 default 子目录，无法写入时回退到个人目录。
- Try “Generate a packaging mockup, save to Downloads/Design/Box.png”. Ask “Where is my image” for the gallery path or “Save image as Box.webp” to export locally. On Windows, quit older builds once. Reopening JCW then activates the running instance while parallel tasks remain available. Mac permission choices are available without picking a project. Unassigned tasks use separate folders under default beside the app, with a per-user fallback.


- 离线识别物体、点选、自动及手动拆层和背景修复。聊天显示本机图片与视频，支持本地链接、缩放和复制。新增 PNG、JPEG、WebP 选择和纯聊天流式显示。
- Offline detection, picking, automatic and manual layers, local background repair, inline media, local links, zoom, copy, selectable PNG/JPEG/WebP and streaming chat.
- 包含离线模型，需下载完整客户端。Mac 为未公证预览版，尚未实机验证。 / Full in-app update includes offline weights. Mac is an unnotarized preview without hardware testing.

## [2.9.9](https://github.com/JiachenLiu1117/JCW/releases/tag/v2.9.9)

- 新增本地设计画布、图层、手绘套索、矩形重绘、批量生图和品牌套图。自动模式首稿使用 Image 2，编辑使用 2.6 Flare。局部重绘会上传完整画板。请重建旧版图片计划。
- Local design canvas, layers, freehand lasso, region edits, batch generation and brand kits. Auto uses Image 2 for drafts and 2.6 Flare for edits. Region edits send the full artboard. Recreate earlier image schedules.
- 应用内下载完整更新并重启。图像 API 使用模拟测试，Mac 为未公证预览版，尚未实机验证。 / Full in-app download and restart. Mock image API tests. Mac is an unnotarized preview without hardware testing.

## [2.9.8](https://github.com/JiachenLiu1117/JCW/releases/tag/v2.9.8)

- 对话生图、改图、看图、本机图库和可定时执行的工作流。新增 Git 工作树、可选项目文件夹和计划状态颜色。Windows 区分单任务删除和批量归档，移除当前项目后可继续新建任务。Mac 可恢复最近移除的项目。
- Create, edit and analyze images, browse a local gallery and schedule reusable workflows. Choose folders, start Git worktrees and identify schedule states by color. Windows separates task deletion from bulk archive and handles an empty project list. Mac can restore the last removed project.
- 通过应用内更新下载完整客户端并重启。Mac 未公证，未做实机验证。 / Download and restart in-app. Mac is an unnotarized preview without on-device testing.

## [2.9.7](https://github.com/JiachenLiu1117/JCW/releases/tag/v2.9.7)

- Mac 纯聊天刷新代理、使用新连接和流式接收。检测网络无需密钥，刷新模型会标记账号未列出的选项。双端聊天断线保留草稿，提交状态不明时不自动重发。
- Mac chat refreshes proxy settings, opens fresh connections and receives streamed responses. Test connectivity without a key or refresh account models. Both clients retain drafts on disconnect and avoid replay when delivery is uncertain.
- Mac 为未公证预览版，尚未在 Mac 实机验证。 / Mac is an unnotarized preview, not tested on Mac hardware.

## [2.9.6](https://github.com/JiachenLiu1117/JCW/releases/tag/v2.9.6)

- 运行时新建独立任务。最多四条计划并行。内置电脑操作增加边缘提示、JCW 标记和执行前 Esc 取消。Windows 可同步更新固定入口 JCW.exe。
- Start a separate task while running. Up to four concurrent schedules. Built-in desktop actions show a glowing edge and a JCW marker with Esc cancellation before dispatch. Windows supports refreshing a fixed JCW.exe.
- Mac 为未公证预览版，尚未在 Mac 实机验证。 / Mac is an unnotarized preview, not tested on Mac hardware.

## [2.9.5](https://github.com/JiachenLiu1117/JCW/releases/tag/v2.9.5)

- 补齐当前任务的右键删除入口，增加 ⋯ 菜单。关闭窗口最小化。支持用对话创建和管理计划、按名称调用插件与技能。交互审批可选一次、两小时或完全访问。每条计划可单独确认持久完全访问，默认只读。
- Right-click or use ⋯ to delete tasks. Closing minimizes JCW. Create and manage schedules and invoke tools by name from chat. Choose one-time, two-hour or full access approvals. Each schedule can receive persistent full access after confirmation and defaults to read-only.
- Mac 为未公证预览版，尚未在 Mac 实机验证。 / Mac is an unnotarized preview, not tested on Mac hardware.

## [2.9.4](https://github.com/JiachenLiu1117/JCW/releases/tag/v2.9.4)

- Mac 侧栏显示版本与检查结果，支持手动检查、失败重试和 GitHub 备用下载入口。只读位置尝试改装到个人应用程序目录。安装后可以重启新版，确认启动后再退出旧版。Windows 同步发布，沿用现有安装流程。
- Mac adds visible version and status, manual checks, automatic retries, a backup GitHub route and a user Applications fallback. Restart waits for the new copy to confirm launch. Windows ships with the existing installer.

## [2.9.3](https://github.com/JiachenLiu1117/JCW/releases/tag/v2.9.3)

- Mac 读取 macOS 手动配置的 HTTPS 代理。聊天、模型列表和项目任务使用相同的代理选择逻辑。设置中新增不带密钥的网络检测，连接错误区分域名解析、证书和超时。Windows 同版发布，沿用原有网络逻辑。
- Mac reads manually configured HTTPS proxy settings for chat, model discovery and project tasks. Settings includes a key-free network check with clearer DNS, TLS and connection errors. Windows ships with its existing network behavior.

## [2.9.2](https://github.com/JiachenLiu1117/JCW/releases/tag/v2.9.2)

### 简体中文

- Mac 新增原位自动安装。点击下载、验证签名和版本，安装后退出重开。若安装后校验未通过，尝试回滚。旧版首次需解压打开新版，检测到匹配的旧版后点「安装到原位置」。
- 增加原生通信通道、启动连接检查和分来源的错误提示。Mac 仍为未公证的预览版，未经 Mac 实机验证。Windows 同版发布，沿用已有安装流程。

### English

- Mac updates now install in place on Download. Quit and reopen after verification. Failed post-install verification triggers rollback. Older clients must first open the extracted new app and choose Install in place when offered.
- Native communication bridge, connection probe and clearer errors. Mac remains an unnotarized preview without on-device testing. Windows ships alongside with its existing installer.

## [2.9.1](https://github.com/JiachenLiu1117/JCW/releases/tag/v2.9.1)

### 简体中文

- 双端可在输入框下切换模型并记住选择。设置内可验证 OpenAI Key 并获取模型。
- Mac 纯聊天与 Windows 使用相同的 Responses 接口。项目模式使用 HTTP，避免 WebSocket 重连。空响应和接口错误会提示并恢复草稿。
- Mac 增加本地工具、推理滑块、文件查找、浏览器、应用启动、项目交接、只读队列与定时任务。尚未在 Mac 实机测试或经 Apple 公证。
- 签名数据包在应用内更新模型预设、指令别名和模板。程序升级仍需安装包。

### English

- Both apps offer direct model selection, selection persistence and OpenAI model discovery.
- Mac chat uses Responses, matching Windows. Project mode uses HTTP to avoid WebSocket retries. Empty replies and request errors restore the draft.
- The Mac preview adds local tools, reasoning slider, file lookup, browser, app launching, handoffs, read-only queue and schedules. Not Apple notarized or tested on a Mac.
- Signed data packs update presets, aliases and templates in-app. Code upgrades still require packages.

## [2.9.0](https://github.com/JiachenLiu1117/JCW/releases/tag/v2.9.0)

### macOS · Universal Preview

- 简体中文和 English 内置于同一个通用包。新增 OpenAI 聊天、项目权限、本地快捷操作、交接 MD 和独立签名更新清单。仅本地签名，未经 Apple 公证及 Mac 实机测试。下载更新后需手动替换。
- One bilingual app for Intel and Apple silicon. Includes OpenAI chat, project permissions, local actions, Markdown handoff and a signed macOS update feed. Ad hoc signed, not notarized or tested on a Mac. Replace the app manually after downloading.
- JCW-2.9.0-macOS.zip SHA-256 `2E757077DC3C0A9AA85354CA3D67B7140631EC4958ED803EC26B72664EF732BB`

### Windows x64

### 简体中文

- 长对话会提示生成 Markdown 交接文件。按 **Ctrl+Shift+H** 可随时预览，本地整理不消耗模型 Token。
- 可编辑摘录、保存文件并开启新聊天。新草稿不会自动发送。按 **Ctrl+K** 可重新载入交接文件或找回本窗口交接前的纯聊天。
- 包含 2.8 的长期任务功能，可关联项目交接文件、查看资源、保存进度和在重新打开后接续同一会话。只跟踪本地资源不调用模型。

### English

- Long chats prompt you to create a Markdown handoff. Press **Ctrl+Shift+H** to preview excerpts locally without consuming model tokens.
- Edit, save and start a fresh chat. Sending the draft is a separate step. **Ctrl+K** lets you reload a handoff or restore previous temporary chats in the same window.
- Includes the long-task features introduced in 2.8. Connect project handoffs, inspect resources, save checkpoints and resume the same thread across launches. Local monitoring makes no model requests.

## [2.7.0](https://github.com/JiachenLiu1117/JCW/releases/tag/v2.7.0)

- 单个双语程序，新增本地命令菜单、内置浏览器、应用与窗口、文件搜索、Git 工作树、终端和任务队列。
- One bilingual executable with local commands, a tabbed browser, app controls, file search, Git worktrees, a shell and queued tasks.

## [2.6.0](https://github.com/JiachenLiu1117/JCW/releases/tag/v2.6.0)

- 中英文界面、本地指令、启动检查更新、签名清单和内置 Python 更新组件。
- Chinese and English interfaces, local commands, startup update checks, a signed manifest and a bundled Python updater.
