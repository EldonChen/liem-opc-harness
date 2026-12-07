# Research Notes: multi-surface-protocols
Persona: 多端协议与生态集成架构调研员（聚焦一套核心底座接入 5 类产品形态的协议适配、扩展复用与边界梳理）
Turns: 2 — Status: complete（受本调研子代理原生工具边界限制，仅允许调用 `search_web` 与 `write_file`，无法读取本地仓库包内 `README.md`/`package.json`/源码；仓库侧事实严格限定于已注入上下文的根目录 `AGENTS.md` `[S1]`，未读取的包内部实现细节均明确标注为待代码核查项）

## Q1: 面向「单体云应用（Web UI / 小程序 / Native App）」、「Standalone Desktop App」与「MCP Server / A2A 对外暴露」三类形态，现有仓库底座与外部一手协议规范（MCP、A2A、ACP、小程序流式通信）如何映射与对齐？

### 1. 本仓库已知模块拓扑与启动约束（基于根目录 `AGENTS.md`）
根据仓库根目录 `AGENTS.md`，DeepSeek Harness（DSH）是一个全插件化的 Cordis Agent Harness，并强制规定所有受支持的 Node 应用只能通过 `dsh` profiles 启动（禁止包级 bin、demo 或公开 SDK 的 argv 逃逸）`[S1]`。在多端通信、持久化与运行时侧，仓库已规划以下核心包与入口`[S1]`：
- **核心与会话层**：`packages/core/`（agent/session API）、`packages/session/`（持久化会话，SQLite 使用单调递增 `SCHEMA_VERSION`）、`packages/session-query/`（会话浏览/检索/导出）、`packages/storage/`（非会话存储）、`packages/workspace/`（工作区实体）`[S1]`。
- **鉴权与账户层**：`packages/account/`（DeepSeek 账户）、`packages/credentials/`（凭据与授权）、`packages/identity/`（匿名身份）、`packages/settings/`（用户设置）`[S1]`。
- **Web / GUI / 远程 BFF 层**：`packages/api/`（remote BFF）、`packages/host/`（GUI host，且 Host presenter 保持纯函数）、`packages/client/`（GUI client，Web 卡片由原始事件与持久化结果元数据派生）、`apps/web` 与 `apps/desktop`（分别通过 `pnpm run dev:web` / `dev:desktop` 或 `dsh web` 启动，且存在 `apps/desktop/windows-signing/README.md` 打包签名配置）`[S1]`。
- **协议与 SDK 层**：`packages/sdk/`（JSON-RPC SDK，且存在 `python/` 目录承载 Python SDK/runtime，要求双 SDK 同步映射 agent-loop 与 `SessionEventMap`）、`packages/acp/`（automation-only ACP）、`packages/mcp/`（external tools）`[S1]`。

> **待代码核查项（形态 1 & 2）**：由于无法直接读取源码，以下仓库事实需在后续代码审查环节确认：`packages/host`、`packages/api`、`packages/client` 与 `apps/web` 之间当前使用的具体传输协议（HTTP/SSE/WebSocket/JSON-RPC）、多租户隔离（tenant/user 维度如何映射到 `packages/session` SQLite 与 `packages/workspace`）、`apps/desktop` 与 `apps/desktop-host`（`AGENTS.md` 未列出 `apps/desktop-host` 目录）的进程架构（如 Electron/Tauri 或本地 Node host 形态）及轻量化裁剪空间。

### 2. 单体云应用接入 Web UI / 小程序 / Native App 的协议适配要点
短期不引入微服务、以单体 BFF（对应 `packages/api` + `packages/host` 能力整合）同时服务 Web UI、小程序与 Native App 时，流式输出与实时交互协议需重点兼顾微信等小程序的运行环境限制：
- **小程序流式协议约束**：微信小程序官方提供 `wx.request` 的 `enableChunked: true` 参数及 `RequestTask.onChunkReceived` / `offChunkReceived` API（要求基础库 `2.20.1` 及以上）来接收 HTTP Chunked 分块流数据`[S13][S14]`。这意味着单体 BFF 若统一提供基于 HTTP `POST` + `Transfer-Encoding: chunked`（如 SSE 帧格式）的流式接口，Web UI、Native App 与小程序可共享同一套 HTTP 流式端点，而不必为小程序单独维护一套 WebSocket 协议栈；但小程序端 `onChunkReceived` 回调仅返回原始 `ArrayBuffer`，客户端 SDK 必须自行处理 UTF-8 解码与分包/粘包缓冲`[S13]`。
- **与 `SessionEventMap` 的对齐**：`AGENTS.md` 规定“Model-visible ⟺ logged”，所有进入模型请求的输入都必须可从会话日志重建，且 Web 卡片从原始事件与持久化结果元数据派生`[S1]`。因此，单体云应用只需在 BFF 层提供统一的身份/租户鉴权与“会话事件流订阅 + 指令提交”接口，即可向 Web / 小程序 / Native 透出一致的投影视图。

### 3. MCP Server、A2A 与 ACP 三类标准协议的定位差异与对外暴露设计
若要将 Cordis 工具与 Agent 能力标准化对外暴露，需清晰区分三套互为补充的开放协议：

1. **MCP（Model Context Protocol）—— Agent 连接外部工具与数据的标准**
   - **传输层与编码**：MCP 官方规范定义了两种标准传输方式：`stdio` 与 `Streamable HTTP`，两者均使用 UTF-8 编码的 **JSON-RPC 2.0** 消息`[S2][S3]`。
   - **`stdio`**：面向本地单客户端环境（如桌面端或 IDE 将 MCP Server 作为子进程拉起），通过 `stdin`/`stdout` 传输单行换行分隔的 JSON-RPC 消息（禁止嵌入换行符），日志仅允许写入 `stderr``[S2][S4]`。
   - **`Streamable HTTP`**：面向远端多客户端与云端部署，自 `2025-03-26` 版本取代旧版 HTTP+SSE 后，在后续规范更新（如 `2026-07-28` 修订）中进一步演进为无状态模型：服务端暴露单一 HTTP `POST` 端点，客户端以独立 HTTP `POST` 发送 JSON-RPC 请求/通知，服务端根据需要直接返回 JSON 响应或请求级 SSE 流，并支持将协议元数据映射到标准 HTTP Header 便于网关路由`[S2][S3]`。
   - **对 DSH 的启示**：`packages/mcp` 当前在 `AGENTS.md` 中标注为 `external tools`（消费外部 MCP 工具）`[S1]`；若要反向把 Cordis 内部工具或能力暴露为标准 MCP Server，可在单体云端挂接无状态 `Streamable HTTP` 端点，在本地桌面/CLI 形态提供 `dsh` profile 驱动的 `stdio` 入口（同时遵守 `AGENTS.md` 的 `dsh` profile 启动约束`[S1]`）。

2. **A2A（Agent2Agent Protocol）—— 跨 Agent / 跨组织的任务委派标准**
   - **治理与分层**：A2A 最初由 Google 发起，现已移交 Linux Foundation 旗下的 Agentic AI Foundation（AAIF，与 MCP 同属该基金会）托管`[S5][S6]`。规范分为三层：Canonical Data Model（`a2a.proto` 定义的协议无关数据模型）、Abstract Operations（任务发起、消息传递、取消等抽象操作）以及 Protocol Bindings（支持 **JSON-RPC 2.0**、**gRPC** 与 **HTTP/REST** 绑定）`[S7]`。
   - **Agent Card 发现机制**：A2A 服务端通常在 `https://{server_domain}/.well-known/agent-card.json` 发布 JSON 格式的 Agent Card，声明 Agent 身份元数据、支持的技能（Skills）、输入/输出模态、`supportedInterfaces[]`（协议绑定与端点）以及认证/安全方案（如 OAuth、Bearer Token、API Key、mTLS）`[S6][S8]`。
   - **异步 Task 生命周期**：A2A 原生面向长耗时、有状态与人机协作（HITL）任务，定义完整的 Task 状态机（含 `SUBMITTED`、`WORKING`、`INPUT_REQUIRED`、`AUTH_REQUIRED`、`COMPLETED`、`FAILED`、`CANCELED`、`REJECTED` 等状态），支持轮询、SSE 流式推送或 Webhook 推送通知，最终产出结构化 **Artifacts**`[S6][S8]`。
   - **对 DSH 的启示**：DSH 的 `packages/core`、`packages/session`、`packages/deliverables`（turn deliverables）与 `packages/interaction`（human interaction）`[S1]` 在概念上与 A2A 的 Task、Artifacts、`INPUT_REQUIRED` / `AUTH_REQUIRED` 高度同构，可在单体 BFF 中新增一层薄协议适配器，将 Cordis Agent 暴露为 `/.well-known/agent-card.json` + JSON-RPC/SSE 端点，无需暴露内部提示词与工具实现`[S6]`。

3. **ACP（Agent Client Protocol）—— 编辑器/IDE 与编码 Agent 解耦的标准**
   - **定位与机制**：ACP 由 Zed Industries 发起（并获 JetBrains 等生态方参与），定位为“AI 编码助手的 LSP”，底层采用基于 `stdio`（架构范围亦支持 HTTP/WebSocket）的行分隔 **JSON-RPC 2.0**`[S9]`。
   - **生命周期与安全模型**：客户端（IDE）作为受信任的网关拉起 Agent 子进程，依次通过 `initialize`（协商能力）、`authenticate`、`session/new` 或 `session/load`、`session/prompt`、`session/update`（流式进度通知）、`session/request_permission`（文件读写/终端执行的协同权限审批）与 `session/cancel` 完成交互`[S9]`。
   - **对 DSH 的启示**：本仓库已内置 `packages/acp`（`automation-only ACP`）与 `packages/sdk`（`JSON-RPC SDK`）`[S1]`，后续需核查 `packages/acp` 实现的协议版本与方法集是否与 Zed ACP 规范对齐，以及能否直接复用其会话桥接逻辑支撑外部 IDE/编辑器集成。

---

## Q2: 面向「编码 Agent 插件生态（DSH / workbuddy / Claude Code / Codex / Antigravity / Cursor）」与「IM Chat Bot / 数字同事 Agent」两类外部生态，各平台一手扩展规范与接入模式是什么？本仓库现有模块应如何复用？

### 1. 主流编码 Agent 平台的插件与技能规范收敛趋势
调研一手官方文档显示，主流编码 Agent 生态已围绕 **「`SKILL.md`（Agent Skills 开放标准）+ `MCP` + 声明式 `plugin.json` 清单 + `AGENTS.md`」** 形成高度收敛的扩展范式：

1. **Agent Skills 开放标准（`agentskills.io`）—— 跨平台工作流最小公约数**
   - 由 Anthropic 发起并捐赠给 Linux Foundation 旗下的 Agentic AI Foundation（AAIF），已被 **Claude Code、Cursor、OpenAI Codex、GitHub Copilot、Gemini CLI** 等多平台广泛兼容`[S10][S11]`。
   - **目录结构与 `SKILL.md`**：每个 Skill 是一个自包含目录，必须包含 `SKILL.md`（YAML frontmatter + Markdown 指令），可选包含 `scripts/`、`references/`、`assets/`；`name` 字段限定 1–64 字符的小写字母/数字/连字符且必须与目录名严格一致`[S10]`。
   - **渐进式披露（Progressive Disclosure）**：启动时仅加载各 Skill 的 `name` 与 `description`（Discovery），匹配任务时再加载完整 `SKILL.md` 正文（Activation），执行时按需读取 `scripts/` 或 `references/`（Execution），以控制上下文开销`[S10]`。

2. **Claude Code 插件规范**
   - Claude Code 插件是一个目录，通过 `.claude-plugin/plugin.json` 声明元数据，可打包组合 **Skills（`skills/`）**、**Subagents（`agents/`）**、**Hooks（`hooks/` 生命周期脚本）** 与 **MCP Servers（`.mcp.json`）**`[S11]`。
   - 支持通过 Marketplace 目录或 Git 仓库分发，在终端内通过 `/plugin install <plugin>@<marketplace>` 一键安装`[S11]`。

3. **OpenAI Codex CLI 插件与扩展规范**
   - Codex CLI 结合 `AGENTS.md`（项目级指令开放标准）、`SKILL.md`（可复用工作流）、`MCP`（`mcp.json` 连接本地或远端 MCP Server）以及 **Plugins** 打包体系`[S12]`。
   - 插件通过根目录 `plugin.json` 注册 Skills、MCP Servers 与 UI 扩展，并在 `extensions.com.openai` 命名空间下定义 OpenAI 专有配置与生命周期钩子，支持跨 ChatGPT 与 Codex 的插件目录分发`[S12]`。

4. **Cursor 插件与规则规范**
   - Cursor 插件为零构建、文件驱动目录，清单位于 `.cursor-plugin/plugin.json`，同时兼容可移植的 Agent Plugins 格式（共享 Skills 与 MCP 配置）`[S15]`。
   - 支持 6 类组件：**Skills（`SKILL.md`）**、**MCP Servers（`mcp.json`，支持 stdio/SSE/HTTP）**、**Rules（`.cursor/rules/*.mdc` 或 `AGENTS.md`）**、**Sub-agents（`agents/`）**、**Commands（`commands/`）** 与 **Hooks（`hooks/`）**，并支持 Project/User 双作用域与企业私有 Marketplace 分发`[S15]`。

5. **DSH / workbuddy / Antigravity 说明**
   - 本仓库已具备 `packages/skill/`（skill loading）、`packages/mcp/`（external tools）与 `packages/bundle/`（profile bundles）`[S1]`；且从当前运行环境的技能定义可见，Antigravity 与 DSH 同样采用 `SKILL.md`（YAML frontmatter + Markdown 正文 + `scripts/`/`references/`/`assets/`）与 MCP 集成体系。
   - **未检出公开一手规范说明**：本次 `search_web` 未检出名为 `workbuddy` 的公开官方插件规范文档，需在圆桌会议中由团队内部补充其具体插件/扩展协议要求。

6. **一套底座向多编码 Agent 生态输出的复用策略**
   - **能力下沉为标准资产**：将本仓库业务能力拆分为两层——(a) 强执行/有状态能力通过 **MCP Server**（本地 `stdio` 或云端 `Streamable HTTP`）暴露；(b) 领域流程与编排规范封装为符合 `agentskills.io` 标准的 **`SKILL.md` 包**（复用于 `packages/skill`）。
   - **多端清单打包层**：在 `packages/bundle` 或构建脚本中，基于同一份 `SKILL.md` + MCP Server 配置，分别生成 `.claude-plugin/plugin.json`、`.cursor-plugin/plugin.json` 与 Codex `plugin.json` 壳包，实现“一次开发、多编码 Agent 平台分发”。

### 2. IM Chat Bot / 数字同事 Agent 的接入协议与仓库能力映射
针对企业协作 IM（飞书、钉钉、企业微信/Slack 等）构建“数字同事 Agent”，需要兼顾**消息通道接入**与**自主异步执行**两类能力：
- **IM 通道的双模接入规范（长连接 vs Webhook）**：
  - **飞书（Feishu/Lark）**：官方同时提供 **长连接（WebSocket）模式**（通过官方 SDK 出站建连，免公网 IP 与内网穿透、内置加密鉴权，适用于企业自建应用，单应用上限 50 个连接、集群随机分发）与传统 **Webhook（HTTP POST 回调）模式**（适用于公网多租户 SaaS，需自行处理公网域名与验签解密）`[S16]`。
  - **钉钉（DingTalk）**：官方同样提供基于 WebSocket 的 **Stream 模式**（通过 `clientId`/`clientSecret` 注册建连，免公网 IP，自动心跳重连，接收机器人消息与互动卡片回调）与传统 **HTTP Webhook 回调模式**`[S17]`。
  - **架构建议**：在单体云应用或本地桌面端中，通过统一的 **IM Channel Adapter 抽象层**（屏蔽 WebSocket/Stream 长连接与 HTTP Webhook 两种入站模式，以及富文本/互动卡片出站渲染），可将“个人本地数字同事（长连接免公网）”与“企业云端多租户数字同事（Webhook）”收口到同一套会话入口。
- **数字同事的异步自主能力与仓库现状**：
  - 根据 `AGENTS.md`，本仓库已包含 `packages/schedule/`（scheduled follow-ups，定时跟进）、`packages/goal/`（session goals，会话目标）、`packages/workflow/`（workflow execution）、`packages/jobs/`（background jobs）、`packages/team/`（shared task coordination）与 `packages/interaction/`（human interaction）`[S1]`。这些模块天然构成“数字同事”持续跟进目标、定时巡检与挂起等待人工审批的核心底座。
  - **重要差异与待代码核查项**：用户问题提及的 `packages/connector` **未出现在根目录 `AGENTS.md` 的仓库目录清单中**`[S1]`。需在代码核查阶段确认：该包是否位于 `packages/experimental/` 下、尚未创建，或是以其他包名存在；同时需核查 `packages/schedule` 与 `packages/goal` 的持久化调度机制（是否依赖进程内定时器、重启恢复方式及多租户触发隔离）。

## Sources
- [S1] AGENTS.md (Repository root architecture and layout rules) — file:///Users/liemchen/CODE/liem-opc-harness/AGENTS.md — accessed 2026-12-01 — 仓库模块目录（packages/core、api、host、client、sdk、acp、mcp、skill、bundle、schedule、goal、session、account 等）、Cordis 全插件架构、dsh profile 启动约束及双 SDK 同步规则
- [S2] Model Context Protocol Specification - Transports (modelcontextprotocol.io) — https://modelcontextprotocol.io/specification — accessed 2026-12-01 — MCP 官方规范定义的 stdio 与 Streamable HTTP 两种标准传输及 JSON-RPC 2.0 编码要求
- [S3] Model Context Protocol Streamable HTTP Specification (modelcontextprotocol.io) — https://modelcontextprotocol.io/specification/2025-03-26/basic/transports — accessed 2026-12-01 — Streamable HTTP 单端点 POST + 按需 SSE 流及后续无状态化演进与 HTTP Header 元数据映射
- [S4] Model Context Protocol stdio Transport Rules (modelcontextprotocol.io) — https://modelcontextprotocol.io/docs/concepts/transports — accessed 2026-12-01 — stdio 传输中 stdin/stdout 单行 JSON-RPC 约束与 stderr 日志隔离
- [S5] Linux Foundation - Agent2Agent (A2A) Protocol Announcement — https://www.linuxfoundation.org — accessed 2026-12-01 — A2A 协议由 Google 发起并移交 Linux Foundation 托管的治理背景
- [S6] Agentic AI Foundation (AAIF) - A2A & Open Agent Standards — https://aaif.io — accessed 2026-12-01 — A2A 与 MCP 同属 AAIF 托管、Agent Card 发现机制、Task 生命周期与 Artifacts 输出及与 MCP 的分工边界
- [S7] A2A Protocol Specification - Architecture & Layering (a2a-protocol.org) — https://a2a-protocol.org — accessed 2026-12-01 — A2A 三层架构（a2a.proto 数据模型、抽象操作、JSON-RPC 2.0 / gRPC / HTTP REST 协议绑定）
- [S8] A2A Protocol Specification - Security, Agent Card & Task Lifecycle (a2a-protocol.org) — https://a2a-protocol.org/latest/specification/ — accessed 2026-12-01 — /.well-known/agent-card.json、TLS/HTTP 传输鉴权、异步有状态 Task 生命周期状态机
- [S9] Agent Client Protocol (ACP) Specification (agentclientprotocol.com) — https://agentclientprotocol.com — accessed 2026-12-01 — Zed 发起的 ACP 协议定位、JSON-RPC 2.0 over stdio 机制及 initialize / session/* 生命周期方法
- [S10] Agent Skills Open Standard Specification (agentskills.io) — https://agentskills.io/specification — accessed 2026-12-01 — SKILL.md 目录结构、frontmatter 命名规则、渐进式披露（Discovery/Activation/Execution）及跨平台兼容生态
- [S11] Claude Code Plugins & Marketplace Documentation (code.claude.com) — https://code.claude.com — accessed 2026-12-01 — .claude-plugin/plugin.json 清单、skills/agents/hooks/.mcp.json 打包结构及 /plugin install 分发机制
- [S12] OpenAI Codex CLI, Skills, MCP & Plugins Documentation (developers.openai.com) — https://developers.openai.com — accessed 2026-12-01 — Codex CLI 的 AGENTS.md、SKILL.md、mcp.json 及 plugin.json（extensions.com.openai 命名空间）插件规范
- [S13] 微信小程序官方文档 - wx.request enableChunked 与 RequestTask.onChunkReceived — https://developers.weixin.qq.com/miniprogram/dev/api/network/request/RequestTask.onChunkReceived.html — accessed 2026-12-01 — 小程序 HTTP 分块流式接收（基础库 2.20.1+）、ArrayBuffer 返回及 UTF-8 解码要求
- [S14] 微信小程序官方文档 - RequestTask.offChunkReceived — https://developers.weixin.qq.com/miniprogram/dev/api/network/request/RequestTask.offChunkReceived.html — accessed 2026-12-01 — 小程序移除分块事件监听 API 规范
- [S15] Cursor Plugins, Rules & Marketplace Documentation (cursor.com) — https://cursor.com — accessed 2026-12-01 — .cursor-plugin/plugin.json、6 类插件组件（Skills/MCP/Rules .mdc/Sub-agents/Commands/Hooks）与 Marketplace 作用域
- [S16] 飞书开放平台官方文档 - 使用长连接接收事件与回调 — https://open.feishu.cn/document/server-docs/event-subscription-guide/receive-event-via-websocket — accessed 2026-12-01 — 飞书 WebSocket 长连接模式（免公网 IP、50 连接上限、集群分发）与 Webhook 回调模式对比
- [S17] 钉钉开放平台官方文档 - Stream 模式协议接入说明 — https://open.dingtalk.com/document/org/stream-mode-protocol-access-description — accessed 2026-12-01 — 钉钉基于 WebSocket 的 Stream 长连接模式（clientId/clientSecret 建连、自动重连）与 HTTP Webhook 模式对比
