# JCW · Jiachen Workshop

**Windows x64 · 3.0.18** · [简体中文](#简体中文) · [English](#english) · [Changelog](CHANGELOG.md)

## 简体中文

[下载 Windows 3.0.18](https://github.com/JiachenLiu1117/JCW/releases/download/v3.0.18/JCW-3.0.18.exe) · [Mac 2.10.0 预览版](https://github.com/JiachenLiu1117/JCW/releases/download/v2.10.0/JCW-2.10.0-macOS.zip)

### Windows 3.0.18

- 右键左栏项目名或“管理 → 已移除”中的项目，选择“删除项目及本地文件…”，核对完整路径后点“移入回收站”。整个文件夹及其子目录将移入 Windows 回收站，同步盘可能同步删除。恢复文件请使用回收站。

- 左栏直接显示全部项目，包括空项目。点击项目名展开或收起，右键重命名或删除，点 + 在项目中新建任务。历史、并行和定时任务按项目分组。搜索临时展开结果，清空后恢复折叠状态。

- 点击“打开项目”旁的“管理”，移除或恢复项目记录。右键任务可分别选择“删除任务”和“仅从列表移除（保留文件）”。
- 仅从列表移除时，只隐藏对应路径的历史对话，暂停关联计划。磁盘文件、子目录和同名项目保留。临时聊天关闭后无法恢复。
- 在“管理 → 已移除”恢复项目，计划需手动启用。空项目和不可用路径也能管理。其他项目正在运行时仍可操作。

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

[Download Windows 3.0.18](https://github.com/JiachenLiu1117/JCW/releases/download/v3.0.18/JCW-3.0.18.exe) · [Mac 2.10.0 Preview](https://github.com/JiachenLiu1117/JCW/releases/download/v2.10.0/JCW-2.10.0-macOS.zip)

### Windows 3.0.18

- Right-click a project in the sidebar or Manage → Removed. Choose Delete project and local files and check the full path before selecting Move to Recycle Bin. This includes all subfolders. Synced deletions can propagate. Restore files from the Windows Recycle Bin.

- The sidebar lists all projects, including empty folders. Click a name to expand or collapse, right-click to rename or remove, and use + to start a task. History, parallel tasks and schedules are grouped by project. Clearing search restores saved folds.

- Choose Manage beside Open project. Right-click a task to delete just the task or remove its project.
- With Remove from list, matching chats are hidden and associated schedules paused. Files, nested projects and namesakes stay intact. Temporary chats cannot be recovered after closing.
- Restore projects under Manage → Removed. Resume schedules manually. Empty projects and offline paths can be managed while other projects run.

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
