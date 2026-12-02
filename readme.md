# AgentSessions

本地优先的 AI 编码会话统一索引与检索工具。
A local-first unified index and search tool for AI coding sessions.
**全部数据留在本机，不上传、不联网。**（All data stays on your machine — nothing is uploaded, nothing goes online.）

自动发现本机已安装的 coding agent（Claude Code、OpenCode、WorkBuddy、Trae、Gemini CLI、Cline、Cursor 等 19 种），把散落各处的会话记录统一索引到一起，按项目聚合、按账号区分，支持从标题到思考过程的分层全文搜索——让你随时找回"那个活是在哪个工具里干的、当时是怎么聊的"。

 It automatically discovers the coding agents installed on your machine (Claude Code, OpenCode, WorkBuddy, Trae, Gemini CLI, Cline, Cursor, and 14 more — 19 in total), indexes all your scattered session records in one place, groups them by project and account, and supports layered full-text search from titles down to thinking traces — so you can always find "which tool did that task, and how exactly did I discuss it back then".

---

## 核心特性

### 会话主页：浏览 + 搜索一体（Gmail 式双态）

- 顶部搜索框常驻：空关键词即时间线，按 今天 / 昨天 / 7 天内 / 本月 / 更早 自动分组浏览
- 卡片上一眼看到：标题、工具、账号、项目、话题、轮次数、时间；支持按 Agent / 项目 / 账号 快速过滤
- 输入关键词自动切换为搜索结果态，从浅到深渐进披露：先搜会话标题，不够再搜主题、对话正文，最后搜 AI 思考过程——每一步都有状态提示，可手动继续加深
- 命中结果带层级徽标（标题 / 主题 / 正文 #2 / 思考 #2），点击直接跳到会话详情的对应轮次并高亮关键词
- 时间过滤预设（今天 / 本周 / 本月 / 自定义日期段）在搜索态生效；清空关键词即回到时间线
- 按 `/` 随时聚焦主页搜索框（兼容中文输入法），`Esc` 清空关键词或关闭详情

### 会话详情：完整回顾

- 完整对话渲染：用户消息、AI 回复、思考过程（默认折叠）、工具调用、文件变更
- **默认 Markdown 渲染**：标题/列表/表格/引用/链接/行内样式 + 代码高亮，一键切换原文模式（选择会记忆）
- 思考 / 工具 / 文件内容可按类型开关，只看你想看的
- 代码块语法高亮（零依赖实现，防注入）
- 会话内搜索 + 命中定位

### 导出与交接

- 一键导出 `.md` / `.json`，导出内容用自然语言组织（思考过程折叠、工具调用收进代码块），可直接归档或分享
- **上下文交接**：一键复制清洗后的上下文（去掉思考、工具调用、文件变更，只留对话），贴到其他工具里继续干活

### 项目与账号

- 同一工作目录的会话自动聚合为项目，支持重命名（显示"自定义"标记）
- 多账号区分：同一工具的工作号 / 个人号会话分开展示，支持手动映射命名与分类

### 统计

- 30 天活动趋势、Agent / 项目分布

### 省心后台

- 启动自动增量扫描（只处理新增/变更文件），间隔可配置（默认 5 分钟，可关闭）
- 状态栏实时显示：已索引 X 会话 · Y 项目 · Z Agent · 最后扫描时间
- 大文件保护：超过阈值（默认 50MB）的会话文件自动跳过
- 排除规则：贴一个目录路径或写 glob（`**/playground/**`），即可不索引某些项目

---

## 支持的 AI 工具

适配器分两类：**硬编码**（JS 适配器，一 agent 一文件）与**声明式清单**（JSON manifest 驱动通用格式引擎，无需写代码）；数据格式为私有加密的工具以占位状态支持（检测到安装但不解析内容）。详细解析方案见 [docs/agentList.md](docs/agentList.md)。

| 工具              | 状态           | 说明                                                                 |
| ----------------- | -------------- | -------------------------------------------------------------------- |
| Claude Code       | ✅ 完整支持   | 读取`~/.claude/projects`，含思考过程、工具调用、文件变更            |
| OpenCode          | ✅ 完整支持   | 读取`~/.local/share/opencode`（SQLite 主通道）                       |
| WorkBuddy         | ✅ 完整支持   | 读取`~/.workbuddy/projects`（国内/海外双数据目录）                   |
| Trae              | ✅ 完整支持   | 读取`~/.trae-cn`（hook 通道）                                        |
| Gemini CLI        | ✅ 完整支持   | 新旧双格式兼容（新版 JSONL + 旧版信封 JSON）                         |
| Cline             | ✅ 完整支持   | `~/.cline/data/tasks/`（三端共用）+ 旧版 VS Code globalStorage 兜底 |
| Roo Code          | ✅ 完整支持   | 与 Cline 共享任务解析，checkpoint git 目录自动跳过                   |
| Codex CLI         | ✅ 基础支持   | 读取`~/.codex/sessions`，解析 rollout JSONL 格式                    |
| CodeBuddy         | ✅ 完整支持   | CLI JSONL + serve 云端会话拉取（云端组件设置页按需下载，一次授权，失效红点提醒）；桌面版消息正文明文本地可读，元数据兜底 |
| 通义灵码 (Lingma) | ✅ 基础支持   | 读取`~/.lingma`，尝试解析 JSONL 格式会话文件                        |
| Trae SOLO 桌面版  | ✅ 基础支持   | 读取`AppData/Roaming/TRAE SOLO CN`，加密库能力受限                  |
| Copilot CLI       | ✅ 基础支持   | events.jsonl 多形状容错 + workspace.yaml 项目关联                    |
| Copilot VS Code   | ✅ 基础支持   | chatSessions delta journal 重放，cwd 由 workspace.json 解码          |
| Kiro              | ✅ 基础支持   | SQLite `conversations_v2` 主通道                                     |
| Cursor            | ✅ 基础支持   | `cursorDiskKV` 容错解析，每库多会话 + 多库遍历                       |
| MiMo Code         | ✅ 基础支持   | 声明式清单（sqlite 引擎），镜像会话过滤                              |
| Qwen Code         | ✅ 动态清单   | 声明式清单（jsonl 引擎）接入                                         |
| Continue.dev      | ✅ 动态清单   | 声明式清单（json 引擎）接入                                          |
| Aider             | ✅ 动态清单   | 声明式清单（markdown 引擎），按运行分段为多会话；扫描需手动指定目录  |
| Copilot JetBrains | ⏸ 占位        | 已安装 · 暂不支持索引（数据格式待解）                                |
| Windsurf          | ⏸ 占位        | 已安装 · 暂不支持索引（Cascade 内容加密）                            |
| Antigravity       | ⏸ 占位        | 已安装 · 暂不支持索引（加密 SQLite+protobuf）                        |

未识别 cwd 的会话归入"未分类"项目，不会丢弃；自定义安装路径可在设置页手动指定（输入框或目录选择框均可）。

---

## 安装与运行（从源码）

**环境要求**：Node.js **≥ 18.20.8**（推荐 20.x；Windows / macOS / Linux）。下限来自 CodeBuddy CLI（`@tencent-ai/codebuddy-code`，云端授权与会话拉取依赖它）：源码模式下它由本机 Node 直接运行，最低要求 18.20.8，版本过低会导致授权/云端功能静默异常（桌面安装包用户无需关心——自带 node.exe，云端组件按需下载后也跑在自带 node 上）。上限方面，唯一原生依赖 better-sqlite3 v9.x 的预编译二进制只覆盖到 Node 20（ABI 115），用 Node 22/24 会报 `NODE_MODULE_VERSION` 错配——届时需升级 better-sqlite3 到 v11+ 或 `npm rebuild better-sqlite3` 本地源码编译（需 VS 构建工具）。即：**18.20.8 ≤ Node < 22**，推荐 20.x。

**常见问题（切换 Node 版本后启动报错 / 扫描失败）**：本机升降级 Node 后，原生模块 ABI 与当前 Node 不匹配，两种典型报错：

- `NODE_MODULE_VERSION xxx was compiled against a different Node.js version`：`node_modules` 是在其他 Node ABI 下安装的
- `Could not locate the bindings file`：曾在不匹配的 Node 版本下执行过 `npm rebuild`，旧二进制被删除且源码编译未成功，包处于残缺状态

修复相同——切回要求的版本（≥ 18.20.8 的 18.x / 20.x），重装该包恢复与当前 ABI 匹配的预编译二进制：

```bash
npm install better-sqlite3@^9.6.0
```

注意：不要在不匹配的 Node 版本下 `npm rebuild better-sqlite3`，会删掉旧二进制后编译失败，反而造成残缺（见上）。打包同理：打包脚本会把**当前** `node.exe` 与按其 ABI 编译的原生模块一起打进载荷，两者必须一致（CI 已固定 Node 20）。

```bash
# 1. 安装依赖（根目录核心 + 前端）
npm install
cd ui && npm install && cd ..

# 2. 启动本地服务（REST 桥接，默认 127.0.0.1:18778）
npm run bridge

# 3. 启动前端（另开终端，默认 http://localhost:5173）
npm run dev:ui
```

打开浏览器访问 `http://localhost:5173`，首次启动 300ms 后自动开始增量扫描，状态栏可看到索引进度。

### 命令行用法

不想开 UI 时，CLI 一样能用：

```bash
npm run scan                                    # 扫描并索引全部已检测 agent
node src/cli.js scan --only claude-code         # 只扫描某个 agent
node src/cli.js detect                          # 列出本机检测到的 agent
node src/cli.js search "连接池" --depth 3       # 搜索（depth 1=标题 2=主题 3=正文 4=思考）
```

全局安装后可直接用 `as` 命令（见 package.json 的 `bin` 配置）。

---

## 配置

配置文件位于 `~/.agentsessions/config.json`（设置页可视化编辑，无需手改）：

| 字段                | 说明                                                                                                          | 默认   |
| ------------------- | ------------------------------------------------------------------------------------------------------------- | ------ |
| `excludes`        | 排除规则：无通配符按路径包含匹配（贴目录即排除其下所有会话），含`*` `?` `**` 按 glob 匹配，大小写不敏感 | `[]` |
| `autoScanMinutes` | 自动增量扫描间隔（分钟），`0` 关闭                                                                          | `5`  |
| `maxFileSizeMB`   | 大文件跳过阈值（MB），`0` 不限制（仅作用于逐会话文件；SQLite 主通道库如 opencode.db 不受此限制） | `50` |
| `agentPaths`      | Agent 会话目录手动指定（路径存在即纳入扫描；设置页支持目录选择框）                                            | `{}` |
| `accountMapping`  | 账号显示名与工作/个人分类映射                                                                                 | `{}` |
| `searchHotkey`    | 搜索快捷键                                                                                                    | `/`  |
| `manifestRepo`    | 远端适配器清单仓库 URL（声明式清单三源合并：用户目录 > 远端 > 内置；仅支持 https；填官方清单仓库链接即可，见 [官方清单仓库](#官方清单仓库pr贡献在线更新适配器)） | 空    |
| `manifestRefreshMinutes` | 远端清单刷新间隔（分钟）                                                                              | `60` |

索引数据库位于 `~/.agentsessions/agentsessions.db`，删除即重建索引（原始会话文件不受任何影响——本工具只读不改）。

---

## 开发

### 目录结构

```
agentSessions/
├── src/                  # 核心采集/解析（Node，CommonJS）
│   ├── detect.js         #   agent 安装检测（用户/远端清单同 id 可覆盖硬编码）+ 全量注册表
│   ├── manifest.js       #   声明式清单：schema 校验 + 三源合并（用户目录 > 远端 > 内置）
│   ├── engines.js        #   通用格式引擎：jsonl / json / sqlite / external / markdown
│   ├── scan.js           #   增量扫描调度（mtime+size 指纹；多库遍历 / 外部进程协议 / 单文件多会话）
│   ├── model.js          #   SQLite schema + 存储层（sessions/turns/subjects + FTS5）
│   ├── query.js          #   只读查询层（列表/详情/统计）
│   ├── search.js         #   L1-L4 分层搜索（标题/主题/正文/思考）
│   ├── config.js         #   ~/.agentsessions/config.json 读写 + 排除规则（agentPaths 白名单动态现算）
│   ├── purpose.js        #   会话主题归类（L2 种子）
│   ├── export.js         #   导出 md/json
│   ├── handoff.js        #   上下文清洗交接
│   └── cli.js            #   命令行入口
├── adapters/             # agent 适配器（一 agent 一文件）
│   ├── lib.js            #   共享工具：assembleTurns / buildSubjects / Cline 系任务解析等
│   ├── manifests/        #   内置声明式清单（qwen-code / continue-dev / mimo-code / aider）
│   ├── claude-code.js / opencode.js / workbuddy.js / trae.js   # 完整适配器
│   ├── codex.js / codebuddy.js / lingma.js / traework.js       # 基础适配器
│   └── gemini.js / cline.js / roo-code.js / kiro.js / cursor.js
│       / copilot-cli.js / copilot-vscode.js                    # 基础适配器（新增工具）
│       / copilot-jetbrains.js / windsurf.js / antigravity.js   # 占位适配器（含解析计划）
├── server.js             # REST 桥接（127.0.0.1:18778，原生 http，零框架）
├── scripts/
│   └── pack-backend.js   # 桌面打包：组装自包含后端载荷 → src-tauri/backend/
├── ui/                   # 前端（Vite + React + TypeScript）
│   └── src/
│       ├── views/        #   TimelineView / SearchView / SessionView / ProjectsView / StatsView / SettingsView
│       ├── api.ts        #   REST 封装
│       ├── lib.tsx       #   共享工具：fmtTime / highlight
│       └── highlight.ts  #   零依赖代码高亮
└── src-tauri/            # Tauri 桌面壳（打包用，配置见 tauri.conf.json）
```

### 常用命令

```bash
npm run bridge                # 启动 REST 服务
npm run dev:ui                # 启动前端开发服务器
cd ui && npx tsc --noEmit     # 前端类型检查（提交前必过）
node src/cli.js scan          # 命令行扫描
node src/cli.js search 关键词 # 命令行搜索
```

### 代码约定

- **后端**：CommonJS，内置模块用 `node:` 前缀；注释用中文；不引第三方依赖（目前唯一依赖 `better-sqlite3`）
- **前端**：React 函数组件 + hooks；除 Tauri 官方插件（如目录选择对话框）外**不新增运行时依赖**（图表纯 CSS、高亮零依赖是刻意为之）
- **适配器接口**：`sources()` 枚举会话文件 + `parseFile()` 单文件解析为统一会话模型；重复逻辑提取到 [adapters/lib.js](adapters/lib.js)，不要复制粘贴
- **清单引擎**：声明式清单由 [src/manifest.js](src/manifest.js)（校验 + 三源合并）与 [src/engines.js](src/engines.js)（格式引擎）协作驱动，新格式类工具优先写清单而非硬编码
- **只读原则**：绝不修改 agent 的原始会话文件

---

## 调试

### 桌面版前端调试

打包版内置 DevTools 入口（调试页面异常用）：**F12 / Ctrl+Shift+I** 随处切换，或 设置 → 调试 → 打开开发者工具。浏览器 dev 模式不劫持这两个按键，沿用浏览器自带 DevTools。

### 环境变量

| 变量                   | 说明           | 默认                                  |
| ---------------------- | -------------- | ------------------------------------- |
| `AGENTSESSIONS_DB`   | 索引数据库路径 | `~/.agentsessions/agentsessions.db` |
| `AGENTSESSIONS_PORT` | REST 服务端口  | `18778`                             |

调试时建议用独立库和端口，不碰真实索引：

```bash
$env:AGENTSESSIONS_DB="$env:TEMP\as-debug.db"; $env:AGENTSESSIONS_PORT="18999"; node server.js
```

### 图标

当前用的是`tauri init` 的默认 Tauri 图标，后续想换自己的图标，准备一张 1024×1024 PNG 执行`cd ui && npm run tauri icon <图片路径>` 即可全量替换。

### 常见问题

| 问题                        | 排查                                                                                          |
| --------------------------- | --------------------------------------------------------------------------------------------- |
| `better-sqlite3` 安装失败 | 需要 C++ 构建工具（Windows 装 VS Build Tools）；多数平台有预编译二进制，先重试`npm install` |
| 检测不到某个 agent          | 确认安装路径在支持列表；自定义路径到设置页配置`agentPaths`                                  |
| 某项目的会话没被索引        | 检查排除规则`excludes` 是否误命中；检查文件是否超过 `maxFileSizeMB`                       |
| 搜索结果不全                | 渐进披露默认先搜浅层，点"继续搜索正文/思考"或用`depth` 参数搜深层                           |
| 远端清单拉取失败            | 确认`manifestRepo` 为 https URL；桥进程控制台会输出失败原因；失败时自动回退内置/缓存清单 |
| 端口被占用                  | `AGENTSESSIONS_PORT` 换端口，或找到占用进程                                                 |
| 数据乱了想重来              | 删除`~/.agentsessions/agentsessions.db` 重新扫描即可，原始会话文件无损                      |

---

## 打包

桌面安装包基于 **Tauri 2**（配置见 [src-tauri/tauri.conf.json](src-tauri/tauri.conf.json)）：本地可打 Windows 包（NSIS / MSI），macOS / Linux 包由 CI 自动产出（见下文 CI 自动打包）。

**环境要求**：

- Rust（MSVC 工具链 `x86_64-pc-windows-msvc`——GNU 工具链链接 WebView2 会报 `export ordinal too large`，项目已在 `rust-toolchain.toml` 固定）
- Windows 需要 WebView2 Runtime（Win11 自带）
- 本地打包的 Node 版本须与安装依赖时一致：打包脚本会把当前 `node.exe` 与按其 ABI 编译的原生模块一起打进载荷，两者错配会导致安装包后端起不来（CI 已固定 Node 20，无此问题）。CodeBuddy CLI 不再打进安装包（设置页按需下载），其在桌面版运行于自带 node.exe 上，与打包机 Node 版本无关

```bash
cd ui && npm install && cd ..
npm install
cd ui && npm run tauri build   # 产出安装包（src-tauri/target/release/bundle/）
cd ui && npm run tauri dev     # 桌面壳开发模式
```

> 注意：`@tauri-apps/cli` 同时装在根目录与 `ui/` 的 devDependencies 中（CI 从根目录调用），`cd ui && npm run tauri`（脚本会自动回到项目根目录执行）与根目录 `npx tauri` 均可。

**国内网络必备**：首次打包时 Tauri 需从 GitHub releases 下载 NSIS / WiX 工具链，直连通常超时（报 `timeout: global`）。设置 GitHub 镜像后重试即可：

```bash
# Git Bash
export TAURI_BUNDLER_TOOLS_GITHUB_MIRROR="https://gh-proxy.com"

# PowerShell
$env:TAURI_BUNDLER_TOOLS_GITHUB_MIRROR="https://gh-proxy.com"
```

实测可用镜像（任选其一）：`gh-proxy.com` / `ghproxy.net` / `ghfast.top`。工具链会缓存到 `%LOCALAPPDATA%\tauri\`，首次下载成功后后续构建不再需要镜像。若走本地代理，也可改设 `HTTPS_PROXY`。

**自包含后端**：桌面安装包内置完整后端，无需目标机器安装 Node——`beforeBuildCommand` 自动执行 [scripts/pack-backend.js](scripts/pack-backend.js)，把 `node.exe` + `server.js` + `src/` + `adapters/` + 运行时依赖（`better-sqlite3` 等，已裁剪 sqlite 源码）组装为 `src-tauri/backend/`（约 110–130MB，大头是 node.exe，随平台与 Node 版本浮动，已 gitignore），由 `tauri.conf.json` 的 `resources` 打进安装包。CodeBuddy 云端组件**不在**安装包内：设置页显式触发按需下载（GitHub Release 分发件，附 sha256 校验与镜像回退），安装到 `~/.agentsessions/cli/`，本地会话索引不受影响。桌面版启动时自动拉起该桥进程（`127.0.0.1:18778`），期间界面显示启动过渡屏（就绪即自动进入主界面），退出时自动回收进程；自带 node 也保证了 `better-sqlite3` 原生模块与运行时 ABI 严格一致。dev 模式（`tauri dev`）同样会自动拉起仓库根目录的 `server.js`。

### CI 自动打包（GitHub Actions）

推送 `v*` 标签（或在 Actions 页手动触发并填版本号）即自动构建三平台安装包并发布 Release，流程见 [.github/workflows/build.yml](.github/workflows/build.yml)：

| 平台              | 安装包产物   |
| ----------------- | ------------ |
| Windows x64       | NSIS + MSI   |
| macOS Apple Silicon | App + DMG  |
| Linux x64         | DEB + AppImage |

- **产物命名随 tag**：CI 用 tag 版本覆盖 `tauri.conf.json` 的静态 `version`（如推 `v0.2.0` 产出 `AgentSessions_0.2.0_x64-setup.exe`）
- **发布流程**：构建期间产物挂在 draft release（也可在 Actions 页的 Artifacts 直接下载），三平台全部成功后自动转正式发布；任一平台失败则保持 draft 便于排查
- **macOS 未签名**：首次打开需右键 → 打开绕过 Gatekeeper；要正式分发需自行配置 Apple Developer ID 签名与公证
- Linux 包用 ubuntu-22.04 构建，兼容 glibc ≥ 2.35 的发行版

> 日常开发无需打包：`npm run bridge` + `npm run dev:ui` 即可（或 `cd ui && npm run tauri dev`，桌面壳开发模式会自动拉起后端）。

---

## 贡献

欢迎贡献，特别是**新 agent 适配器**——这是本工具的核心生态。接入方式按优先级：**声明式清单 > 硬编码适配器 > 占位适配器**。

### 方式一：声明式清单（优先，无需写代码）

会话数据是规整 JSONL / JSON / SQLite / Markdown 之一的工具，写一个 JSON 清单即可接入：

1. **编写清单**：参考 [adapters/manifests/](adapters/manifests) 下的内置示例（`qwen-code.json` / `continue-dev.json` / `mimo-code.json` / `aider.json`），声明 agent id、检测规则、格式引擎与字段映射
2. **本地验证**：放到 `~/.agentsessions/adapters/`（用户清单目录，优先级最高），`node src/cli.js detect` 确认识别 → 扫描验证
3. **合入内置 / 在线分发**：PR 提交到 `adapters/manifests/`（随包内置，发版生效）；新工具适配也可直接 PR 到[官方清单仓库](#官方清单仓库pr贡献在线更新适配器)（合并即在线生效，无需等发版；远端清单出于安全考虑不允许声明 external 引擎）

#### 官方清单仓库（PR 贡献，在线更新适配器）

适配器清单集中维护在官方仓库[agentsessions-manifests](https://github.com/odayou/agentsessions-manifests)，所有使用者共享同一份在线清单，PR 合并即全量生效，无需重新发布客户端：

- **使用者**：设置页「适配器清单（远端仓库）」填入官方链接即可（或配置 `manifestRepo` 字段）：
  `https://raw.githubusercontent.com/odayou/agentsessions-manifests/main/agent-manifests.json`
  刷新间隔由 `manifestRefreshMinutes` 控制（默认 60 分钟，拉取失败自动回退内置/缓存）
- **贡献者**：fork 官方清单仓库 → 在 `agent-manifests.json` 的 `manifests` 数组中新增/修正清单条目 → 提交 PR；合并后所有用户在下一个刷新周期自动获得
- **仓库维护者**：审阅并合并 PR；仓库种子文件即 [docs/manifest-repo/agent-manifests.json](docs/manifest-repo/agent-manifests.json)（顶层 `{"manifests": []}`）
- 合并优先级：用户目录（`~/.agentsessions/adapters/`，本地试验/私有清单用）> 远端 > 内置，同名 id 高优先级覆盖。用户/远端清单与硬编码适配器同 id 时也由清单接管 detect/scan，硬编码仅在清单加载失败时回落——不需要移除内置适配器即可在线调整解析细节

#### 适配器发现 Skill（给 AI 用的接入助手）

仓库 [skills/agentsessions-adapter](skills/agentsessions-adapter) 提供一份 Claude Code / CodeBuddy 技能：按关键字定位新工具的会话文件、判定格式引擎、生成声明式清单并跑 detect/scan/search 验证。`.skill` 文件作为 Release 资产分发（`npm run build:skill` 本地可构建），设置页有下载入口；**技能不进客户端打包体**，更新技能无需升级客户端。适配器本身仍通过上面的清单仓库在线交付给所有安装用户。

### 方式二：硬编码适配器

数据格式复杂（多形状容错、多库遍历、重放逻辑等，参考 `claude-code.js` / `cursor.js`）：

1. **注册检测**：在 [src/detect.js](src/detect.js) 的 `AGENTS` 中添加安装检测（目录存在 / 可执行文件存在即视为已安装）
2. **实现适配器** [adapters/&lt;agentId&gt;.js](adapters)：
   - **完整/基础适配器**（参考 `claude-code.js` / `codex.js`）：导出 `id` / `label` / `sourceDir` / `sourceFormat` / `sources()`（枚举会话文件）/ `parseFile()`（解析为统一会话模型：session + project + turns + subjects）
   - **占位适配器**（参考 `windsurf.js`）：只导出 `id` / `label` / `placeholder` / `plan`（解析思路备注），设置页会显示"已安装 · 暂不支持索引"
   - 通用逻辑用 [adapters/lib.js](adapters/lib.js) 的 `assembleTurns` / `buildSubjects` / `parseClineStyleTaskDir` 等，不要复制粘贴
3. **清单同步**：`agentPaths` 白名单与设置页 agent 列表均为动态生成（`src/config.js` 的 `knownAgents()` 与 `detect.js` 的 `agentRegistry()` 自动并入），无需手工维护；硬编码 agent 只要注册进 `AGENTS` 即全部生效
4. **验证**：`node src/cli.js detect` 确认检测 → `node src/cli.js scan --db <临时库>` 确认解析数量与轮次 → `node src/cli.js search <关键词> --db <临时库>` 确认可搜 → 清理临时文件

### 提交前检查

- [ ] `cd ui && npx tsc --noEmit` 零错误
- [ ] 后端改动跑了 CLI 冒烟（detect / scan / search）
- [ ] 涉及 API 的改动用 curl 过一遍 `/api/search`、`/api/session`、`/api/export` 等端点
- [ ] 新功能不影响既有视图逻辑（特别是搜索渐进披露与详情定位链路）
- [ ] 不引入新的运行时依赖（前端）；后端依赖需说明理由

### 其他约定

- 修改 schema 时注意：`sessions` 表 UNIQUE 约束是 `(agent_id, agent_session_id)`，变更约束需重建索引表（含 FTS）
- 遵循现有中文注释风格；复杂逻辑写"为什么"而不是"是什么"
- PR 描述写清楚：改了什么、为什么改、怎么验证的

---

## 隐私与安全

- **全本地**：索引、配置、数据库全部在 `~/.agentsessions/`，无任何网络上报
- **只读采集**：对 agent 的原始会话文件零写入、零修改
- **可退出**：删除数据库目录即完全卸载数据，不留残余
- REST 服务仅监听 `127.0.0.1`，不暴露局域网

## License

MIT
