# JCW · Jiachen Workshop

**Windows x64 · 3.0.0   /   macOS Universal Preview · 2.10.0** · [更新日志 / Changelog](CHANGELOG.md) · [简体中文](#简体中文) · [English](#english) · [Releases](https://github.com/JiachenLiu1117/JCW/releases/latest)

- 试试「生成咖啡包装效果图，保存到下载/未命名文件夹/包装.png」。输入「图片保存在哪里」查看图库原件路径。「保存到下载/包装.webp」可本地转存。Windows 新版重复启动时唤起现有窗口，仍可并行执行任务。首次升级请退出所有旧版。Mac 可直接切换权限。未选项目时自动使用应用旁的 default 子目录，无法写入时回退到个人目录。
- Try “Generate a packaging mockup, save to Downloads/Design/Box.png”. Ask “Where is my image” for the gallery path or “Save image as Box.webp” to export locally. On Windows, quit older builds once. Reopening JCW then activates the running instance while parallel tasks remain available. Mac permission choices are available without picking a project. Unassigned tasks use separate folders under default beside the app, with a per-user fallback.


## 简体中文

### [Windows 3.0.0](https://github.com/JiachenLiu1117/JCW/releases/tag/v3.0.0)

[下载 Windows x64 单文件版](https://github.com/JiachenLiu1117/JCW/releases/download/v3.0.0/JCW-3.0.0.exe) · [Mac 继续使用 2.10.0](https://github.com/JiachenLiu1117/JCW/releases/tag/v2.10.0)

- 新任务页把输入框放在中央。下方可以选择文件夹、切换默认目录或创建 Git 工作树。选择已有目录会保留草稿，权限重置为只读。
- 在设置中选择字体、对话字号（14–20）和缩放。Ctrl+B 收起侧栏，Ctrl+K 打开工具。滚动查看历史消息后可点向下箭头回到最新回复。
- 代码块可单独复制。点击聊天中的图片可缩放，蓝色文件链接定位到本地文件。默认图片格式为 PNG，保留已有设置。未指定子目录的下载放在下载文件夹下的 JCW 中。
- 这一版只升级 Windows。在应用内下载完整更新并重启即可。Mac 客户端保持原版。

### 2.10.0 · 本地拆层、媒体与流式聊天

1. 拖入或粘贴 PNG、JPEG 或 WebP，输入 `拆分图层`。也可在「打开画布」中导入，选择图片图层，点击「识别物体」「自动拆层」或「点选抠图」。结果保留隐藏原图，前景可以单独移动，背景从周边像素推算。离线检测覆盖常见物体，复杂场景、细发和遮挡可能分错。可以用套索或矩形圈选，点击「选区拆层」手动修正。
2. `智能补全背景` 使用本机算法。画布内可选中区域点击「本地补全背景」。无选区时尝试自动移除识别出的前景。需要生成新细节时使用「选区重绘」，确认后会将整张画板与蒙版交给 OpenAI，按使用量计费。
3. 输入 `图片格式 JPEG`、`图片格式 PNG` 或 `图片格式 WebP`，也可以在画布右侧选择。设置对后续生成和画布导出生效。JPEG 透明区域铺白底。图库图片下方有本地路径，点击可定位文件。复制链接只适用于本机。
4. 输入 `查看图片` 或 `查看视频`，也可拖入媒体。点击图片放大，滚轮缩放。视频需要系统解码支持，优先使用 H.264 MP4。Mac 媒体预览会在应用目录保存本地副本，单个文件上限 512 MB。外部媒体链接需主动打开。纯聊天收到首段文字即可显示，保留模型和推理设置。
5. 输入 `第三方许可` 查看离线组件声明。识别基于 [TensorFlow.js COCO-SSD](https://github.com/tensorflow/tfjs-models/tree/master/coco-ssd)。此版本包含离线权重，需要应用内下载完整更新并重启。旧版图片计划如提示配置变化，请重新建立。

### 2.9.9 · 设计画布

- 输入 `打开画布`，或点击图库图片下方的「画布」。导入 PNG、JPEG 或已保存的 .jcw 工程。用滚轮缩放，拖空白平移，拖图层右下角缩放。画板外可以放素材，导出 PNG 只包含画板内区域。
- 在画布下方输入 `添加文字 夏日`、`自动排版` 或 `提取配色`。图层、撤销、排版、配色和导出均在本地运行。点击「保存工程」将含图片的工程文件写入下载目录，文件上限约 21 MB，关闭前请手动保存。
- 「选区重绘」拖出矩形，「套索」手动圈出要修改的部分。批准后会将**整个画板和蒙版**发送到 OpenAI。仅在本地把返回图的选区合入新图层，原图层保留。自动拆层使用单独的本地操作。
- 默认自动模式使用 GPT Image 2 生成首稿，带参考图的编辑和快速修改使用 GPT Image 2.6 Flare。手动选过模型的用户可输入 `图片模型 自动` 恢复自动模式。请为旧版图片计划重新确认配置并重建计划。模型可用性以账号为准。
- 对话输入 `批量生图 3 张 雪山`（1–8 张）或 `品牌套图 黑白咖啡品牌`（标志、海报、包装、社交卡片，共 4 次调用）。每次模型请求均可能计费，取消不能撤销已提交的费用。无需 Lovart 或 Google 凭证。

### 2.9.8 · 图片、工作流和独立任务

直接在对话框输入下列命令。输入「图片功能」或「工作流列表」可查看示例。

| 想做什么 | 输入示例 |
| --- | --- |
| 生成和继续编辑 | `生成图片 一座雪山，黑白摄影`，然后输入 `编辑图片 改成黄昏` |
| 参考图和识图 | 拖入或粘贴 PNG / JPEG，输入 `编辑图片 去掉背景杂物` 或 `分析图片 提取文字` |
| 设置和历史 | `图片模型`、`图片尺寸 横版`、`图片质量 高`、`图库`、`图库 2`。点击图片预览，下载到 Downloads |
| 保存模板 | `创建工作流 海报：文字 写一句{输入}广告语 → 生成图片 简洁海报，标题{上一步} → 导出图片` |
| 运行和计划 | `运行工作流 海报：咖啡`、`每天 09:00 运行工作流 海报：咖啡` |
| 管理模板 | `查看工作流 海报`、`删除工作流 海报` |

- 工作流最多 16 步，支持文字、生图、编辑、分析图片、导出图片和保存文本。模板、图库和导出在本机处理。图片保存在本机图库，移除聊天不会清空图库。最多 4 张参考图，合计不超过 20 MB。
- 批准后，模型步骤会向 OpenAI 发送相应提示和图片并按用量计费。可用模型以账户权限为准，可输入 `图片模型 gpt-image-2.6-flare` 切换。定时执行按每次批准的配置运行，模板或模型配置变动后需重建计划。失败前完成的步骤可能已计费。
- 右键「新建任务」选择项目文件夹或工作树。输入「工作树模式」可选择存放目录，从当前 Git 仓库的 HEAD 创建单独分支，未提交的改动不会复制。需要 Git 和至少一次提交。
- 删除单条任务时请右键该任务。移除项目会影响同一目录下的关联对话。Windows 从「项目管理 → 已归档」恢复，Mac 输入「恢复项目」恢复最近移除的项目。恢复后检查暂停的计划。计划列表以颜色和文字区分状态。
- 2.10.0 增加了执行代码，需在应用内下载完整客户端并重启一次。Mac 是未公证预览版，尚未在 Mac 实机测试。

### Mac 聊天连接中断

- 「unexpected EOF」表示连接提前结束。打开设置，先点「检测网络（不使用密钥）」，再点「验证并获取模型」。前者只测试网络，后者会向 OpenAI 发送密钥以查询模型，不会提交对话。模型列表不保证每个模型都支持当前请求。
- 2.10.0 的 Mac 纯聊天会刷新系统代理，使用新的 HTTP/1.1 连接接收流式响应，收到文字片段时开始显示。仅在请求尚未交给连接且连接提前断开时自动再试一次。发送后断线保留草稿，手动重发可能再次计费。
- 可在对话中输入「检测网络」或「刷新模型」。支持系统手动 HTTPS 代理和单独设置的 SOCKS 代理，暂不解析 PAC 自动代理脚本。

### 并行任务与电脑操作

- 正在运行时点击「新建任务」。Windows 也可按 Ctrl+N 打开独立任务窗口，Mac 可在左侧切换并行对话。输入「并行任务」也能新开任务。不同任务的审批和停止操作相互独立。避免让多个写入任务同时修改同一个文件。
- 最多并行运行四条到期计划。同一条计划未结束时不重复启动。并行模型请求分别计费，接口限额仍适用。
- 内置电脑操作显示发光边框和 JCW 标记，不移动系统鼠标。Windows 控件及网页点击会标出目标位置。Mac 在内置浏览器打开页面、启动应用或打开文件夹和终端前显示提示。看到提示可按 Esc 取消尚未发出的操作。无法撤销已提交的点击，无法覆盖第三方脚本自行发出的操作。
- Windows 建议将单文件保存为固定位置的 JCW.exe，桌面和任务栏均指向它。该入口启动时检查本机已验证更新，新版启动后会尝试同步原文件。原目录不可写或文件被占用时，可继续通过本机缓存启动新版。Mac 在可写位置更新同一个 JCW.app。

### 2.10.0 · 对话、后台和权限

- 直接输入「创建计划，每天九点检查项目」「每隔十分钟检查项目」「查看计划」「暂停计划 1」「恢复计划 1」「删除计划 1」。按本机时间执行。识别和管理指令在本地完成，模型执行消耗 API 额度。
- 计划默认只读。输入「计划 1 改为完全访问」并核对项目和任务，或创建时选择完全访问。每次执行都能以当前用户权限运行命令、联网、读写或删除项目外文件。授权重启后保留。用「计划 1 改为只读」撤销后续授权。请仅授权可信项目。正在进行的操作请另行停止。
- 可写项目交互审批提供拒绝、批准一次、本次两小时内始终批准、完全访问。两小时授权限当前项目对话，可输入「撤销授权」。交互授权不会自动授予定时任务。
- 「插件与技能」查看目录，「使用技能 名称 任务内容」「后台使用插件 名称 任务内容」按名称匹配已启用的工具。名称与任务之间请加空格。工具的安装、登录及实际可用性取决于引擎。Mac 仅列举已启用项，Windows 可管理市场。
- 右键任务或点 ⋯ 选择「删除任务」，保留项目文件。Mac 同时移除该对话的关联计划。关窗最小化，Windows 从托盘右键退出，Mac 按 ⌘Q。应用退出、电脑休眠或缺少可用密钥时不能运行模型任务。Mac 重启后需重新填写密钥。

**切换模型**　直接点输入框下的模型名，在下拉列表选择。打开设置，输入自己的 OpenAI API Key 并点“验证并获取模型”，可刷新当前账号的候选模型。预设列表不代表账号权限。选择不发聊天请求，使用模型才会计费。

**本地操作与小更新**　打开项目、设置、搜索、交接文件、换模型等已识别的界面操作由本机处理。输入“仅本地操作”可防止未识别的指令发给模型，输入“恢复自动模式”退出。应用定期从 GitHub 检查签名数据包，更新候选模型、指令别名和快捷模板，无需替换主程序。程序代码变更和首次升级至 2.10.0 仍需安装包。两个平台同批发布，各自检查清单，不同步私人聊天、文件和密钥。

### macOS 预览版 · Apple 芯片和 Intel

[下载 JCW 2.10.0 通用包](https://github.com/JiachenLiu1117/JCW/releases/download/v2.10.0/JCW-2.10.0-macOS.zip)，适用于 macOS 14 及以上。首次安装时将 JCW.app 放入可写的“应用程序”目录。**仅有本地签名，未经 Apple 公证，尚未在 Mac 实机验证，系统可能阻止打开。** 请遵循 [Apple 安全提示](https://support.apple.com/zh-cn/102445)。

- 首次启动选择语言并输入自己的 OpenAI 官方 API Key。密钥只在本次运行中使用。聊天记录以明文保存在本机 ~/Library/Application Support/JCW。发送内容及任务所需上下文会提交给 OpenAI。
- 输入“打开项目”“新聊天”“打开设置”“生成交接 MD”等可在本地操作。右键移除项目会删除关联聊天，保留磁盘文件。交接 MD 是最近对话摘录，保存在下载目录，分享前请检查内容。
- 仅聊天直接连接 OpenAI。项目默认只读，可授权写入。首次项目任务从 npm 下载并校验对应架构的 Codex CLI 0.130.0。仅对信任的项目授权。
- **更新**　2.10.0 在侧栏显示版本和检查状态。启动时及每 6 小时自动检查，失败时尝试备用 GitHub 接口并自动重试。没有新版时也可点「检查更新」。点击「下载并安装」后校验并安装，再点「立即重启」。新版确认启动后旧进程才会退出。重启前请结束正在执行的任务。
- 原位置只读时尝试安装到个人 ~/Applications。若路径变化，请按弹窗中的实际位置打开新版。目录权限、系统安全检查或网络仍可能阻止安装。2.9.2 的手动检查按钮有缺陷，启动检查仍可运行。旧版收不到提示时可用上方链接。
- **从 2.9.0 至 2.9.3 过渡**　2.9.0 和 2.9.1 只能下载 ZIP。若无法在应用内安装，退出旧版，在“下载”中解压并打开新版。检测到 /Applications 或 ~/Applications 下匹配的旧版 JCW.app 后，按「安装到原位置」。应用会重新下载签名包、校验并安装。重开原位置的应用即可。
- **联网检测**　在设置中点击「检测网络（不使用密钥）」。检测仅访问 OpenAI 模型列表，不发送密钥或消息。Mac 可读取系统手动设置的 HTTPS 代理，暂不支持 PAC 脚本。连接超时请检查 DNS 和网络策略。
- **出现 Load failed**　旧版可使用上面的直链。新版优先走原生通信，启动时检测连接。若出现错误，请区分本地连接、GitHub 更新和 OpenAI 接口提示。无需在错误报告中提供密钥。
- ⌘K 打开工具。输入“打开浏览器 https://example.com”“启动 Safari”“Git”“查找文件 README”“接入当前项目长期任务”“继续长期任务”。长期任务通过关联的 MD 和本地聊天接续。仅在你发送草稿后调用模型。普通聊天最多带最近 4 条历史，每条最多 1500 字符，项目模式保留最近部分上下文。
- ⌘Enter 打开任务入队确认。“每天九点检查项目”会先让你确认。模型任务使用额度，需要应用运行且密钥可用。到期未运行的重复任务在下次满足条件时合并执行一次。
- 下方其余说明适用于 Windows。Mac 目前支持独立网页窗口、应用启动和文本附件。尚无 Windows 版的网页控件操作、原生语音、第三方接口、图片/PDF 上传及完整长期任务自动执行。

### Windows x64

JCW 是独立开发的 Windows 编程工作台。一个 EXE 内置简体中文和 English，首次启动选择语言，以后可在设置中切换。它使用本地 Codex CLI 引擎，并非 OpenAI 官方应用。

### 安装与连接

1. 打开 [最新版本](https://github.com/JiachenLiu1117/JCW/releases/latest)，只下载 **JCW-版本号.exe**。无需单独安装 Python，无需下载 latest.json 或 Source code。
2. 在 Windows 10 或 11 x64 上运行。需要 .NET Framework 4.8。内置浏览器需要 [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)，Git 功能需要 [Git for Windows](https://gitforwindows.org/)。
3. 按 **Ctrl+K** 打开本地工具，或在输入框输入「打开项目」「打开浏览器」「启动记事本」。连接模型时，请在设置里使用自己的 API Key。分享程序只需复制 EXE，切勿分享密钥或用户数据目录。

### 2.10.0 · 用交接 MD 开新聊天

1. 按 **Ctrl+Shift+H** 或输入「生成交接 MD」。JCW 在本机提取目标、最近要求、答复片段、文件路径和待办，不调用模型。
2. 核对遗漏、敏感信息和下一步。可只保存 Markdown，也可选择「保存并开新聊天」。新聊天只载入交接文字作为草稿，由你决定何时发送。发送后仍按模型用量计费。
3. 按 **Ctrl+K** 搜索「载入交接 MD」可再次使用文件。原项目对话保留在历史中。纯聊天可在同一窗口通过「交接前的纯聊天」恢复，关窗后清空。

当引擎报告上下文已用约 65%、已发生压缩，或对话累计 12 条用户消息、约 2 万字符、涉及 12 个文件时，JCW 会提示交接。摘要采用本地摘录，请先检查内容。

### 长期任务与升级

- 输入「接入当前项目长期任务」关联项目根目录的交接文件，输入「长期任务状态」查看进度。仅本地跟踪不调用模型，另行启动的模型任务会计费，需应用运行、空闲且密钥可用。
- 默认在启动时及每 6 小时检查更新。发现新版会显示更新日志并点亮下载按钮。点击下载后自动校验并安装，关闭并重新打开 JCW 生效。日志需手动关闭。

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

### [Windows 3.0.0](https://github.com/JiachenLiu1117/JCW/releases/tag/v3.0.0)

[Download the Windows x64 executable](https://github.com/JiachenLiu1117/JCW/releases/download/v3.0.0/JCW-3.0.0.exe) · [Mac remains on 2.10.0](https://github.com/JiachenLiu1117/JCW/releases/tag/v2.10.0)

- Start in the centered composer and choose a folder, a default directory or a Git worktree. Selecting an existing folder keeps your draft and resets access to read-only.
- Settings now includes fonts, chat size (14–20) and zoom. Ctrl+B toggles the sidebar and Ctrl+K opens tools. Scroll back in a conversation and use the down arrow to return to the latest reply.
- Copy code blocks separately, zoom images and use blue file links to locate files. PNG is the default unless customized. Downloads without a subfolder go under Downloads/JCW.
- This is a Windows-only release. Download the full update in the app and restart.

### 2.10.0 · Local layers, media and streaming chat

1. Drop or paste a PNG, JPEG or WebP and type `Split layers`. Alternatively, open the canvas, import an image and use Detect, Split or Pick. Move foreground layers independently and retain the hidden original. Detection covers common objects. Hair, occlusions and busy scenes may require manual lasso or rectangle selection and Cut.
2. `Fill background` estimates missing pixels locally. In the canvas, use Repair selection. Without a selection it attempts to remove detected foreground objects. AI region edits send the full artboard and mask to OpenAI after approval and may incur charges.
3. Type `Image format JPEG`, `Image format PNG` or `Image format WebP` or select a format in the canvas. Applies to subsequent generations and canvas exports. JPEG flattens transparency onto white. Click the local path under a gallery image to reveal the file. Local links only work on that computer.
4. Type `View image` or `View video` or drop files into chat. Click an image and use the wheel to zoom. Video support depends on installed codecs. H.264 MP4 is recommended. Mac media imports store local copies up to 512 MB each. External media links open on request. Chat displays incoming text without changing your model or reasoning settings.
5. Type `Third party notices` for component licenses. Detection uses [TensorFlow.js COCO-SSD](https://github.com/tensorflow/tfjs-models/tree/master/coco-ssd). This version includes offline weights and needs a full in-app download and restart. Recreate earlier image schedules if you see a configuration change warning.

### 2.9.9 · Design canvas

- Type `Open canvas` or click Canvas below a gallery image. Import PNG, JPEG or .jcw files. Scroll to zoom, drag empty space to pan and resize layers from the bottom right corner. Only the artboard is exported to PNG.
- Type `Add text Summer`, `Grid` or `Palette` inside the canvas. Layers, undo, layout, color extraction and exports run locally. Save project writes a .jcw file with embedded images to Downloads. Save manually before closing. Project limit is around 21 MB.
- Draw a rectangle or use the freehand lasso. Once approved, **the entire artboard and mask** go to OpenAI. Local compositing preserves pixels outside the selection in the new layer. Original layers remain editable. Use Split for local separation.
- Auto uses GPT Image 2 for initial generations and GPT Image 2.6 Flare for reference edits. Type `Image model auto` to clear a manual override. Recreate existing image schedules to approve the model changes. Access depends on your account.
- Try `Batch images 3 snowy peaks` (1–8) or `Brand kit monochrome coffee` (logo, poster, packaging and social card, four calls). Model requests may incur charges even if cancelled. No Lovart or Google account required.

### 2.9.8 · Images, workflows and isolated tasks

Type commands directly in chat. Ask for `Image help` or `Workflows` for examples.

| Task | Example |
| --- | --- |
| Create and revise | `Generate image Snowy mountains in monochrome` then `Edit image Change to dusk` |
| References and vision | Drop or paste PNG / JPEG files. Type `Edit image Remove clutter` or `Analyze image Extract text` |
| Settings and history | `Image model`, `Image size landscape`, `Image quality high`, `Gallery`, `Gallery 2`. Click to enlarge or export to Downloads |
| Save a template | `Create workflow poster: text Write a tagline for {input} → generate image Poster titled {prev} → export image` |
| Run and schedule | `Run workflow poster: coffee`, `Daily 09:00 Run workflow poster: coffee` |
| Manage | `Show workflow poster`, `Delete workflow poster` |

- Chain up to 16 steps using text, image generation, edits, analysis, image export and save text. Gallery, templates and exports stay local. Removing a chat retains gallery files. Up to four reference images totaling 20 MB.
- Approved model steps send relevant prompts and images to OpenAI and incur charges. Availability depends on your account. Use `Image model gpt-image-2.6-flare` to change the model. Each scheduled run uses the approved configuration. Reschedule after template or model changes. Completed steps may cost money even when a later step fails.
- Right-click New task to choose a project folder or worktree. Type `Worktree` to create a separate branch from HEAD under a chosen folder. Requires Git and a commit. Uncommitted changes stay in the original folder.
- Right-click a task to remove a single entry. Removing a project affects chats sharing that path. Use Projects → Archived on Windows or type `Restore project` on Mac for the most recent removal. Review paused schedules. Schedule states have color and text indicators.
- This code update requires one full client download and restart through the app. Mac is an unnotarized preview, untested on Mac hardware.

### Mac chat disconnects

- An unexpected EOF means the connection ended early. In Settings, test the network without a key, then verify and fetch models. Only the second step uses your key to query OpenAI. Neither sends a chat. Listed models can have different capabilities.
- Mac chat refreshes system proxy settings and uses a fresh HTTP/1.1 connection to receive streamed responses. Text appears as it arrives. A premature disconnect before the request reaches a connection can trigger one retry. If delivery is uncertain, JCW keeps the draft. Manually resending may incur another charge.
- Type “Test network” or “Refresh models” in chat. Manual system HTTPS and standalone SOCKS proxies are supported. PAC scripts are not evaluated.

### Parallel tasks and desktop actions

- Choose New task while another task is running. Ctrl+N on Windows opens a separate task window. Mac lets you switch between parallel chats. You can also type “Parallel task”. Each task has separate approval and stop controls. Avoid concurrent edits to the same file.
- Up to four due schedules can run concurrently. A schedule cannot overlap itself. Each run uses its own API credit and provider rate limits still apply.
- Built-in desktop actions show a glowing edge and a JCW indicator without moving your mouse. Windows marks the target control or web button. Mac shows a preview before opening an app, web page, folder or terminal. Esc cancels pending actions before dispatch. It cannot undo completed actions or cover independent third-party scripts.
- Windows users can keep the file named JCW.exe in a fixed writable location and point both shortcuts there. This entry checks for verified local updates and the new build attempts to refresh the original copy. A locked or read-only file can still redirect to the local update cache. Mac updates the same JCW.app when writable.

### 2.10.0 · Chat, background tasks and permissions

- Try “Create schedule daily 09:00 review project”, “Every 10 minutes review project”, “Show schedules”, “Pause schedule 1”, “Resume schedule 1” or “Delete schedule 1”. Times are local. Matching and managing commands is local. Model runs use API credit.
- Schedules start read-only. Type “Schedule 1 full access” and confirm the project and task, or choose full access during creation. Each run can execute commands, use the network and read, change or delete files outside the project with your account privileges. Authorization persists across restarts. Use “Schedule 1 read only” to revoke future access. Stop active runs separately.
- Interactive project approvals offer deny, once, two hours for the current project chat, or full access. “Revoke access” ends automatic approvals. Schedules require separate authorization.
- “Plugins” lists tools. Try “Use skill NAME TASK” or “Background use plugin NAME TASK”. Availability depends on engine support, installation and sign-in. Mac lists enabled tools. Windows also supports marketplace management.
- Right-click a task or click ⋯ and select Delete task. Project files stay intact. Mac also removes linked schedules. Closing minimizes the window. Quit from the Windows tray or with ⌘Q on Mac. Model tasks need the app running, an awake computer and a usable API key. Enter the key again after restarting on Mac.

**Model picker**　Click the model below the prompt to switch. In Settings enter your OpenAI API key and verify to fetch candidates. Presets do not guarantee access. Selection sends no chat request.

**Local actions and small updates**　Recognized UI commands, search, handoffs and model changes run locally. Use `/local` to prevent unrecognized commands going to a model and `/auto` to resume. Signed data packs refresh model presets, shortcuts and templates in the app. Code changes and upgrading to 2.10.0 still require the app package. Both platforms ship together with separate manifests. Chats, files and keys are not synced.

### macOS preview · Apple silicon and Intel

[Download JCW 2.10.0 Universal](https://github.com/JiachenLiu1117/JCW/releases/download/v2.10.0/JCW-2.10.0-macOS.zip) for macOS 14 or later. For a new installation, put JCW.app in a writable Applications directory. **Ad hoc signed only, not Apple notarized or tested on a Mac. macOS may block launch.** Follow [Apple’s guidance](https://support.apple.com/en-us/102445).

- Choose a language and enter your own OpenAI API key. The key stays in memory for this session. Chat history is stored locally as plain text in ~/Library/Application Support/JCW. Requests and relevant context go to OpenAI.
- “Open project”, “New chat”, “Open settings” and “Export handoff” run locally. Right-click to remove a project and its chats while keeping files. Review Markdown excerpts in Downloads before sharing.
- Chat connects directly to OpenAI. Projects start read-only with optional write access for trusted folders. The first project task downloads and verifies Codex CLI 0.130.0 from npm for your Mac.
- **Updates**　2.10.0 shows the version and update status in the sidebar. Startup and six-hour checks use a fallback GitHub API and retry after failures. Click Download & install, then Restart now after tasks finish. The old process exits after the new window confirms launch.
- A read-only location triggers an attempt to install in ~/Applications. Reopen the path shown in the dialog if it changes. Permissions, network conditions or macOS security checks can still prevent installation. Manual checking in 2.9.2 was broken. Use startup checks or the direct download above.
- **Upgrading from 2.9.0 through 2.9.3**　If in-app installation fails, quit the old app and open the extracted new app from Downloads. For a recognized older JCW.app in /Applications or ~/Applications, choose Install in place. JCW retrieves and verifies the signed package. Reopen the original application path.
- **Network check**　Settings → Test network without key checks the OpenAI models endpoint without sending a key or messages. Supports manual macOS HTTPS proxy settings. PAC scripts are unsupported.
- **Load failed**　Use the direct download above if the old client cannot connect. The new version probes a native bridge and distinguishes local, GitHub and OpenAI errors. Do not share API keys in reports.
- ⌘K opens tools. Try “browser https://example.com”, “launch Safari”, “git”, “find files README”, “track project” and “resume task”. Resume from a linked Markdown handoff and review before sending. Chat includes up to four previous messages of 1,500 characters each.
- ⌘Enter opens the queue confirmation. “Daily 09:00 review project” prompts for confirmation. Tasks use API credit and require an idle running app and a key. Missed recurring runs are coalesced.
- The remaining instructions cover Windows. The Mac preview has a separate browser window, app launching and text attachments. Web control automation, native dictation, third-party providers, image/PDF uploads and full long-task automation remain Windows-only.

### Windows x64

JCW is an independent Windows coding workspace powered by a local Codex CLI engine. It is not an official OpenAI app. **One executable includes English and Simplified Chinese.** Pick a language on first launch or switch in Settings.

### Install and connect

1. Open the [latest release](https://github.com/JiachenLiu1117/JCW/releases/latest) and download only **JCW-version.exe**. Python is bundled. You can skip latest.json and the source archives.
2. Run on Windows 10 or 11 x64 with .NET Framework 4.8. The browser requires [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/). Git tools require [Git for Windows](https://gitforwindows.org/).
3. Press **Ctrl+K** to explore local tools. Try “open project”, “open browser” or “launch Notepad”. For AI tasks, enter your own API key in Settings. Share only the EXE. Keep keys and local app data private.

### 2.10.0 · Start fresh with a Markdown handoff

1. Press **Ctrl+Shift+H** or type “create handoff”. JCW extracts the goal, recent requests, reply excerpts, file paths and pending steps locally without a model call.
2. Check for omissions and sensitive information. Save the Markdown file or choose **Save and start new chat**. The new draft contains the handoff text. Nothing is sent until you send the draft. Normal API charges then apply.
3. Press **Ctrl+K** and choose **Load handoff** to reuse a file. Project chats stay in history. **Previous temporary chats** restores chat-only sessions in the same window until you close it.

JCW suggests a handoff when reported context usage reaches about 65%, after compaction, or when the conversation reaches 12 user messages, 20,000 characters or 12 observed file changes. Review the excerpts before relying on them.

### Long tasks and updates

- In a project with a handoff file, type “connect long tasks”. Check progress with “long task status”. Local monitoring needs no model call. Explicit model jobs incur API charges and require JCW to be open, idle and configured.
- By default JCW checks at startup and every six hours. An update lights up Download and opens release notes that stay visible until dismissed. Click Download to verify and install, then close and reopen JCW.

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
