# XTermPro 更新日志

## 2026-12-31 · 3.2.51

更新范围 / Period：2026-12-31 02:24 — 19:47（UTC+8）

### 新增功能 / New Features

- **Agent 原生运维工具**：支持主机信息、性能、进程、磁盘、系统服务、日志统计和健康检查，以及授权范围内的 Docker、Kubernetes、Redis 状态查询。
  **Native Agent operations tools**: Query host information, performance, processes, disks, services, logs, and health checks, plus authorized Docker, Kubernetes, and Redis status.

- **配置备份与恢复**：支持 JSON 配置差异摘要、加密备份及审批后回滚，并核验业务就绪状态。
  **Configuration backup and recovery**: Compare JSON configurations, create encrypted backups, perform approved rollbacks, and verify application readiness.

- **架构图编辑增强**：扩展组件发现、网格布局、标签、连线端点、页面与选区操作，支持批量修改属性。
  **Enhanced diagram editing**: Expanded component discovery, grid layouts, labels, connector endpoints, page and selection controls, and batch property updates.

- **模型查询与比较**：可查看当前会话模型配置，并从厂商目录比较近期模型的能力、价格及时间信息；未知信息明确标注。
  **Model lookup and comparison**: Inspect the current session profile and compare recent provider models by capabilities, pricing, and available date metadata, with unknown values clearly identified.

- **扩展安装与验证**：支持分步配置 MCP 服务、安装 GitHub 技能，并核验安装结果。
  **Extension installation and verification**: Configure MCP services and install GitHub skills through step-by-step workflows with installation verification.

### 体验优化 / Improvements

- **审批更连贯**：同一任务内的常规操作可复用一次确认；自动模式按当前策略执行，仍可明确要求逐步审核，高风险操作保留独立审批。
  **More streamlined approvals**: Routine actions within one task can share a confirmation. Automatic mode follows the active policy, explicit step-by-step review remains available, and high-risk actions require separate approval.

- **长任务持续执行**：取消默认模型请求次数上限，保留显式设置的限制和截止时间；中断任务可从检查点继续。
  **Long-running task continuity**: Removed the default model request-count ceiling while preserving explicit limits and deadlines. Interrupted tasks can resume from checkpoints.

- **大日志与长会话优化**：采用加密分块、索引分页和增量复用，减少重复上下文，优先保留用户更正及明确要求。
  **Large-log and long-session improvements**: Encrypted blocks, indexed paging, and incremental reuse reduce duplicate context while prioritizing user corrections and explicit requirements.

- **多行输入更自然**：输入区域随内容展开，发送时保留实际换行，改善缩放后的历史导航。
  **More natural multiline input**: The input area expands with content, preserves line breaks when sending, and handles history navigation better after scaling.

- **离线双语手册**：完善架构图及 CLI 使用说明，提供便携 HTML ZIP 包，支持语言切换、搜索、截图放大和流程图展示。
  **Offline bilingual manuals**: Expanded diagram and CLI guidance in a portable HTML ZIP package, with language switching, search, image enlargement, and diagram rendering.

### 问题修复 / Fixes

- 修复 DeepSeek Flash 粘贴图片的识别与路由问题；图片处理失败后可继续文字对话，并保留可恢复草稿。
  Fixed image recognition and routing when pasting into DeepSeek Flash. Text chat remains usable after image-processing failures, with recoverable drafts retained.

- 修复命令历史丢失参数、格式或错误输入的问题；被拒绝的命令不再自动回填输入框，敏感内容继续脱敏并排除在历史之外。
  Fixed command history losing arguments, formats, or mistyped input. Rejected commands no longer repopulate the editor, while sensitive content remains masked and excluded from history.

- 修复大型 MCP 工具目录验证失败的问题，并完善安装未启用时的原因与恢复提示。
  Fixed verification failures for large MCP tool catalogs and improved explanations and recovery guidance for installations that remain disabled.

- 修复插件重复下载和安装确认窗口被遮挡的问题。
  Fixed overlapping plugin downloads and obscured installation confirmation dialogs.

- 修复架构图参数与纸张尺寸校验、图片粘贴样式保留及 Linux 离屏 SVG 文字渲染问题。
  Fixed diagram parameter and paper-size validation, preservation of pasted image styles, and SVG text rendering in Linux offscreen environments.

- 修复定向帮助被误识别为任务执行的问题，减少重复汇总及无效核验循环。
  Fixed targeted help being mistaken for task execution and reduced redundant summaries and unnecessary verification loops.

## 2026-12-31 · 3.2.50

更新周期 / Period：2026-12-28 — 2026-12-31

### 新增功能 / New Features

- **XTermPro AI Agent CLI**：新增独立命令行与桌面工作区，支持自然语言问答、任务规划、工具执行及结果核验。
  **XTermPro AI Agent CLI**: A new standalone CLI and desktop workspace for natural-language questions, task planning, tool execution, and outcome review.

- **多会话与灵活布局**：支持独立标签、悬浮窗口和四向分栏，各会话独立保存工作目录、草稿、模型选择与运行状态。
  **Multiple sessions and flexible layouts**: Use tabs, floating windows, and split layouts, with separate working directories, drafts, model selections, and run states.

- **模型与附件输入**：支持多厂商模型配置、会话级模型切换，以及文件、截图和剪贴板附件输入。
  **Models and attachments**: Configure multiple AI providers, switch models per session, and submit files, screenshots, and clipboard attachments.

- **SSH 与工作台操作**：支持绑定多个 SSH 会话，按授权执行远程命令、传输 SFTP 文件，以及管理笔记和可编辑架构图。
  **SSH and workbench operations**: Bind multiple SSH sessions and perform authorized remote commands, SFTP transfers, note management, and editable diagram operations.

- **项目编程与恢复**：支持预览文件修改、审批写入、运行项目检查，并通过检查点恢复或撤销变更。
  **Project coding and recovery**: Preview edits, approve writes, run project checks, and recover or undo changes through checkpoints.

- **技能、MCP 与记忆**：支持导入工作区技能、发现本机 MCP 工具，以及加密会话恢复、项目记忆和可选离线语义记忆插件。
  **Skills, MCP, and memory**: Import workspace skills, discover local MCP tools, and use encrypted session recovery, project memory, and an optional offline semantic memory plugin.

- **运行监控与双语手册**：新增模型请求、耗时、错误及 Token 用量大盘，提供中英文帮助和离线 HTML 手册。
  **Monitoring and bilingual manuals**: New dashboards show model requests, latency, errors, and token usage, alongside Chinese and English help and offline HTML manuals.

### 体验优化 / Improvements

- 支持多行输入、逐级命令补全、历史浏览及分段着色，改善长输出阅读与输入焦点恢复。
  Added multiline input, contextual command completion, history navigation, and colored output, with improved long-output reading and focus restoration.

- 支持后台运行、单任务取消和重新授权后续跑，并显示执行步骤、审批及预算状态。
  Added background runs, per-task cancellation, and resumption after renewed authorization, with visible execution steps, approvals, and budgets.

- 新会话可恢复上次明确选择的模型配置；监控默认展示当天跨会话记录。
  New sessions can restore the last explicitly selected model profile, and monitoring defaults to today’s records across sessions.

### 问题修复 / Fixes

- 修复 macOS 粘贴 PNG 附件时可能闪退的问题。
  Fixed a potential crash when pasting PNG attachments on macOS.

- 修复会话切换、历史查询和异步回执可能干扰输入草稿或附件归属的问题。
  Fixed session switching, history queries, and asynchronous responses interfering with drafts or attachment ownership.

- 修复长按 Enter 跳过确认、Ctrl+C 复制与中断混淆，以及带空格工作目录解析异常的问题。
  Fixed held Enter keys skipping confirmations, confusion between copying and interruption with Ctrl+C, and parsing of working directories containing spaces.

- 改善模型额度耗尽、HTTP 拒绝与短期限流的错误区分，减少无效重试。
  Improved distinctions between exhausted model quotas, HTTP rejections, and temporary rate limits to reduce unnecessary retries.

- 修复内嵌笔记首次滚动跨度过大的问题。
  Fixed excessive initial scroll movement in embedded notes.

## 2026-12-28 · 3.2.49

更新范围 / Period：2026-12-28 00:09 — 13:08（UTC+8）

### 新增功能 / New Features

- **浏览器唤起 SSH**：支持通过标准 SSH 链接及 XTermPro 专用链接打开工作台，进入连接确认与认证流程。
  **Open SSH from the browser**: Launch the workbench through standard SSH links or XTermPro-specific links, then review and authenticate the connection.

- **设备绑定的临时授权**：浏览器 SSH 集成支持一次性密码授权票据，认证前校验主机指纹，重连时需重新授权。
  **Device-bound temporary authorization**: Browser SSH integration supports single-use password grants, verifies the host fingerprint before authentication, and requires a fresh grant for reconnection.

- **架构图排版增强**：新增纵向排列及连线自动整理，支持对齐、分布和尺寸调整，排版操作可撤销。
  **Enhanced diagram arrangement**: Added vertical arrangement and automatic connector routing, with undoable alignment, distribution, and sizing actions.

- **图标独立配色**：服务与容器图标支持按实例设置颜色，保存后可恢复。
  **Per-instance icon colors**: Customize individual service and container icon colors and retain them when reopening diagrams.

- **双语接入指南**：新增可离线阅读、切换中英文的浏览器 SSH 操作与开发接入指南。
  **Bilingual integration guides**: Added offline browser SSH operation and developer integration guides with Chinese and English language switching.

### 体验优化 / Improvements

- **架构图更易阅读**：优化深色画布网格、组件名称对比度及窄侧栏布局，减少文字与连线重叠。
  **Clearer diagrams**: Refined dark canvas grids, component label contrast, and narrow sidebar layouts, while reducing label and connector overlap.

- **排版更合理**：对齐与分布时避免拥挤对象堆叠，改善不同尺寸图标的连接端口对齐。
  **Better object arrangement**: Alignment and distribution avoid stacking crowded objects, with improved connection-port alignment across differently sized icons.

- **会话滚动更平稳**：按住滚动条轨道时逐步滚动，减少整页跳动；目录展开与折叠统一通过树箭头操作。
  **Smoother session navigation**: Holding the scrollbar track scrolls gradually instead of jumping by a full page. Folder expansion and collapse now use the tree arrows.

### 问题修复 / Fixes

- 修复架构图关闭时未保存内容保护不足的问题，新增关闭前恢复快照，并正确处理取消关闭。
  Improved protection for unsaved diagrams with a recovery snapshot before closing and correct handling of cancellation.

- 修复图元无法置于连线上方，以及排列子菜单位置异常的问题。
  Fixed diagram objects not stacking above connectors and incorrect placement of the Arrange submenu.

- 修复架构图工具栏下拉箭头与文字拥挤、演示和导出按钮文字未对齐的问题。
  Fixed crowded dropdown indicators and misaligned Presentation and Export labels in the diagram toolbar.

- 修复紧凑 SSH 配置窗口中代理操作与编码选择器重叠的问题。
  Fixed the proxy action overlapping the encoding selector in compact SSH settings.

## 2026-12-28 · 3.2.48

更新范围 / Period：2026-12-27 19:56 — 2026-12-28 00:09（UTC+8）

### 新增功能 / New Features

- **本地终端快捷入口**：账号区域旁新增终端启动按钮；Windows 可选择原生终端或 BusyBox。
  **Quick local terminal access**: A new launcher beside the account control opens local terminals, with native and BusyBox options on Windows.

- **SSH 智能建议增强**：支持命令、当前目录路径和参数建议，展示本地化命令说明及文件类型图标。
  **Enhanced SSH suggestions**: Get command, current-directory path, and option suggestions, with localized command descriptions and file-type icons.

- **建议键盘操作**：支持方向键选择 SSH 建议，按 Tab 补全当前候选。
  **Keyboard navigation for suggestions**: Select SSH suggestions with the arrow keys and press Tab to complete the highlighted candidate.

- **本地命令建议设置**：本地终端属性新增命令建议开关；本地 zsh 可读取已安装 Docker、Podman 的参数补全信息。
  **Local command suggestion settings**: Local terminal properties now include a suggestion toggle. Local zsh terminals can use installed Docker and Podman option completions.

### 体验优化 / Improvements

- **工作台菜单重新整理**：视图、配置管理和工具菜单采用可折叠功能分组，新增语义图标，统一菜单文字、状态与快捷键对齐。
  **Reorganized workbench menus**: View, Configuration Management, and Tools now use collapsible functional groups, semantic icons, and consistent alignment of labels, states, and shortcuts.

- **深色菜单更一致**：统一菜单悬停、选中、禁用及键盘焦点样式，改善二级导航和焦点恢复体验。
  **Consistent dark menus**: Unified hover, selection, disabled, and keyboard-focus styling, with improved submenu navigation and focus restoration.

- **SSH 建议响应更快**：减少缓存建议的显示延迟，异步刷新时保留当前选择，目录变化后及时更新路径候选。
  **Faster SSH suggestions**: Reduced cached suggestion latency, preserved selection during asynchronous refreshes, and refreshed path candidates when the directory changes.

## 2026-12-27 · 3.2.47

更新周期 / Period：2026-12-20 — 2026-12-27

### 新增功能 / New Features

- **Azure Blob 存储**：新增独立工作区，支持 SAS 和访问密钥认证、目录浏览、上传下载、拖放上传、删除、断点恢复及传输历史。
  **Azure Blob Storage**: A dedicated workspace with SAS and access-key authentication, folder browsing, uploads, downloads, drag-and-drop uploads, deletion, resumable transfers, and transfer history.

- **Azure 企业连接（开发预览）**：支持多账号登录、Azure 中国云虚拟机发现，以及通过 Bastion 连接 SSH、SFTP 和 RDP。
  **Azure enterprise connections (Developer Preview)**: Multi-account sign-in, Azure China VM discovery, and SSH, SFTP, and RDP connections through Bastion.

- **终端链接打开**：支持从本地、SSH 和 AWS SSM 终端右键菜单打开选中的 HTTP(S) 链接。
  **Open links from terminals**: Open selected HTTP(S) links from local, SSH, and AWS SSM terminal context menus.

### 体验优化 / Improvements

- **界面字号与布局优化**：统一桌面默认字号，保留已保存的偏好；改善大字号和小窗口下的表单、工具栏及资源页面布局，支持换行或滚动。
  **Improved typography and layouts**: Unified desktop default font sizing while preserving saved preferences, with better wrapping and scrolling for forms, toolbars, and resource pages at larger font sizes and smaller window widths.

- **Azure 资源浏览**：展示虚拟机内网地址及电源状态，支持账号和系统筛选；已打开的账号与虚拟机页面可随语言和外观设置更新。
  **Azure resource browsing**: View VM private addresses and power states, filter by account and operating system, and update open account and VM views when language or appearance settings change.

- **Azure Blob 操作优化**：统一连接表单、路径导航及传输队列，支持跨目录直接切换和多客户端同时使用同一连接。
  **Improved Azure Blob workflows**: Unified connection forms, path navigation, and transfer queues, with direct folder switching and concurrent connection use across multiple clients.

- **脚本结果更完整**：取消 SSH 脚本库原有的 5 秒和 64 KiB 输出截断限制，过滤回显与提示符，中断时保留部分结果。
  **More complete script results**: Removed the previous 5-second and 64 KiB output truncation limits for SSH scripts, filtered echoes and prompts, and retained partial results after interruption.

- **操作响应更快**：插件管理器在后台检查组件时即可打开，改善工作台菜单响应及中文标签标题的可读性。
  **Faster interactions**: Plugin Manager opens while component checks run in the background, with improved workbench menu responsiveness and clearer Chinese tab titles.

### 问题修复 / Fixes

- 修复 Windows 工作台前台或最小化时截图快捷键失效的问题。
  Fixed screenshot hotkeys failing while the Windows workbench is in the foreground or minimized.

- 修复旧分组移动后连接分类无法选择的问题，完善 Blob、Windows 管道和架构图的分类保存，并保留串口原有归属。
  Fixed connection categories becoming unavailable after moving legacy groups, improved category saving for Blob, Windows named pipes, and diagrams, and preserved serial connection categories.

- 修复大字号下部分控件和文字裁切，以及 RDP 工作区关闭时可能发生的异常。
  Fixed clipped controls and text at larger font sizes and a potential error when closing RDP workspaces.

- 修复 Azure Bastion SSH 命令仅回显而未执行的问题。
  Fixed commands being echoed without executing in Azure Bastion SSH sessions.

- 修复 Azure Blob 空目录连接探测及切换目录后同级节点丢失的问题。
  Fixed Azure Blob connection checks for empty folders and sibling folders disappearing after navigation.

## 2026-12-27 · 3.2.46

更新周期 / Period：2026-12-20 — 2026-12-27

### 新增功能 / New Features

- **Azure Blob 存储**：新增独立连接与工作区，支持 SAS 和访问密钥认证、容器及目录浏览、文件与目录上传、拖放上传、下载、删除、断点恢复和传输历史。
  **Azure Blob Storage**: A dedicated connection and workspace with SAS and access-key authentication, container and folder browsing, file and folder uploads, drag-and-drop uploads, downloads, deletion, resumable transfers, and transfer history.

- **Azure 企业连接（开发预览）**：支持多账号登录、Azure 中国云虚拟机发现，以及通过 Bastion 连接 SSH、SFTP 和 RDP；提供目录切换及独立客户端配置。
  **Azure enterprise connections (Developer Preview)**: Multi-account sign-in, Azure China VM discovery, and SSH, SFTP, and RDP connections through Bastion, with directory switching and per-directory client configuration.

- **终端链接打开**：支持从本地、SSH 和 AWS SSM 终端右键菜单打开选中的 HTTP(S) 链接，方便完成设备登录等操作。
  **Open links from terminals**: Open selected HTTP(S) links from local, SSH, and AWS SSM terminal context menus for workflows such as device sign-in.

### 体验优化 / Improvements

- **Azure 资源浏览**：展示虚拟机内网地址及电源状态，支持账号、系统筛选；连接标签与状态栏显示实际目标地址。
  **Azure resource browsing**: View VM private addresses and power states, filter by account and operating system, and see the target address in connection tabs and the status bar.

- **Azure Blob 操作优化**：统一连接表单、路径导航及传输队列布局，支持跨目录直接切换，以及多个客户端同时使用同一连接。
  **Improved Azure Blob workflows**: Unified connection forms, path navigation, and transfer queues, with direct folder switching and concurrent use of a connection across multiple clients.

- **脚本结果更完整**：SSH 脚本库输出取消原有 5 秒和 64 KiB 截断限制，剔除命令回显与提示符，中断时保留部分结果。
  **More complete script results**: Removed the previous 5-second and 64 KiB output truncation limits for SSH scripts. Command echoes and prompts are removed, and partial results are retained after interruption.

- **界面响应与可读性**：插件管理器可在组件检查完成前打开；提高工作区标签中文标题的可读性。
  **Responsiveness and readability**: Plugin Manager opens while component checks run in the background, and Chinese workspace tab titles are easier to read.

### 问题修复 / Fixes

- 修复 Windows 工作台前台或最小化时截图快捷键失效的问题，保留自定义快捷键支持。
  Fixed screenshot hotkeys failing while the Windows workbench is in the foreground or minimized, retaining custom shortcut support.

- 修复 Azure Bastion SSH 连接中命令仅回显而未执行的问题，改善交互数据转发。
  Fixed commands being echoed without executing in Azure Bastion SSH sessions and improved interactive data forwarding.

- 修复 Azure Blob 空目录连接探测及目录切换后同级节点丢失的问题。
  Fixed Azure Blob connection checks for empty folders and sibling folders disappearing after navigation.

## 2026-12-21 · 3.2.45

更新周期 / Period：2026-12-20 — 2026-12-21

### 体验优化 / Improvements

- **脚本执行结果更完整**：SSH 脚本库输出不再受原有 5 秒和 64 KiB 截断限制，自动剔除命令回显与提示符，中断时保留已获取的结果。
  **More complete script output**: SSH script-library results are no longer truncated by the previous 5-second and 64 KiB limits. Command echoes and prompts are removed, and partial results are retained if execution is interrupted.

### 问题修复 / Fixes

- **Windows 截图快捷键恢复**：修复工作台处于前台或最小化时截图快捷键失效的问题，兼容用户自定义快捷键。
  **Windows screenshot hotkeys restored**: Fixed screenshot shortcuts failing while the workbench is in the foreground or minimized, with support for user-customized shortcuts.

## 2026-12-19 · 3.2.44

更新周期 / Period：2026-12-18 — 2026-12-19

### 新增功能 / New Features

- **桌面原位截图编辑**：框选后可直接在选区旁标注、识别文字、保存或复制，新增支持撤销的马赛克工具。
  **In-place screenshot editing**: Annotate, recognize text, save, or copy directly beside the selected region, with a new undoable mosaic tool.

- **Go 与 Python 项目工具**：支持受信任本地项目的代码补全、定义跳转和诊断提示，所需运行组件可通过插件管理器安装。
  **Go and Python project tools**: Code completion, go-to-definition, and diagnostics for trusted local projects, with language runtimes available through Plugin Manager.

- **HCL 大纲与 Terraform 校验**：支持浏览未保存内容中的 HCL 块结构，并校验受信任的本地 Terraform 项目，检查结果可跳转至对应文件。
  **HCL outline and Terraform validation**: Navigate HCL blocks in unsaved documents and validate trusted local Terraform projects, with diagnostics linked to source files.

- **Shell 检查与格式化**：笔记空间新增 ShellCheck 检查与问题定位、shfmt 格式化预览，插件支持 Windows x64、macOS ARM64/x64 和 Linux ARM64/x64。
  **Shell analysis and formatting**: Note Space adds ShellCheck diagnostics with source navigation and shfmt formatting previews, with plugins for Windows x64, macOS ARM64/x64, and Linux ARM64/x64.

- **更多平台的笔记代码工具**：macOS 和 Linux 的 ARM64、x64 版本新增 Bash、YAML 和 Terraform 运行组件。
  **Note code tools on more platforms**: Bash, YAML, and Terraform runtime plugins are now available for macOS and Linux on ARM64 and x64.

- **Markdown 代码复制**：代码块新增独立复制按钮，方便直接复用命令和代码。
  **Markdown code copying**: Code blocks now include a dedicated copy button for commands and source code.

### 体验优化 / Improvements

- **截图操作更便捷**：标注工具直接展示在选区工具栏，选区边框跟随当前主题；macOS 工作台最小化时也可使用截图快捷键，无需恢复主窗口。
  **Easier screenshot workflows**: Annotation tools are directly accessible from the selection toolbar, selection outlines follow the active theme, and screenshot shortcuts work while the macOS workbench is minimized.

- **Markdown 阅读更舒适**：优化正文、标题、表格及代码块样式，改善长文滚动和图表加载时的阅读位置保持。
  **Better Markdown readability**: Refined body text, headings, tables, and code blocks, with more stable reading positions during long-document scrolling and diagram loading.

- **Mermaid 按需安装**：通过插件管理器下载和管理图表渲染组件，保留已安装插件。
  **On-demand Mermaid installation**: Download and manage diagram rendering through Plugin Manager while retaining installed plugins.

- **会话滚动更顺畅**：改善高频滚动输入下会话侧栏的响应。
  **Smoother session scrolling**: Improved sidebar responsiveness during rapid scrolling.

- **AWS SSM 状态展示（开发预览）**：底栏显示当前选中 SSM 窗格的连接状态，切换窗格时同步更新。
  **AWS SSM status display (Developer Preview)**: The status bar reflects the connection state of the selected SSM pane and updates when switching panes.

### 问题修复 / Fixes

- 修复 Windows 本地终端登录弹窗未正确关联工作台的问题。
  Fixed Windows local-terminal sign-in dialogs not being properly associated with the workbench.

- 修复 Markdown 预览在刷新、惯性滚动和图表加载时发生位置跳动的问题。
  Fixed Markdown preview position jumps during refreshes, momentum scrolling, and diagram loading.

- 修复 SSH 属性窗口布局变化后当前输入字段可能被遮挡的问题。
  Fixed focused fields becoming obscured after layout changes in SSH properties.

- 修复网络计算器主题适配及 Linux 列表选中状态可读性问题。
  Fixed theme inconsistencies in the network calculator and improved selected-list readability on Linux.

- 修复已打开的 Kubernetes 端口转发界面未及时跟随主题切换的问题。
  Fixed open Kubernetes port-forwarding views not updating promptly after a theme change.

## 2026-12-18 · 3.2.42

更新周期：2026 年 12 月 17 日—18 日

### 新增功能

- **Mermaid 插件管理**：支持通过插件管理器安装 Mermaid 图表渲染组件；已有配置保留原有渲染能力，新配置可按需安装。

### 体验优化

- **Markdown 预览焕新**：优化表格和代码语法样式，随当前主题统一显示。
- **长文阅读更流畅**：改善触控板精细滚动与惯性滚动，保留长笔记阅读位置，减少预览刷新和图表加载时的画面跳动。
- **主题显示更清晰**：提升工作区标签图标及 Linux 列表选中卡片的可读性。
- **BusyBox 入口更直观**：Windows 菜单新增与主题一致的终端图标。

### 问题修复

- 修复笔记内容更新时目录列表和预览位置不稳定的问题。
- 修复 Markdown 长文预览滚动位置恢复不准确，以及惯性滚动期间刷新干扰阅读的问题。
- 修复 SSH 属性窗口布局变化后，当前输入字段可能被遮挡的问题。
- 修复网络计算器未正确跟随主题切换，以及结果区域样式不一致的问题。

## 2026-12-16 · 3.2.41

更新日期：2026 年 12 月 16 日

### 新增功能

- **编辑器双栏分屏**：支持本地文件与笔记并排查看、独立编辑和保存，可通过拖拽或分组列表打开笔记，保留未保存内容。
- **JSON 编辑工具**：新增校验、格式化、折叠、大纲导航、JSONPath 查询、结构化编辑、Schema 校验与补全，以及语义差异比较。
- **数据转换与导出**：支持 JSON 数组表格查看、JSON/YAML 转换预览及 CSV 导出。
- **JSON 自动格式化**：支持保存和粘贴时自动格式化，可分别开关，支持撤销。
- **代码检查与补全**：支持 Shell 语法检查、YAML Schema 校验及 Terraform 格式化预览；提供 Kubernetes、Helm Chart.yaml 和 GitHub Actions 常用字段的离线校验与补全。
- **Windows 笔记工具插件**：可通过插件管理器安装笔记代码检查与格式化所需组件。
- **Windows BusyBox 终端**：支持通过插件安装 BusyBox 本地 Shell，并使用独立终端与分屏。

### 体验优化

- 笔记分组默认折叠，刷新和搜索后保留手动展开状态。
- 增强各主题下标签页、会话列表及内嵌笔记的选中对比度。
- 笔记工具组件下载遇到临时网络中断时自动重试。

### 问题修复

- 修复 Windows 截图粘贴至部分应用后画面偏移的问题。
- 修复笔记切换当前行后高亮边缘残留的问题。
- 修复笔记检查结果无法通过 Enter 键定位的问题。
- 修复 YAML 补全候选未及时更新的问题。
- 修复 Windows 笔记插件运行时锁竞争的问题。

## 2026-12-16 · 3.2.40

更新周期：2026 年 12 月 10 日—16 日

### 新增功能

- **笔记空间 JSON 工具**：新增格式校验、格式化、代码折叠、大纲导航及 JSON Pointer 复制。
- **JSON 查询与编辑**：支持 JSONPath 查询、结构化节点编辑、本地 Schema 校验与补全，以及语义差异比较。
- **数据转换与导出**：支持 JSON 数组表格查看、JSON/YAML 转换预览及 CSV 导出。
- **JSON 自动格式化**：支持保存和粘贴时自动格式化，可分别开关，保留撤销能力。
- **Shell、YAML 与 Terraform 工具**：支持 Shell 语法检查、本地 YAML Schema 校验及 HCL 格式化预览，检查结果可定位至对应内容。
- **桌面插件管理**：支持插件下载、安装、本地导入、卸载和配置；提供离线 OCR 插件及 Windows 笔记空间运行组件。

### 体验优化

- **主题选中状态更清晰**：统一增强标签页、会话列表及内嵌笔记的选中对比度。
- **截图预览更清晰**：改善缩小预览时细线和文字的显示效果，导出图片保留原始像素。
- **会话列表更易阅读**：加宽侧栏默认宽度，让分组后的会话名称显示更完整。
- **插件安装更便捷**：内置 OCR 下载源与签名校验，插件独立保存；笔记运行组件下载遇到临时网络中断时自动重试。
- **macOS 系统要求调整**：最低支持版本调整为 macOS 13.0。

### 问题修复

- 修复 Windows 截图粘贴至部分应用后画面偏移的问题。
- 修复笔记当前行高亮切换后残留边缘的问题。
- 修复笔记检查结果无法通过 Enter 键定位的问题。
- 修复会话侧栏使用鼠标滚轮时可能大幅跳动的问题。
- 修复会话搜索误匹配公共存储路径，导致结果及数量不准确的问题。
- 修复插件列表操作按钮在部分缩放设置下显示拥挤的问题。

## 2026-12-15 · 3.2.39

更新周期：2026 年 12 月 10 日—15 日

### 新增功能

- **桌面插件管理**：新增统一插件管理入口，支持下载、安装、本地导入、卸载和配置，并可直接打开插件存储目录。
- **离线 OCR 插件**：支持在线下载或导入签名插件包，安装后可离线识别截图文字；插件独立保存，应用更新后仍可使用。

### 体验优化

- **截图预览更清晰**：改善缩小预览时细线和文字的显示效果，导出图片与剪贴板图片保留原始像素。
- **会话列表更易阅读**：加宽侧栏默认宽度，让分组后的会话名称显示更完整，同时保留手动调整能力。
- **插件下载更便捷**：内置 OCR 插件下载源，保留自定义下载地址，并自动校验插件包签名。
- **macOS 系统要求调整**：最低支持版本调整为 macOS 13.0。

### 问题修复

- 修复会话侧栏使用鼠标滚轮时可能大幅跳动的问题。
- 修复会话搜索误匹配公共存储路径、出现无关结果及数量统计不准确的问题。
- 修复插件列表操作按钮与下拉箭头在部分缩放设置下显示拥挤的问题。

## 2026-12-15 · 3.2.38

更新周期：2026 年 12 月 10 日—15 日

### 体验优化

- **会话列表更易阅读**：加宽会话侧栏默认宽度，让分组缩进后的会话名称显示更完整，同时保留手动调整宽度的能力。
- **macOS 系统要求调整**：最低支持版本调整为 macOS 13.0。

### 问题修复

- **会话搜索更准确**：修复关键词命中公共存储路径时出现无关结果的问题，改善已保存会话和运行中会话的搜索及数量统计。

## 2026-12-10 · 3.2.37

更新周期：2026 年 12 月 3 日—9 日

### 新增功能

- **截图与编辑**：支持自由区域、整屏、工作台及终端可见区域截图，可添加标记、遮挡敏感内容、复制图片或保存 PNG。
- **截图文字识别**：支持中英文识别、局部识别、文字编辑与复制；macOS 新增离线备用识别能力。
- **SSH 主机状态监控**：状态栏展示当前 Linux SSH 主机的 CPU、内存、运行时间及根目录磁盘使用情况，支持关闭显示。
- **统一快捷键设置**：集中配置工作台、终端、SFTP、编辑器及工具快捷键，支持即时生效、冲突提示和恢复默认。
- **工作区显示控制**：支持隐藏会话侧栏和菜单栏；全屏时菜单自动隐藏，悬停可唤出。
- **终端缓存截图**：支持导出当前终端保留缓存的截图，并选择分页及范围。
- **玄黑主题**：新增近黑底色与低饱和雾紫强调色主题。

### 体验优化

- **工作台 UI 重新设计**：统一主导航、会话侧栏、标签页、连接配置和底栏，优化信息层级、操作布局及状态反馈。
- **功能界面焕新**：优化 SSH、RDP、串口、S3、Kubernetes、笔记、架构图、工具站点及助手界面，改善主题与字号适配。
- **Pod 检查器优化**：支持摘要、YAML 和事件切换，优化表格列宽、文字排版与键盘选行体验。
- **截图选区优化**：支持在画布中选择工作台内的终端窗格，改善选区定位与局部文字识别体验。
- **阅读体验提升**：提高未选中标签标题的对比度，优化助手问答间距、终端引用及命令块布局。
- **远程授权提示**：展示过期授权及续期指引，便于了解连接不可用的原因。

### 问题修复

- 修复截图删除最后一个选区后无法继续框选，以及删除标记后编号重复的问题。
- 修复局部文字识别时画布位置变化，以及部分彩色终端文字识别为空的问题。
- 修复截图编辑器小窗口文字裁切、来源列表文字省略及切换语言后错误提示丢失的问题。
- 修复部分 macOS Intel 环境切换截图来源时可能崩溃的问题。
- 修复 Wayland 截图期间移除显示器后请求未及时结束的问题，完善不支持区域截图时的提示。
- 修复菜单提示与 SSH 状态信息重叠，以及状态百分比显示不完整的问题。
- 恢复笔记查找快捷键，支持 Escape 关闭查找栏。
- 修复 Kubernetes 操作栏缩放异常、RDP 画面比例与状态提示排版，以及工具站点编辑校验时的焦点异常。

## 2026-12-08 · 3.2.35

更新周期：2026 年 12 月 3 日—8 日

### 新增功能

- **统一快捷键设置**：集中配置工作台、终端、SFTP、编辑器及工具快捷键，支持即时生效、冲突提示和恢复默认。
- **工作区显示控制**：支持隐藏会话侧栏和菜单栏；全屏时菜单自动隐藏，悬停可唤出。
- **终端缓存截图**：支持导出当前终端保留缓存的截图，提供分页及范围选择。
- **玄黑主题**：新增近黑底色与低饱和雾紫强调色，保留原有主题。

### 体验优化

- **工作台 UI 重新设计**：统一主导航、会话侧栏、标签页、连接配置和底栏，重新梳理各功能界面的布局、层级与状态反馈，提升整体视觉一致性。
- **功能工作区焕新**：优化 SSH、RDP、串口、S3、Kubernetes、笔记、架构图、工具站点及助手界面，改善主题与字号适配。
- **Pod 检查器优化**：支持摘要、YAML 和事件切换，改善事件换行、状态徽标及文字可读性。
- **助手阅读体验**：优化问答间距、终端选区引用及命令块布局。
- **远程授权提示**：展示过期授权及续期指引，便于了解连接不可用的原因。

### 问题修复

- 恢复笔记查找快捷键，支持 Escape 关闭查找栏。
- 修复 Kubernetes 操作栏在缩放期间的重入问题。
- 修复 RDP 画面比例及连接状态卡的文字、地址和按钮排版问题。
- 修复工具站点编辑校验时的焦点异常，改善分页和网址操作布局。

## 2026-12-02 · 3.2.34

更新日期：2026 年 12 月 2 日

### 新增功能

- **会话独立文本录制**：支持从终端右键菜单启停文本记录，各会话独立保存；标签红点提示录制状态，断开时完成收尾。

### 体验优化

- 录制期间突出显示录制菜单及对应停止操作，便于识别当前状态。
- **AWS SSM（开发预览）**：标签默认使用实例会话名称，重名自动编号，支持独立重命名。
- SSM 分屏菜单整合文本录制入口，各窗格可独立录制。

### 问题修复

- 修复 SSM 标签关闭确认及断开后重连行为，支持通过 Enter 或菜单在原窗格重新连接。
- 修复 SSM 空闲判断未正确反映本地操作的问题。

## 2026-12-01 · 3.2.33

更新周期：2026 年 11 月 30 日—12 月 1 日

### 新增功能

- **MCP 远端程序执行**：授权客户端可通过已打开的 SSH 会话执行远端程序，保留命令拦截、退出码及输出记录。
- **命令时限设置**：支持设置并保存 MCP SSH 命令执行上限，即时生效。
- **架构图名称定位**：可将名称放置在图标上、下、左、右四侧。

### 体验优化

- 简化架构图选中标记，优化接线手柄与拖动时的连线跟随。
- **AWS SSM（开发预览）**：新增授权倒计时，完善 SSO 续期、登录用户显示和断开原因提示。
- 改善 SSM 分屏布局、窗口尺寸同步及文件编辑器悬浮操作。
- 补齐临时 SSH 标签的悬浮连接详情。

### 问题修复

- 修复 SSH 命令执行时限未正确生效的问题。
- 修复 SSM 复制、中断、粘贴及挂起快捷键未作用于当前窗格的问题。
- 修复架构图画布扩展后，拖动中的连线端点未同步更新的问题。
- 修复 macOS Zsh 部分提示符图形被裁切或替换显示的问题。

## 2026-11-29 · 3.2.30

更新日期：2026 年 11 月 29 日（最新增量）

### 体验优化

- 减少启动时的菜单、托盘及隐藏助手初始化，降低资源占用，助手面板按需加载。
- 优化 Windows 便携 ZIP 和 Ubuntu DEB 压缩，减少下载体积。
- macOS 新增可选 tar.xz 下载，同时保留 DMG 安装方式。
- **AWS SSM（开发预览）**：完善分屏、标签重命名、克隆连接、终端属性及记录操作，各窗格独立管理。

### 问题修复

- 修复 SSM 嵌套分屏尺寸及四方格对齐异常。
- 改善 SSM 连接成功后的输入焦点与命令拦截提示。
- 修复重命名后台 SSM 标签时误改当前标签的问题。

## 2026-11-29 · 3.2.29

更新周期：2026 年 11 月 22 日—29 日（增量）

### 新增功能

- **Markdown 预览**：支持离线 Mermaid 图表和 GitHub 风格提示块，渲染失败时保留源码展示。
- **SSH 配置快捷入口**：可直接进入凭据、私钥及跳板代理管理，修改后刷新当前表单。
- **连接系统图标**：识别并缓存 SSH、RDP 主机操作系统图标。
- **授权版本**：新增标准版、专业版和企业版授权组合，兼容已有旧版授权。
- **AWS 云实例（开发预览）**：完善企业登录、账户角色选择、区域切换及独立 SSM 会话。
- **鸿蒙电脑版（开发预览）**：推进 SSH、SFTP、笔记及工作台适配，新增离线图表预览与录像能力。

### 体验优化

- Markdown 预览保留滚动位置和分栏比例，改善宽表格、标题跳转及代码显示。
- 架构图导入创建独立可编辑副本，支持多页内容，画布随内容扩展。
- 优化会话标签栏滚动，减少浏览标签时误切换会话。
- 工具站点支持自定义标题背景色，统一 SSH 私钥相关文案。

### 问题修复

- 修复 Drawio 导入时文字、连线及标签布局不完整，以及连线颜色修改未生效的问题。
- 修复鸿蒙工作台部分下载、另存为及笔记附件导出失败的问题。
- 改善 Kubernetes Service 端口转发的后端选择及断开状态反馈。
- 修复 AWS 登录地址兼容、区域数据流连接及慢网络下授权超时的问题。
- 修复未登录时仍显示主窗口 iChat 入口的问题。

## 2026-11-22 · 3.2.28

更新周期：2026 年 11 月 21 日—22 日（增量）

### 体验优化

- 简化新建串口连接流程，优先填写端口，通信参数沿用默认值并可按需调整。
- 统一 SFTP 入口及标签页名称，明确区分“文件管理”和“命令行”，改善中英文界面一致性。

### 问题修复

- 修复首次使用或会话列表为空时，部分可用连接分类未显示的问题。
- 修复 Linux 串口在空闲期间对端断开后未及时识别的问题，避免界面仍显示连接有效。

## 2026-11-21 · 3.2.27

更新周期：2026 年 11 月 20 日—21 日（增量）

### 体验优化

- 会话列表滚动更平滑，改善触控板与鼠标滚轮的小幅滚动反馈。
- 会话标签标题跟随全局字号，悬停可查看连接名称、协议、地址、目录与标签。
- 优化架构图网格在不同主题和缩放比例下的清晰度，工具文字跟随界面字体设置。
- S3 SSH 代理建连与清理在后台处理，减少连接准备期间的界面等待。

### 问题修复

- 修复会话和目录拖动无法正常开始、放下后落入错误目录的问题，改善自动展开与边缘滚动。
- 修复 S3 上传预检查在为前台 SFTP 让行时误报超时的问题。
- 修复 S3 状态、同步提示及上传错误详情切换语言后仍显示旧语言的问题。
- 改善多主题文字对比度，修复 S3 目录树主题适配及部分翻译遗漏。

## 2026-11-20 · 3.2.26

更新周期：2026 年 11 月 19 日—20 日（增量）

### 新增功能

- **终端配色**：新增“炭夜流光”，采用炭灰背景与鲜明 ANSI 色板，支持中英文名称，保留原默认主题。
- **S3 角色切换（开发预览，未发布）**：新增兼容 AWS STS 的角色配置与身份切换，支持自定义 STS 地址、独立网络路由和临时凭据续期。

### 体验优化

- S3 同步及中断恢复保留任务原身份，切换前验证身份，运行任务期间限制切换。
- 提供角色配置离线降级与恢复工具，恢复的任务需手动启用后继续。

### 问题修复

- 修复运维 MCP 菜单在中英文切换后未及时更新的问题。
- 修复 S3 角色请求取消或完成时，关闭页面可能引发的异常。

## 2026-11-19 · 3.2.25

更新周期：2026 年 11 月 11 日—19 日（增量）

### 新增功能

- **架构图编辑**：新增跨文档复制粘贴、批量样式、对象搜索、页面与图层管理，以及打印和导出选项。独立文本框支持调整大小和垂直对齐。
- **笔记编辑**：新增 Markdown 快捷操作、普通及正则搜索、行编辑、缩放和自动换行，支持将文件拖入笔记分组。
- **桌面运维 MCP**：新增本地服务管理界面，可发放限定权限的访问密钥，查看审批、执行历史和审计记录。
- **Linux 安装包**：新增 Ubuntu 24.04 amd64 DEB 与 TencentOS 4 x86_64 RPM 打包支持。

### 体验优化

- 笔记空间并入会话管理侧栏，共用搜索和滚动区域，分类、目录和文件层级更清晰。
- 架构图文本等工具完成一次操作后自动回到选择模式；选中对象时保持画布位置稳定。
- 改善超长单行文本的编辑响应，并为 S3 浏览失败提供更明确的错误说明和重试入口。
- **笔记空间 PDF 调整**：停止在笔记空间内新建、打开和导入 PDF；已有 PDF 可原样导出，通用文件预览仍可使用。

### 问题修复

- 修复复制 SSH 连接时未沿用源标签页名称的问题，改善交互式 SSH 终端的 256 色兼容性。
- 修复远程抓包页面首次打开时默认保存路径为空的问题，改善 Ubuntu 上获授权抓包的兼容性。
- 修复凭证管理页面与键盘导航不同步，以及 macOS 全屏时标题栏颜色异常的问题。
- 修复 Linux 旧版配置迁移可能遗漏设置的问题，改善试用状态保存。
- 修正 iChat 设备注册被拒绝时的提示，指导用户重新获取注册授权码。

## 2026-11-11 · 3.2.24

更新周期：2026 年 11 月 10 日—11 日

### 新增功能

- 远程抓包工作区：在支持的 SSH 环境中，可按网卡、协议、地址或端口筛选流量，查看抓包状态与预览，并保存为 PCAP 文件。
- 数据包详情：列表展示常用协议头字段，支持组合搜索和查看单包详情，便于定位目标流量。

### 体验优化

- 抓包使用独立 SSH 连接，无需保持原终端打开；同一连接配置复用抓包页面，关闭前可先停止并保存。
- 支持连续抓包、完成后自动保存，以及恢复符合条件的下载任务。工具缺失与权限不足分别提示。
- 只读架构图可直接创建可编辑副本，保留原文件；放置容器后自动回到选择状态。

### 问题修复

- 修复 Windows 抓包时远端路径被按本地格式处理，以及数据包详情字段被遮挡的问题。
- 修复架构图对象和曲线连线可能越出画布边界的问题。
- 修复 iChat 重新登录或刷新会话后，旧的证书信任检查结果可能影响当前会话的问题。

## 2026-11-09 · 3.2.23

更新周期：2026 年 11 月 3 日—9 日

### 新增功能

- **架构图工作区**：可从本地会话树新建、保存和打开架构图，内置 7 个可编辑示例。支持将兼容的 Drawio 文件导入为独立副本，并导出 PNG、JPEG、SVG、PDF 和 Drawio 等格式。
- **架构图编辑与演示**：新增分类图标库、搜索与收藏，支持容器嵌套、连线吸附、对齐分布、对象锁定、撤销重做及全屏演示。可调整文字大小与颜色，也可单独移动标签。
- **进程与运行资源**：在已启用该功能的版本中，可集中查看应用进程、终端会话、打开的文件和 SFTP 任务，按类型、状态或标签页筛选，并关闭或取消支持的资源。
- **本地终端透明背景**：支持调整透明度并实时预览，取消时恢复原效果；保存后的配置可由新建终端和分屏继承。

### 体验优化

- 优化架构图多选拖动、画布缩放和平移，改善大图编辑响应；画布、全屏演示和导出背景跟随主题。
- 本地终端主题、字号和背景等设置可即时预览，无需重启当前 Shell；浮动编辑窗口的背景透明度可调至 0%。
- 隐藏会话来源后，空侧栏会释放空间，让主工作区更宽。
- 停用会话配置的腾讯云 COS 备份与同步。独立本地备份仍可使用；已有本地备份和云端快照不会自动删除，通用 S3/COS 文件管理不受影响。

### 问题修复

- 修复 Windows 下部分架构图无法保存的问题，改善连线端点吸附、节点移动后连线更新及新建图形打开行为。
- 修复架构图工具栏在窄窗口中被裁切、触控板双指平移误触缩放，以及部分主题下画布和演示文字不易辨认的问题。
- 改善终端透明背景下发灰或空心的文字显示，保留命令显式设置的 ANSI 背景色。
- 修复资源列表筛选状态不一致、SFTP 传输进度更新滞后，以及任务结束后失效操作仍可点击的问题。
- 修复笔记文件分组变为单条时选中状态丢失的问题，保留存储迁移后的版本冲突提示。
- 完善附件续传时的下载范围、完整性及目标路径检查，避免失效请求继续写入文件。

## 2026-11-02 · 3.2.22

### 新增功能

- **本地终端分屏**：支持向右、向下及网格分屏，各面板独立运行，可单独最大化、还原和关闭。

### 体验优化

- 增强 22 套界面主题的文字对比度，改善浅色与深色主题下的阅读体验。
- 优化终端正文及加亮文字的清晰度。
- **Office 功能调整**：移除内置 Office 创建、导入、预览和编辑功能；已有文件保留，可通过“导出副本”取回原件。

### 问题修复

- 修复状态栏网络速率标记占用过多空间的问题，宽度随内容调整。
- 修复笔记右键菜单及文件类型子菜单出现多余矩形边框的问题。

## 2026-11-02 · 3.2.21

### 体验优化

- 新建 SSH 连接时默认选中当前分类目录，减少重复选择，仍可手动调整。

### 问题修复

- 修复 macOS 安装版命令提示组件缺失导致的 SSH 登录等待，以及命令、参数提示不可用问题。

## 2026-11-01 · 3.2.20

更新周期：2026 年 10 月 26 日—11 月 1 日

### 新增功能

- **连接显示管理**：支持按 SSH、RDP、串口、Kubernetes、S3 类型显示或隐藏连接，并记住选择；新增本地、远程来源显示开关及快捷键。
- **更多终端主题**：新增柔和、科技及粉色等多种配色，主题名称支持中英文显示。
- **SSH 只读命令提示**：为部分未适配原生补全的 Linux Shell 提供命令名提示，不改变原有按键和输入内容。
- **消息通知入口**：新增主题化通知铃铛、未读标记及动态提醒。
- **执行进度展示**：完善实时执行过程树、审批信息及参数说明，方便了解任务进展。

### 体验优化

- 扩展命令提示对部分 Alibaba Linux、TencentOS 和 Amazon Linux Bash 环境的适配。
- 加快 Windows SSH 命令及参数提示，改善提示浮层的主题同步和边缘定位。
- 会话命令提示默认关闭，可按需启用，已保存的明确设置保持不变。
- 改善 Windows 终端透明效果，采用清晰无模糊显示，并增强透明背景下文字可读性。
- 优化小屏幕及多显示器下的配置窗口位置、密码提示尺寸和表单布局。
- 完善远程主机编号、空列表及连接失败说明，补齐语言切换时的翻译。
- Windows 便携版与安装版分别提供下载，优化 macOS 安装镜像压缩。

### 问题修复

- 修复 Windows PowerShell 终端在部分启动环境下打开后立即退出的问题。
- 修复 SSH 默认进入主目录时，原生登录流程可能被改变的问题。
- 修复命令提示初始化、取消及重连过程中的异常，及时清理取消查询的残留进程。
- 修复 macOS 终端部分控制按键输入异常，以及关闭会话属性后焦点未返回终端的问题。
- 修复 Windows 透明效果作用窗口不正确、透明度偏差及影响原生标题栏的问题。
- 修复连接属性窗口出现在错误屏幕、工具与配置窗口未居中显示的问题。
- 修复退役设备重新注册及远程主机列表空白区域缺少刷新入口的问题。
- 修复消息中心语言切换不完整、会话 Agent 名称未及时更新的问题。

## 2026-10-26 · 3.2.19

更新周期：2026 年 10 月 20 日—26 日

### 新增功能

- **终端命令提示**：为受支持的 Zsh、Bash 和 PowerShell 环境提供命令、路径及参数候选，支持键盘选择、确认替换和分页浏览。
- **动态参数发现**：根据命令帮助文档生成选项和子命令提示，支持 Windows SSH 远端 Bash。
- **主机命令策略**：支持按主机独立管理、复制命令规则，并检测配置冲突。
- **标签组合筛选**：支持多个 Key/Value 条件搜索、关联数量展示及结果去重。
- **助手会话管理**：支持会话重命名、默认 Agent 与模型记忆，以及工作模式选择。

### 体验优化

- 加快助手历史恢复，最近消息优先显示，较早消息按需加载。
- 精简助手布局，终端分析可直接加入当前会话；执行过程中持续展示输出。
- 优化命令提示响应、缓存及重连恢复，改善字体、语言切换和窗口边缘显示。
- 完善助手复制反馈、审批提示及执行失败说明，定期刷新可用 Agent。
- 优化小屏幕窗口、侧栏及命令规则布局，Wiki 支持内嵌阅读。
- Windows 便携版与安装版分别提供下载包，方便按需选择。

### 问题修复

- 修复 Windows 本地终端启动、退出及交互异常，改善中文输入、Unicode 显示、复制和搜索。
- 修复清空终端时意外执行待输入命令的问题。
- 修复命令提示重复回显、旧候选干扰输入，以及取消、断连和焦点切换后的恢复异常。
- 修复助手 Emoji 绘制及本地会话存储反复触发钥匙串授权提示的问题。
- 修复笔记更新后页面未刷新，以及凭据刷新时丢失操作意图的问题。
- 修复侧栏标题重叠、控件裁切、主机规则保存及连接名称显示异常。
- 修复关闭 SFTP 工作区时可能崩溃的问题。

## 2026-10-20

### 新增功能

- **标签组合筛选**：支持多个 Key/Value 条件组合搜索，展示关联数量、单独移除条件，并自动去重连接结果。

### 体验优化

- 将会话分组切换整合至标题栏菜单，节省侧栏空间。
- 标签分组仅显示已关联连接的项目，减少空分组干扰。
- 优化标签快捷菜单样式，保持主题一致。

### 问题修复

- 修复窄侧栏下长标题与会话数量重叠的问题，支持自动省略及悬停查看。
- 修复字号调整后标题宽度异常扩张的问题。
- 修复标签快捷菜单出现多余窗口边框的问题。

## 2026-10-19

### 新增功能

- **Key/Value 会话标签**：支持跨 SSH、RDP、串口、Kubernetes、S3 等连接类型按项目分组和搜索。
- **统一标签管理**：每个 Key 最多支持 5 个候选值，每个会话最多设置 2 个标签，兼容已有标签。
- **导航快捷键**：支持切换笔记空间、工具网站及标签显示，macOS 使用 ⌘3、⌘4、⌘5，Windows/Linux 使用 Ctrl+3、Ctrl+4、Ctrl+5。
- **连接创建快捷键**：为 Kubernetes、串口、命名管道及 RDP 文件入口新增快捷键。

### 体验优化

- 优化会话侧栏宽度，为主要工作区保留更多空间，长连接名称可悬停查看。
- 笔记导航支持独立隐藏与恢复，保留编辑页及原有布局。
- 优化标签编辑、管理列表及悬浮提示。
- 标签分类纳入配置备份与 COS 快照。

## 2026-10-18

### 新增功能

- **60 天试用期**：试用期由 45 天延长至 60 天，符合条件的已有记录沿用原起始日期计算。

### 体验优化

- 优化全局字号与高缩放布局，减少文字挤压，搜索和分页操作支持自动换行。
- 改善 Windows Office 文档输入、滚动及鼠标滚轮翻阅体验。
- 改善 Windows 重装后的授权状态保留与恢复，恢复时仍需校验授权有效性及设备匹配。
- 精简 Windows 安装包，减少下载体积。

### 问题修复

- 修复 Windows 本地终端交互异常，恢复命令编辑、历史记录、退格及 Ctrl+C。
- 修复状态栏主题颜色及部分文字缩放异常。
- 修复 Windows Office 编辑、保存及重新打开过程中的兼容性问题。
- 修复 Windows PDF、HTML 预览无法正常打开及便携包运行组件缺失的问题。
- 修复 Drawio 滚动越出预览区域的问题，完善 Windows 文件访问路径保护。

## 2026-10-17

### 新增功能

- **统一脚本工作区**：集中编辑脚本、选择 SSH 会话、查看发送历史与输出，支持草稿保留和失败目标重试。
- **脚本分类与高亮**：支持分类管理、批量移动，以及 Shell、Python、Perl、PHP、JavaScript、HTML 六种语言高亮。
- **多主机命令规则**：支持全局及主机规则管理、批量主机选择、规则差异查看和保存冲突检测。
- **会话日志检索**：支持跨记录搜索、匹配跳转、详情查看及完整记录复制。

### 体验优化

- 优化主题切换、字体缩放与文字对比度，减少布局抖动和控件裁切。
- macOS 原生标题栏及文件选择窗口跟随应用主题。
- 脚本输出支持 ANSI 颜色显示，完善目标会话选择与锁定保护。
- 精简网络计算器、会话日志、命令规则及 SSH 代理配置界面。
- 优化状态栏速率与流量统计显示，减少 macOS 安装包体积。

### 问题修复

- 修复连接无法复制粘贴到协议分类目录的问题。
- 修复双击 SSH 分屏标题意外改变布局的问题。
- 改善长连接名称显示，支持横向滚动查看。
- 修复脚本保存失败后未保存内容仍可能被发送的问题。
- 修复 Windows Word 编辑命令未正确作用于当前文档的问题。
- 完善英文翻译，修复部分窗口主题刷新及 S3 工具栏显示异常。

## 2026-10-16

### 新增功能

- **统一登录入口**：账号、iChat 与助手共用应用级登录窗口。
- **连接状态展示**：通过动态指示及详情查看平台连接状态。
- **iChat 会话跳转**：支持通过链接打开有权访问的目标会话。

### 体验优化

- 整合助手输入框、模型选择与操作工具栏，改善不同窗口尺寸下的布局。
- 将账号与 iChat 入口集中至菜单栏，移除重复入口。
- 优化账号控件及弹窗样式。

### 问题修复

- 修复 macOS 反复弹出审计密钥钥匙串授权提示的问题。
- 修复 Drawio 在窄窗口下的预览适配问题。
- 修复英文连接提示信息显示不完整的问题。
- 修复新建受管终端时的 Runner 选择，完善命令执行与审计记录关联。

## 2026-10-15

### 新增功能

- **SSH 多因素认证**：支持密码或私钥认证后的验证码输入，以及跳板连接两端的认证提示。
- **S3 对象管理**：新增目录树、搜索、分页、空目录创建及右键操作。
- **S3 批量与同步操作**：支持复制、移动、批量删除、同步计划预览及执行，并展示逐项结果。
- **S3 任务恢复**：支持查看持久化传输任务，核对并恢复可安全继续的中断任务。
- **Pod 异常诊断**：新增中英文诊断报告，汇总状态、事件与日志线索，支持归档及打印。
- **共享路由代理**：Kubernetes 与 S3 可共用 SSH 路由代理，支持实时流量统计及私钥文件选择。
- **连接目录管理**：支持按协议分组及默认目录迁移。

### 体验优化

- S3 扫描期间即可浏览、搜索和翻页，新建目录后无需全量刷新。
- 新增传输性能配置及前台任务优先策略，优化任务表列宽。
- 减少文件预览重复加载，改善 Office 基础编辑体验。
- 优化 SSH、RDP 隧道异常恢复及图标主题适配。

### 问题修复

- 修复 S3 上传后列表未刷新、加载失败后已读取内容不可浏览的问题。
- 修复 S3 上级目录导航、删除目录后定位及分页菜单显示问题。
- 完善 S3 权限、上传失败和 Region 重定向提示。
- 修复未就绪 Pod 诊断遗漏及主题切换后报告预览丢失的问题。
- 修复会话标题显示不完整、连接刷新后复制信息丢失的问题。
- 修复 Windows 配置读取、Office 运行组件加载及存储迁移续传问题。
