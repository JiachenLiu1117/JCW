# JCW · Jiachen Workshop

**Windows x64 · 3.0.26** · [简体中文](#简体中文) · [English](#english) · [Changelog](CHANGELOG.md)

## 简体中文

[下载 Windows 3.0.26](https://github.com/JiachenLiu1117/JCW/releases/download/v3.0.26/JCW-3.0.26.exe) · [Mac 2.10.0 预览版](https://github.com/JiachenLiu1117/JCW/releases/download/v2.10.0/JCW-2.10.0-macOS.zip)

### Windows 3.0.26

- 对话内可编辑表格、切换 11 种图表、筛选与分组汇总。输入「本地报表」或直接粘贴 Excel 多列表格，无需模型。支持复制与导出 Excel、CSV、TSV、Markdown、JSON、PNG 和交互式 HTML。编辑副本保存在本机，不改原消息。

- 在项目对话里输入「持续执行，修复失败的测试并重新运行验证」。普通问答仍按单轮处理。
- 明确要求持续执行的项目任务和巡检可在同一对话续跑。中间汇报不会直接标成任务完成。遇到人工停止、授权受限或重复无进展会停下并说明原因。新增累计推理用量，默认对支持的持续任务使用高推理，可手动调整。续跑按实际 API 用量计费。

- **定时任务**　在原对话输入「改成两小时」，正文会显示新的间隔和下次运行时间。「暂停定时」和「恢复定时」也有回执。普通追问立即发送，不会替换巡检指令。
- **内置浏览器**　按 Ctrl+L，输入网址直接打开，输入关键词后按回车使用 Google 搜索。搜索词会发送给 Google，无需模型调用。
- **升级**　Windows 3.0.1 及以上的 3.x 版本使用默认更新源时，会自动下载并校验此版本。看到「已安装 · 重启生效」后，退出 JCW 再打开。关闭窗口时选择最小化可保持定时任务运行。

### 任务与权限

- 定时器直接挂在聊天正文下方，普通消息立即发送。定时执行复用同一条对话，忙时顺延，保留草稿和旧记录。

- 巡检不再覆盖手动对话权限。可在任务和完整对话的权限菜单中确认后台权限，侧栏显示下次运行的权限。

- 每个定时任务只保留一个侧栏入口。重复运行沿用同一对话，点任务查看最近结果和历史记录。恢复失败时报告错误，不重复建聊天。

- 完全访问任务中输入「接管窗口」和目标，选择窗口并授权。支持视觉 API 截图、点击、拖动、滚动与导航键。Esc 或切换窗口停止。截图会发送到所选 API，按用量计费，可设置调用次数。

- 右键项目名，选择“从 Workshop 移除项目”。仅移除本机入口，共享和本地文件不变。项目菜单已取消文件夹删除功能。
- 原有对话显示在“聊天”下，重新添加相同路径后自动归组。删除任务只针对该条聊天。定时任务继续按原设置运行，如需停止请单独暂停。
- 确认和取消按钮在操作位置附近显示。按 Esc 取消，长说明可以滚动。
- 听写直接写入聊天框。再点麦克风保留文字，按 Esc 撤销本次听写。
- 左侧默认显示所有项目的历史任务。浏览器、设置和预览在右栏打开。
- 在聊天里输入“每天 09:30 检查项目”或“每半小时列出项目文件”。明确时间由本机解析，模糊时间可使用模型估算。请核对下次执行时间。保持 JCW 运行，最小化后仍可执行。
- 简单计算、定时提醒和项目顶层文件统计可在本机运行。输入“本地化统计”查看常用功能，“清除本机学习记录”重置。模型任务使用你自己的 API Key。
- 本次更新仅适用于 Windows x64。Mac 预览版保留在 2.10.0。

### 工作技能

在设置里点「工作技能」，也可以在对话中输入「工作技能」。每位用户配置自己的 API Key。使用本地模板或查询报价无需模型。

- **WPS 与 Office**　选择「财务对账」「预算分析」「员工入职」「考勤」「会议纪要」或「项目汇报」。在可写项目中发送「生成财务对账模板」会在项目的 JCW/Office 中新建可编辑文件。聊天和只读模式请在面板里另存。模板为中文，采用 XLSX、DOCX 和 PPTX 格式。原生 WPS 专用格式需先转换或使用已安装的兼容程序。
- **财务与人事**　8 项财务技能覆盖月结、分录、对账、报表、差异分析与审计等。9 项人事技能覆盖招聘、面试、入职、薪酬、绩效、组织和报表等。用「分析预算差异」或「设计入职计划」触发。使用脱敏材料，工作底稿由专业人员复核。未连接任何公司的财务或员工系统。
- **市场**　选择默认市场或输入「切换到美股」。试试「A股行情 600519」「美股行情 AAPL」。仅向腾讯行情发送代码，报价可能延迟，按返回时间核实。公司研究需可用的公告、联网工具或用户材料。无交易功能。
- **偏好**　输入「记住偏好：只改指定段落，沿用上版格式」覆盖保存。用「查看偏好」「清除偏好」管理。偏好存在本机，会附加到常规模型请求中。请勿填写敏感信息。可将个人技能放入技能目录，公开版不附带私人资料。
- **任务**　默认显示所有项目的历史和定时任务。交接信息按项目或明确指定的任务显示。新任务可选文件夹、默认目录或工作树。Ctrl+B 折叠侧栏，Ctrl+K 打开工具。
- **更新**　3.0.0 用户先在应用中下载本次更新并重启一次。从 3.0.1 起，默认官方源启动时及每六小时检查，同一主版本自动下载、验签，下次退出重开时应用。跨主版本手动选择。签名数据小补丁仍在应用内加载。可在设置关闭自动更新。

## English

[Download Windows 3.0.26](https://github.com/JiachenLiu1117/JCW/releases/download/v3.0.26/JCW-3.0.26.exe) · [Mac 2.10.0 Preview](https://github.com/JiachenLiu1117/JCW/releases/download/v2.10.0/JCW-2.10.0-macOS.zip)

### Windows 3.0.26

- Edit tables, switch between 11 chart types, filter and group data in chat. Type /report or paste a multi-column spreadsheet locally. Copy or export Excel, CSV, TSV, Markdown, JSON, PNG and interactive HTML. Local edits leave messages intact.

- In a project chat, try “Keep working until the failing tests are fixed and rerun.” Ordinary questions still get one reply.
- Explicit continuous tasks and inspections can continue in the same chat. Progress reports no longer imply success. Stops, denied access and repeated stalls end the run with a status. See cumulative reasoning usage. Supported continuous tasks default to high effort unless you choose another level. Extra turns incur API usage.

- **Scheduled chats** — Type “change to 2 hours” in the original conversation. JCW replies with the new interval and next run. “Pause timer” and “resume timer” also show a reply. Ordinary follow-ups send immediately and leave the scheduled instructions intact.
- **Built-in browser** — Press Ctrl+L and enter a URL to open it directly. Enter keywords and press Enter to search Google. Search terms go to Google without a model call.
- **Updating** — Windows 3.x versions from 3.0.1 onward download and verify this release automatically on the default feed. When “Restart to apply” appears, quit and reopen JCW. Minimize instead of quitting to keep scheduled tasks running between updates.

### Tasks and permissions

- Timers now live under the transcript. Chat normally, pause or edit the timer inline. Runs reuse the same thread, wait for busy turns and preserve drafts and history.

- Scheduled runs preserve chat permissions. Set recurring access in the task or conversation menu and see the next run’s access in the sidebar.

- Recurring runs reuse one conversation under one sidebar entry. Open the schedule to see results and history. Resume errors are reported without creating duplicate chats.

- Use /control in a full-access task. Select and authorize one window. Vision API actions include clicks, drags, scrolling and navigation keys. Esc or focus loss stops control. Screenshots go to your API. Usage charges and a configurable call limit apply.

- Right-click a project and choose Remove project from Workshop. Only the local shortcut is removed. Shared and local files remain intact. The project menu no longer offers folder deletion.
- Conversations remain under Chats. Reconnecting the same path regroups them. Deleting a task affects only that chat. Schedules retain their settings. Pause them separately if needed.
- Compact confirmations appear near the action. Press Esc to cancel and scroll for longer details.
- Dictate into the chat box. Click the microphone again to keep the text or press Esc to undo dictation.
- Task history includes all projects by default. The browser, settings and previews open alongside chat.
- Try “daily 09:30 check the project” or “every 30 minutes list project files”. JCW parses clear times locally and can ask the model to estimate vague times. Check the next run and keep JCW open or minimized.
- Basic arithmetic, reminders and top-level file reports can run locally. Type “local usage” to see frequent actions or “reset local usage” to clear the counters and time rules. Model tasks use your own API key.
- This update is for Windows x64. The Mac preview remains at 2.10.0.

### Work skills

Open Settings → Work skills or type “work skills”. Each user supplies their own API key. Templates and quote lookup do not use model tokens.

- **WPS and Office**. Save any of six Chinese templates for reconciliation, budget variance, onboarding, attendance, meeting notes or presentations. Formats include XLSX, DOCX and PPTX. Native WPS formats may need conversion. In writable projects the Chinese template commands create files in JCW/Office.
- **Finance and HR**. Eight accounting and nine HR skills cover reporting, reconciliation, controls, onboarding, interviews, compensation and other tasks. Try “prepare an onboarding plan”. Use redacted inputs and qualified review. No payroll or ledger account is connected.
- **Markets**. Select China A or US and try “CN quote 600519” or “US quote AAPL”. The app sends the ticker to Tencent for possibly delayed quotes. Check timestamps. Research depends on available evidence and tools. No trading.
- **Preferences**. “Remember style: Keep accepted formatting” saves a replacement note locally for standard model requests. “Show preferences” and “Clear preferences” manage it. Do not enter sensitive information. Private skills are separate from the public executable.
- **Tasks**. History and schedules include all projects by default. Start tasks in a folder, the default directory or a worktree. Ctrl+B toggles navigation and Ctrl+K opens tools.
- **Updates**. Upgrade 3.0.0 manually once. Starting with 3.0.1, official same-major updates download and verify at startup or six-hour checks, then apply on next launch. Major upgrades require a manual choice. Signed data patches still apply in-app. Disable automatic updates in Settings.

### Credits

Finance and HR skill files adapt [Anthropic Knowledge Work Plugins](https://github.com/anthropics/knowledge-work-plugins/tree/cda82fc853026cda5cfac488ea6d931cf5c89859) under Apache-2.0. JCW prefixes their names. License and provenance files are included in each respective skill folder. No hosted connector is bundled.
