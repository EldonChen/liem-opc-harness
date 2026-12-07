## 4. 单体底座向五大应用形态与开放协议（MCP / A2A / ACP）的集成方案

### 4.1 统一分层架构：无宿主依赖的单体内核与 Profile 组合

面向多端形态与开放协议的统一集成，核心架构原则在于建立**“一套无宿主依赖的单体 Harness 内核 + Cordis Capability Seam 领域插件 + Profile 组合宿主/传输壳”**的三层分层模型 [1][2]：

1. **单体 Harness 内核层（宿主无关）**：以 vendored Cordis 微内核（`@deepseek-ai/cordis`）为运行时骨架，由 `packages/core/*`（执行循环、作用域工具注册表与系统提示词拼装）、`packages/llm/*`（`ctx.llm` 模型抽象）与 `packages/session/*`（追加式 `SessionEvent` 持久化日志）构成核心底座 [1][2][3]。所有插件注册通过 `ctx.effect()` 与 `ctx.on()` 管理副作用与生命周期，新能力挂载在既定扩展点上而非修改 `agent-loop` [1][2]。
2. **领域能力插件层（Capability Seam）**：所有业务能力遵循“Service Definition / Service Provider / Consumer”三维能力接缝规范沉淀为无宿主依赖的领域插件 [1][2]。同时，会话层严格执行“对模型可见 ⟺ 必须落盘日志（Model-visible ⟺ logged）”不变量，且 Host 侧 presenter 保持纯函数、前端视图卡片直接由原始事件与持久化结果元数据派生，为跨端投影提供一致的数据基线 [1]。
3. **宿主与传输壳层（Profile 组合）**：遵循“仅 `dsh` profiles 启动受支持的 Node 应用”的启动约束，上层五大形态不各自维护独立核心逻辑，而是通过声明式 `cordis.yml` / overlay 与 `packages/bundle/*` 组合不同的传输壳与宿主壳 [1][2][5]。

| 产品形态 / 协议面 | 宿主与传输壳 | 核心底座复用 | 关键边界与适配重点 |
| :--- | :--- | :--- | :--- |
| **① 单体云应用**（Web / 小程序 / Native） | `packages/api`（Typert Gateway）+ `packages/host/webserver` [1][6] | `core` / `llm` / `session` + 统一事件流 [1][6] | 小程序 `enableChunked` 分块流适配 [43][44]；多租户鉴权、存储路由与沙箱三项硬约束 [1] |
| **② Standalone Desktop App** | Electron Node-mode Host + `$DSH_HOME/profiles/desktop` [2] | 复用同一内核与打包 Web UI 资源 [1][2] | 仅以独立 Profile 封装本地运行态与打包签名链路 [1][2] |
| **③ IM Chat Bot / 数字同事** | 统一 `im-gateway`（合并 `vendor/im`、`experimental/im`、`webhook`）[8][9] | 统一 `session` + `schedule` / `goal` / `interaction` [1] | Inbound vs Outbound 彻底收口；双模兼容长连接与 HTTPS Webhook [10][46][47][59] |
| **④ 编码 Agent 插件生态** | 构建期自动壳打包各平台 `plugin.json` 清单 [7][41][42][45][60] | 领域 Service + `agentskills.io` `SKILL.md` + MCP [1][32] | 一次编写资产，自动生成 DSH / Claude Code / Cursor / Codex / Antigravity 壳包 [7][41][42][45][60] |
| **⑤ 开放协议对外暴露** | MCP / A2A / ACP 薄协议适配器 [1][33][38][40] | 领域工具、Session、Deliverables、Interaction [1] | MCP（`stdio` + 无状态 `Streamable HTTP`）[33][34][35]、A2A（Agent Card + Task）[38][39]、ACP（`stdio` JSON-RPC）[1][40] |

---

### 4.2 单体云应用（Web UI / 小程序 / Native App）：统一流式网关与多租户硬约束

在短期不引入微服务拆分的前提下，单体云应用以 `packages/api`（Typert 类型图与 RPC 网关）与 `packages/host/webserver` 作为统一 BFF 入口，将模型推理与工具执行过程统一经由 Session Log 事件流对外输出 [1][6]。前端与服务端保持编译面物理隔离（`packages/host/` 仅承载 Node 侧宿主能力，`packages/client/` 仅承载浏览器端 UI 与状态管理），确保云端 BFF 可同时向 Web UI、小程序与 Native App 透出一致的会话投影视图 [1][6]。

#### 跨端流式传输适配

传输层按终端能力进行薄分流，避免为单一端维护冗余协议栈：

- **Web UI 与 Native App**：直接消费单体 BFF 暴露的标准 HTTP 流式接口（如基于 `POST` + `Transfer-Encoding: chunked` 的 SSE 帧格式）与 Typert RPC 端点 [1][6][43]。
- **微信小程序分块流适配器**：受限于小程序运行环境，微信官方在基础库 `2.20.1` 及以上版本提供 `wx.request({ enableChunked: true })` 与 `RequestTask.onChunkReceived` / `offChunkReceived` 接口以接收 HTTP Chunked 分块流数据 [43][44]。单体 BFF 无需为小程序单独维护一套 WebSocket 协议栈，仅需在小程序端挂接一层分块响应适配器，针对 `onChunkReceived` 返回的原始 `ArrayBuffer` 在端侧完成 UTF-8 增量解码以及分包/粘包缓冲，并在请求结束或页面卸载时通过 `offChunkReceived` 清理监听 [43][44]。

#### 单机向多租户云端演进的三项硬约束

DSH 默认面向单机本地运行态；当同一内核部署为多租户单体云应用时，必须在 Gateway 边界补齐以下三道硬门槛 [1]：

1. **统一鉴权与租户上下文注入**：在 Gateway 入口层接入统一身份认证与授权校验（对应 `packages/credentials/`、`packages/identity/` 与 `packages/settings/` 等基础设施边界），并在请求进入 Cordis 上下文前显式注入 `tenantId` 与 `userId`，替代单机匿名或本地用户假设 [1]。
2. **租户隔离存储路由**：基于注入的租户上下文，对 `packages/session/`（含单调递增 `SCHEMA_VERSION` 的 SQLite 持久化层）、`packages/session-query/`、`packages/workspace/` 与 `packages/storage/` 实施按租户隔离的存储路由与访问控制，防止跨租户会话与工作区数据串读 [1]。
3. **高危本地工具替换**：在云端 Profile 中移除或禁用直接暴露宿主机的 `packages/shell/` 与 `packages/fs/` 能力，将其替换为受限隔离沙箱（如 `packages/sandbox/` 进程隔离运行时）或纯 API 化的业务工具集 [1]。

---

### 4.3 Standalone Desktop App：同核本地化封装

Standalone Desktop App 不另起独立的业务代码分支，而是完全复用与单体云应用相同的无宿主依赖 Harness 内核、Typert API 层与打包后的 Web UI 静态资源（`packages/client/`） [1][2][6]。其差异化严格收敛在宿主壳与配置 Profile 两处：

- **Electron Node-mode Host 封装**：由 Electron 主进程以 Node-mode Host 形态在本地拉起同一套 Cordis 内核与 Web 服务壳，本地目录选择、窗口交互等宿主能力继续通过 `packages/host/` 的纯服务端接口提供，保持与浏览器编译面的隔离 [1][2]。
- **独立 Profile 隔离本地运行态**：通过专属 `$DSH_HOME/profiles/desktop` 承载桌面端插件组合、本地存储路径与工作区配置，并严格遵守 `dsh` profile 启动契约 [1][2]。

---

### 4.4 IM Chat Bot / 数字同事 Agent：Inbound 与 Outbound 彻底收口

当前仓库中并存 `packages/connector/`、`vendor/im`、`packages/experimental/im` 与 `webhook` 四处 IM 及外部协作相关模块 [8][9][10]。为避免消息收发职责重叠与路由冲突，面向“IM Chat Bot / 数字同事 Agent”形态需按 **Inbound（入站消息触发）与 Outbound（出站主动调用）** 两个方向彻底收口 [8][9][10]：

- **Outbound 收口为纯出站读写工具（`packages/connector/`）**：将 `packages/connector/` 明确限定为 Agent 主动调用的外部平台读写工具集（以 CLI 或 MCP 工具形态提供），用于由 Agent 发起对飞书、钉钉、企业微信、Linear、Notion 等协作平台的主动查询、建单或消息推送，不承担入站事件监听职责 [10]。
- **Inbound 归并为单一 `im-gateway`**：将 `vendor/im`、`packages/experimental/im` 与 `webhook` 合并抽象为单一 `im-gateway` 网关模块（在后续演进中按“实验包转正”路径补齐能力接缝与测试）[1][8][9]。`im-gateway` 内部向上暴露统一的标准化消息信封与富文本/互动卡片出站渲染抽象，向下兼容两类截然不同的入站传输模式 [8][9][46][47][59]：
  1. **免公网长连接模式（适配个人本地运行态与企业自建应用）**：支持飞书开放平台的 **WebSocket 长连接模式**（通过官方 SDK 出站建连，无需公网 IP 与内网穿透，内置加密与鉴权，单应用上限 50 个连接并支持集群随机分发）[46]，以及钉钉开放平台的 **Stream 模式**（基于 WebSocket，凭 `clientId`/`clientSecret` 注册建连，支持自动心跳重连并接收机器人消息与互动卡片回调）[47]。
  2. **公网回调模式（适配云端多租户 SaaS 部署）**：支持企业微信 **HTTPS Webhook 回调**（严格实现 Token 的 SHA1 签名校验与 EncodingAESKey 的 AES-CBC 消息体加解密）[59]，并同步兼容飞书与钉钉面向公网 SaaS 场景的传统 HTTP Webhook 回调协议 [46][47]。

在会话与自主执行层，`im-gateway` 按平台会话键将入站消息信封路由至统一的 `packages/session/`，并直接联动仓库内既有的后台与异步协作原语——包括 `packages/schedule/`（定时跟进）、`packages/goal/`（会话目标追踪）、`packages/workflow/`（工作流编排）、`packages/jobs/`（后台任务）、`packages/team/`（共享任务协作）与 `packages/interaction/`（人工审批挂起与恢复），从而使 IM 机器人具备持续巡检、目标推进与人机协同的“数字同事”能力 [1]。

---

### 4.5 编码 Agent 插件生态：一次开发与多平台清单自动壳打包

主流编码 Agent 平台的扩展机制已围绕**“Agent Skills（`SKILL.md`）+ MCP + 声明式 `plugin.json` 清单 + `AGENTS.md`”**形成显著收敛 [32][41][42][45][60]。据此，本框架面向编码 Agent 生态采用**“核心资产一次编写 + 构建期自动壳打包”**策略 [1][32]：

#### 1. 核心业务资产沉淀为标准双件套

- **领域工作流沉淀为 `agentskills.io` `SKILL.md`**：遵循由 Anthropic 发起并捐赠给 Linux Foundation 旗下 Agentic AI Foundation（AAIF）的 `agentskills.io` 开放标准（已被 Claude Code、Cursor、OpenAI Codex、GitHub Copilot、Gemini CLI 等多平台兼容）[32][41]。每个 Skill 为自包含目录，包含带 YAML frontmatter 与 Markdown 指令正文的 `SKILL.md`（`name` 字段限定 1–64 字符的小写字母、数字与连字符且与目录名严格一致），并可按需附带 `scripts/`、`references/` 与 `assets/` [32]。其三阶段渐进式披露机制（Discovery 仅加载 `name`/`description` → Activation 匹配任务后加载完整正文 → Execution 按需读取脚本与参考文档）可在跨平台加载时有效控制上下文开销，同时可直接复用于本仓库的 `packages/skill/` [1][32]。
- **有状态与强执行能力沉淀为领域 Service + MCP 入口**：核心业务逻辑仍以 Cordis 领域 Service 实现，并通过薄 MCP 适配层暴露为本地 `stdio` 或云端 `Streamable HTTP` MCP Server，供外部编码 Agent 宿主调用 [1][33][34][35]。

#### 2. 多平台插件清单自动壳打包

参考仓库现有 `packages/experimental/` 中的 `cua-mcp`、`hooks-claude-code` 与 `hooks-codex` 桥接实践 [8]，在 `packages/bundle/` 或统一构建脚本中，基于同一份 `SKILL.md` 与 MCP Server 配置自动生成各宿主平台的声明式清单壳包：

- **DSH 生态**：生成包含 `dsh.bundle.patch` / `cordis.patch.yml` 的可安装 Bundle，并通过 `apps/plugin-market-generator` 与 `packages/util/plugin-market-index` 输出 Format 1 单文件 `index.json` 索引，由 `packages/boot/plugin-manager` 完成运行时安装与启停 [5][7][48][49]。
- **Claude Code**：生成 `.claude-plugin/plugin.json` 目录结构，聚合 `skills/`、`agents/`（Subagents）、`hooks/`（生命周期钩子）与 `.mcp.json`，支持通过 Marketplace 或 Git 仓库以 `/plugin install <plugin>@<marketplace>` 安装 [41]。
- **Cursor**：生成零构建、文件驱动的 `.cursor-plugin/plugin.json` 目录，兼容可移植 Agent Plugins 格式并按需映射 6 类组件——Skills（`SKILL.md`）、MCP Servers（`mcp.json`）、Rules（`.cursor/rules/*.mdc` 或 `AGENTS.md`）、Sub-agents（`agents/`）、Commands（`commands/`）与 Hooks（`hooks/`），支持 Project/User 双作用域与企业私有 Marketplace 分发 [45]。
- **OpenAI Codex CLI**：生成根目录 `plugin.json`（含 `extensions.com.openai` 命名空间扩展与生命周期钩子配置）、`mcp.json` 与 `AGENTS.md`，对接 Codex 与 ChatGPT 插件目录分发 [42]。
- **Google Antigravity**：生成配套 `plugin.json`，复用同一份 `SKILL.md`（YAML frontmatter + Markdown 正文 + `scripts/`/`references/`/`assets/`）与 MCP 集成配置 [32][60]。
- **workbuddy 适配边界**：调研阶段未检出 `workbuddy` 的公开官方插件规范文档，其专属清单壳包需待团队补充内部扩展协议后再接入同一构建打包流水线。<!-- gap: workbuddy 公开插件/扩展协议规范缺失，需团队内部补充清单格式与注册机制 -->

---

### 4.6 开放协议对外暴露：MCP、A2A 与 ACP 的职责分工与薄适配层

对外开放协议并非互相替代，而是分别对应**原子工具连接（MCP）**、**跨 Agent 异步任务委派（A2A）**与**IDE/编辑器协同交互（ACP）**三类正交场景 [33][37][38][40]。三者均以单体 Harness 内核之上的薄协议适配层对外暴露，不侵入 `agent-loop` [1][2]：

#### 1. MCP（Model Context Protocol）—— 原子工具与数据暴露

MCP 规范定义 `stdio` 与 `Streamable HTTP` 两种标准传输方式，均采用 UTF-8 编码的 **JSON-RPC 2.0** 消息 [33][34]。仓库现有的 `packages/mcp/` 定位为消费外部 MCP 工具（`external tools`）[1]；在此基础上新增反向服务端导出适配层，可将 Cordis 领域工具与只读数据按部署形态双模暴露：

- **本地 `stdio` 传输**：面向桌面端、CLI 或本地 IDE 将本框架作为子进程拉起的单客户端场景，通过 `dsh` profile 启动（遵守仓库唯一启动入口约束），经 `stdin`/`stdout` 传输不含嵌入换行符的单行换行分隔 JSON-RPC 消息，并将所有运行日志严格隔离输出至 `stderr` [1][33][35]。
- **云端无状态 `Streamable HTTP` 传输**：面向单体云应用与远端多客户端接入。该传输自 `2025-03-26` 规范起取代旧版 HTTP+SSE，并在后续修订中进一步向无状态模型演进：服务端暴露单一 HTTP `POST` 端点，客户端以独立 HTTP `POST` 发送 JSON-RPC 请求或通知，服务端按需直接返回 JSON 响应或请求级 SSE 流，并支持将协议元数据映射至标准 HTTP Header 以便云端网关路由 [33][34]。

#### 2. A2A（Agent2Agent Protocol）—— 跨 Agent / 跨组织长时异步委派

A2A 最初由 Google 发起，现已移交 Linux Foundation 旗下 Agentic AI Foundation（AAIF，与 MCP 同属该基金会）托管 [36][37]。规范采用三层分层设计：Canonical Data Model（由 `a2a.proto` 定义的协议无关数据模型）、Abstract Operations（任务发起、消息传递、取消等抽象操作）与 Protocol Bindings（支持 **JSON-RPC 2.0**、**gRPC** 与 **HTTP/REST** 绑定）[38]。

A2A 原生面向长耗时、有状态与人机协作（HITL）任务，在单体 BFF 中新增一层薄 A2A 适配器即可与 DSH 内核形成自然映射，且无需向外部暴露内部提示词与工具实现 [1][37][39]：

- **Agent Card 发现与鉴权**：在 `https://{server_domain}/.well-known/agent-card.json` 发布标准 JSON Agent Card，声明 Agent 身份元数据、对外 Skills、输入/输出模态、`supportedInterfaces[]` 协议端点以及 OAuth、Bearer Token、API Key 或 mTLS 等安全认证方案 [37][39]。
- **异步 Task 状态机与 Artifacts 映射**：A2A 定义完整 Task 状态机（含 `SUBMITTED`、`WORKING`、`INPUT_REQUIRED`、`AUTH_REQUIRED`、`COMPLETED`、`FAILED`、`CANCELED`、`REJECTED` 等状态），支持轮询、SSE 流式推送或 Webhook 推送通知，并最终产出结构化 **Artifacts** [37][39]。该模型与本仓库的 `packages/core/`、`packages/session/`、`packages/deliverables/`（turn deliverables）以及 `packages/interaction/`（human interaction）高度同构，可直接将审批挂起映射为 `INPUT_REQUIRED` / `AUTH_REQUIRED` 并将回合交付物映射为标准 Artifacts [1][39]。

#### 3. ACP（Agent Client Protocol）—— IDE / 编辑器与编码 Agent 解耦

ACP 由 Zed Industries 发起（并获 JetBrains 等生态方参与），定位为“AI 编码助手的 LSP”，底层默认采用基于 `stdio`（架构范围亦支持 HTTP/WebSocket）的行分隔 **JSON-RPC 2.0** [40]。其交互模型由受信任的客户端（IDE）拉起 Agent 子进程，依次通过 `initialize`（能力协商）、`authenticate`、`session/new` 或 `session/load`、`session/prompt`、`session/update`（流式进度通知）、`session/request_permission`（文件读写与终端执行的协同权限审批）与 `session/cancel` 完成全生命周期控制 [40]。本仓库已内置 `packages/acp/`（`automation-only ACP`）与 `packages/sdk/`（JSON-RPC SDK）[1]，对外编辑器集成直接复用该既有会话桥接能力即可，无需另建一套独立协议栈 [1][40]。
