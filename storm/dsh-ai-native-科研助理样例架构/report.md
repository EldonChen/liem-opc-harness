# 基于 DSH 基建开发 AI Native 科研助理的样例架构设计模式 — Roundtable Report

本报告沉淀自围绕 DeepSeek Harness（DSH）构建垂直领域 AI Native 应用的 Co-STORM 多专家圆桌讨论。报告以“科研助理”为核心场景，系统回答了垂直 AI Native 应用范式的跨行业复用边界（含量化金融与考试培训）、DSH 底座的精简封装与类 Vercel `ui-sdk.dev` 双轨分发策略、业务系统与 Agent Runtime 的工程边界、统一六层逻辑架构模型与 **Standalone / 端+云分离** 两大物理部署变体，以及从 0 到 1 的模块构建蓝图、四条端到端交互链路与增量研发 SOP。全篇观点均基于 80 篇一手规范、论文、官方工程文档及仓库架构文档核验引用。

---

## 1. AI Native 垂直应用范式与跨行业复用边界

### 1.1 垂直 AI Native 应用的分层运行范式演进

2025—2026 年间，科研情报、金融财税等垂直领域的 AI Native 应用正脱离被动纯对话界面（chat-first），转向将推理、持久化记忆、调度编排、工具执行与治理彼此解耦的分层运行时架构，以避免人类成为无状态问答的吞吐瓶颈并支撑长周期规划 [12][14][15][16]。

其运行范式呈现三维主线：其一为**定时与事件主动触发**，从 LangChain 的 Ambient Agents 事件流后台处理演进为按需、定时调度、事件触发与受限自主四级，其中定时调度因可控性强且易于落实“无事不打扰”最为实用，高自主模式则严格限制写权限 [12][13][14]；其二为**后台结构化工作流与 HITL 收件箱**，高风险垂直产品将核心流程构建为内嵌审计追踪的后台工作流 [16]，经 Agent Inbox 收敛为通知（notify）、提问（question）与审批（review）三类队列操作 [12][14]；其三为**多入口伴随**，同一运行时经事件流同步投射至 Web、终端、移动端及 Slack、Teams 等 IM 渠道 [6]，并可对外提供对等远程协作 [8][9]。该组合属头部产品的参考演进路径而非首日标配，宜按复杂度渐进引入 [4]。

### 1.2 开放协议栈的正交分层与渐进引入策略

2026 年智能体开放协议形成互补而非替代的正交分层 [4][7]：

- **MCP（Agent ↔ 工具与上下文数据）**：以 `Tools`、`Resources`、`Prompts` 标准化能力暴露与发现；Server 保持隔离，不读取完整会话历史，编排留在宿主侧，不负责跨组织协商 [4][9][10]。其扩展 **MCP Apps** 允许工具返回 `ui://` 资源，在沙箱 `iframe` 内渲染定制 HTML/JS/CSS 视图并经 `ui/*` JSON-RPC 通信 [11]。
- **A2A（Agent ↔ Agent 跨框架协作）**：基于 HTTP、JSON-RPC 2.0、SSE 及规范 Protobuf，支持 Agent Card 发现、长时异步任务与不透明执行（不暴露内部状态或私有工具），2026 年发布 1.0 并捐赠至 Linux 基金会/AAIF，不替代 MCP 亦不规定前端渲染 [4][5][8][9]。
- **AG-UI（后端 ↔ 前端双向事件流）**：运行于 HTTP/SSE 或 WebSockets，标准化约 16 类执行事件并适配 Web、终端、移动端与 IM 渠道，可代理后端 MCP/A2A 智能体，但仅负责流式传输而不限定 UI Schema [4][6][7]。
- **A2UI 1.0（声明式生成式 UI 载荷）**：2026 年 11 月发布，以 JSON 流解耦组件结构与数据模型（`createSurface`、`updateComponents`、`updateDataModel`、`deleteSurface`），新增双向 RPC（`callRendererFunction`/`callAgentFunction`）与单 Surface 混用多 Catalog，移除内置主题以交还宿主设计系统 [1][2][3]。A2UI 传输无关，可承载于 AG-UI、A2A 或 MCP 之上 [1][5]；其与 MCP Apps 互补，前者侧重复用宿主原生组件与安全可控，后者侧重沙箱内自由定制前端 [3][11]。

业界指南建议从 MCP 接入起步，再随业务复杂度渐进叠加 A2A、AG-UI 与 A2UI [4]。

### 1.3 跨行业复用抽象层与领域硬边界

科研助理骨架向**量化金融分析**与**考试培训**迁移时，定时/事件触发与可恢复工作流 [13][38]、契约驱动的数据隔离发布 [30][37]、A2UI 确定性数据注入 [1][45]、HITL 审批收件箱 [12] 及 Web/IM/A2A 多端接入 [6][8] 构成跨行业通用抽象层。

领域硬边界则不可混用：在**量化金融分析**中，必须实施严格的点时（point-in-time）数据隔离以防前视偏差——Look-ahead-bench 基准显示，无点时隔离时标准 LLM 的 alpha 衰减可超 15 个百分点 [75]；研究循环须将 LLM 限定于声明式假设生成，交由确定性 CPU 代码评估并辅以哈希链账本审计与显式非执行标记 [74]；同时须满足 FINRA Rule 3110 对提示词、输出与模型版本的合规留痕及人工复核要求 [73]。在**考试培训**中，交互目标须由直接给结论反转为苏格拉底式脚手架启发与导师监督（Eedi 随机对照试验已验证此机制的有效性）[76]，并依赖跨轮次知识追踪（Knowledge Tracing）动态建模学习者掌握度，而非无状态问答 [77]。

---

## 2. DSH 底座精简、封装与 Agent-First 分发模式

### 2.1 业务系统与 Agent Runtime 的工程边界

在多用户 AI Native 应用的工程实践中，传统业务系统（用户管理、关系事务、PDF/HTML 阅读器与批注 CRUD）应保持为独立的业务服务与数据真源，通过 MCP 或 A2A 协议与 Agent Runtime 桥接，而非将全部业务逻辑以 Cordis 插件形式塞入 Agent 框架进程内 [54][57][58]。Anthropic Managed Agents 的生产架构将基础设施解耦为只追加的持久化事件日志（`Session`）、无状态循环（`Harness`）与代码文件执行环境（`Sandbox`）三层 [54]。若将运行循环、执行环境与业务状态耦合于单一容器，会形成故障即丢失状态、难以安全调试的“宠物服务器”模式；解耦为可随时重建的“牲畜”实例后，其 p50 首字延迟（TTFT）降低约 60%，p95 降低超过 90% [54]。LangSmith 亦采用独立 Agent Server 部署形态，将身份提供方与凭证存储保留在运行时之外，并通过 MCP 或 A2A 对接业务系统 [57][58]。

安全模型的职责划分同样排除了“全量业务插件化”方案。OpenAI Agents SDK 明确区分能力可见性与真实授权：运行时上下文回调（如 `is_enabled` 或 MCP `tool_filter`）仅限制向模型暴露的能力集合，无法对模型生成的参数与资源目标完成最终鉴权，受保护操作必须在工具实现内部或下游 MCP 服务端执行独立授权校验 [62]。据此，业务侧应独立承载数据真源、租户 RBAC 与资源所有权校验，DSH 侧仅编写介入循环内部的薄 Cordis 插件，用于挂载外部持久化、远程沙箱、上下文注入钩子及 `SessionEventMap` 扩展 [54][58][62][78]。

### 2.2 DSH 无头底座的精简封装与生态复用

面向垂直应用封装 DSH 运行时底座时，可参照 `@deepseek-ai/dsh-sdk-minimal` 的设计，构造不继承 `dsh-base` 的独立无头 Bundle [78][79]。裁剪与保留遵循最小核心原则：

- **保留清单**：保留会话与循环内核（`core/session*`、`system-prompt`、`tools`、`agent`、`agent-loop`）、模型提供方（`llm`）、JSON-RPC 应用接入层（`sdk-app`）、自动上下文压缩以及 MCP 能力模块（`dsh-mcp-manager`、`mcp-resources`）[78][79][82]。
- **裁剪清单**：移除面向终端桌面与本地开发的 `dsh-web-app`、Electron Desktop、本地 settings 与浏览器 OAuth 凭证、热重载（HMR）及编码专用工具，并禁用 `dsh-sdk-minimal` 默认挂载的无保护本地 Shell（`danger-full-access`）[78][79][82]。在 stdio JSON-RPC 通信模式下，所有外挂插件须严守 `stdout` 纯度约束，避免日志输出破坏帧协议 [79][82]。

在精简内核的同时，底座仍应保留 `dsh --profile <name>` 与有序 `--patch` 的标准组合启动机制（禁止旁路入口），并保留 `dsh plugin` 生态能力，使垂直产品能够按需拉取和组合社区插件 [78][79]。

### 2.3 Agent-First 双轨分发边界与安全门禁

在面向开发者的底座分发上，Vercel 于 2026 年 11 月开源的 `ui-sdk.dev` 与 `shadcn/cli v4` 提供了值得借鉴的 Agent-First 范式 [17][24][26]。`ui-sdk.dev` 将 50 余项无样式交互状态机沉淀为 `@ui-sdk/core` 行为原语（经 `definePrimitive` 声明），上层提供 React、Vue、Svelte 等多框架薄适配器，随包分发版本匹配的 Agent Skill（`SKILL.md`），并通过 `createAgent` 运行时桥接向 Agent 暴露 `snapshot`、`query`、`act` 三个结构化工具（可经 `registerTools` 映射为浏览器 WebMCP）[17][18][19][22]。这与 `shadcn/cli v4` 推出 `shadcn/skills` 及 `shadcn info --json` 项目上下文自省命令的演进路径一致 [26][27]。

不过，社区对 `ui-sdk.dev` 呈现“认可方向、审慎落地”的评价 [23][24][25]。一方面，其官方单页设置任务基准显示接入 Agent Bridge 后工具调用从 17 次降至 2 次、token 消耗下降约 60%—79% [18][23]；另一方面，独立评测指出该库仍处 `0.1.0-beta.1` 阶段，强制依赖 React 19+，实测 Select 组件 gzip 体积（64.2 KB）高于 Base UI（45.5 KB），单任务基准缺乏大规模第三方复现，WebMCP 浏览器支持尚不普及，且未提供 `allow` 回调时默认放行所有受支持动作的宽松策略在生产环境中存在风险 [23][24][25]。

将上述模式迁移至 DSH Agent 底座时，必须划清**双轨分发边界**：

1. **受控依赖包轨道**：会话与沙箱内核、基础行为原语、禁止令牌透传（Token Passthrough）的 OAuth 2.1 与金库凭据代理、以及默认拒绝（fail-closed）护栏必须以版本化依赖包演进，避免拷贝生成进业务仓库导致协议升级与安全补丁难以同步 [17][22][24][25][26][54][55][56][61][63]。
2. **Coding Agent 聚焦 Skill 生成轨道**：垂直领域工作流、A2UI 视图装配与多端 IM 卡片限额适配等业务外壳，适合通过聚焦 Skill 交由 Coding Agent 生成并归业务仓库维护 [17][26][27]。

Skill 分发本身须受量化评测与安全门禁约束。SkillsBench 对 11 个领域、84 项任务的实证表明，策展后的定向 Skill 平均提升任务通过率 16.2 个百分点，其中 2—3 个聚焦型 Skill 可提升 18.6 个百分点，而将全部规则堆砌为单一巨型文档反而使通过率下降 2.9 个百分点 [29]。与此同时，2026 年对 47,150 个公开 Skill 的评估显示平均质量仅 6.2/12，Snyk ToxicSkills 审计在公开生态中检出 36% 存在提示注入风险 [29]。因此，DSH 底座 Skill 必须坚持官方随包签发、按单一职责聚焦拆分，并纳入 CI 评测与安全门禁，而非盲目聚合外部社区 Skill [29][63]。

---

## 3. 统一分层架构模型与部署变体：Standalone vs 端+云分离

为兼顾单机本地优先的轻量体验与多用户多端云原生部署的隔离诉求，AI Native 科研助理样例架构将智能执行循环、契约化数据平面与多端交互投影解耦为一套六层逻辑模型，并在此之上通过接口替换派生出两种物理部署变体 [4][54][78]。

### 3.1 统一六层逻辑架构模型与控制/数据流

逻辑架构自底向上划分为六个职责正交的层次，严格隔离状态真源、受控执行与界面投影 [4][54][78]：

- **L1 契约与多租户真源层**：以 ODCS v3 声明式契约为唯一模式真源，独立承载多租户领域业务主库与外置 `SessionPersistence` 追加式事件日志，提供事务一致性与租户隔离边界 [30][54][72][78][83]。
- **L2 契约工具与沙箱层**：将所有数据写入与外部副作用收口为平台托管的固定 MCP 工具（前置 dlt `freeze`/`discard_row` 契约预检与 Write-Audit-Publish 隔离发布）、远程执行沙箱及社区插件生态，并在工具服务端执行真实资源授权 [10][35][37][54][62][67]。
- **L3 DSH 无头内核层**：由去除桌面与本地交互负担的无头 DSH Runtime 及仅介入循环内部的薄 Cordis 插件组成，专注模型推理循环、上下文投影压缩与工具调度 [78][79]。
- **L4 业务控制面与编排层**：语言无关的业务后端，统筹终端用户认证与 RBAC 鉴权、禁止令牌直通（Token Passthrough）的凭据代理、传统阅读/批注业务 API 以及用户自定义在线 DAG 的混合编排调度 [38][55][56][58][60]。
- **L5 协议网关与语义层**：对外统一暴露 AG-UI 双向事件流、A2UI 1.0 声明式语义视图（通过 `supportedCatalogIds` 协商白名单目录并以 JSON Pointer 实现确定性数据绑定）以及 A2A 服务间异步委托入口 [1][4][6][8][45][80]。
- **L6 多端触点与投影层**：覆盖 Web、原生/跨端 App、微信小程序、IM 机器人及外部 Code Agent 客户端，按宿主能力执行原生组件渲染或受限摘要卡片降级投影 [1][4][8][80]。

在运行时链路中，控制流与数据流保持清晰分工：控制流自上而下经 L6 进入 L5 协议网关，在 L4 业务控制面完成身份校验与租户上下文注入后，按任务性质分别驱动 L3 DSH 内核或在线 DAG 编排器，最终经 L2 受控工具作用于 L1 真源 [4][54][58]；数据流则自下而上将 L1 真源记录经 L2 确定性读取，直接注入 L5 的 A2UI 数据模型并投影至 L6，避免结构化业务数据经由大语言模型转述而产生幻觉或漂移 [1][45]。

### 3.2 两大物理部署变体全景对比

上述六层逻辑架构对应两种物理形态：**变体 A（Standalone 单机/本地优先）**与**变体 B（端+云分离多租户/多端）**。按 **Agent Runtime 切面**与**业务 5 大子模块切面**拆解，可明确区分 100% 同构复用的核心层与随部署环境演进的替换层 [54][78][82]：

| 切面与子模块 | 同构 / 替换属性 | 变体 A：Standalone（单机/本地） | 变体 B：端+云分离（多租户/多端） |
| :--- | :--- | :--- | :--- |
| **Runtime：核心循环与装配** | 100% 同构 | `dsh --profile`/`--patch` 装配、`ctx.agents`/`ctx.agentLoop`、`ctx.sessionProjections`、自动压缩与 `dsh-mcp-manager` [78][79][82] | 与变体 A 完全复用，仅通过独立无头 Profile 裁剪桌面与本地交互模块 [78][79] |
| **Runtime：会话持久化** | Seam 替换 | 本地 JSONL `SessionPersistence` [78][79] | 外置多租户 PostgreSQL，支持无状态副本崩溃后按检查点恢复 [54][64][72][78] |
| **Runtime：执行域与凭据** | Seam 替换 | 本机 FS/PTY（限定隔离目录）与本地 DSH Home 凭据 [78][79][82] | 远程容器/Cattle 池或 K8s Native Sidecar，叠加 Vault Proxy 隔离真实凭据 [54][55][56][71][78] |
| **Runtime：调度与传输** | Seam 替换 | 进程内 `ctx.schedule` + 本地 Web/Electron IPC 或 stdio JSON-RPC [78][82] | 外置 Temporal 经 `ctx.webhookRuntime` 触发，对外采用 Streamable HTTP/SSE 与 A2A [38][67][69][78][82] |
| **业务①：身份与租户（IAM）** | 实现替换 | 本地单用户会话，无跨租户隔离需求 [79] | OAuth 2.1/RBAC + PostgreSQL RLS 行级安全 + 托管凭据代理 [54][55][60][83] |
| **业务②：契约与存储** | 契约同构 / 引擎替换 | ODCS v3 + dlt/WAP；本地 SQLite WAL + DuckDB [30][35][43][84] | 同一 ODCS v3 + dlt/WAP；多租户 PostgreSQL + Iceberg 分支表 [30][35][37][72] |
| **业务③：在线 DAG 与调度** | DSL 同构 / 引擎替换 | 进程内定时器 + 本地 dlt 批处理流水线 [43][82] | Temporal 混合 DSL 确定性编排 + Windmill/n8n [38][43] |
| **业务④：领域核心** | 100% 同构 | 文献、PDF/HTML 阅读锚点、批注与画像经 MCP Tools/Resources 暴露 [10][58][62] | 领域逻辑与 MCP 契约完全同构，仅在服务端叠加租户所有权校验 [10][58][62] |
| **业务⑤：多端投影与网关** | 协议同构 / 投影扩展 | 本地 Web 直连（AG-UI + A2UI 1.0）[1][6][78] | 扩展 App、微信小程序静态 Catalog 批更新、IM 摘要卡深链与 A2A 网关 [1][4][8][80] |

### 3.3 单机到云端的平滑演进与避免双写分叉原则

从 Standalone 平滑演进至端+云分离架构，关键在于开发初期即锁定契约与 Seam 边界，防止本地捷径固化为架构债务：

1. **以 Seam 与协议为演进接缝**：单机形态下仍坚持通过固定 MCP 接口访问业务领域核心、通过 ODCS v3 契约与 dlt/WAP 落库，不向 Agent 暴露绕过工具层的直连数据库句柄 [30][35][37]。向云端迁移时，仅需在 DSH 侧替换四组 Capability Seams，在业务侧将存储与调度从 SQLite WAL 与进程内定时器升级为 PostgreSQL/RLS/Iceberg 与 Temporal，领域核心与推理循环代码无需重写 [37][38][72][78][83][84]。
2. **严守单真源与防双写分叉**：DSH `SessionPersistence` 严格定位为追加式交互与执行恢复日志，文献元数据、阅读批注坐标及用户画像则以 L1 业务主库为唯一写入真源 [54][72][78]。所有业务状态变更均须经由 L2 幂等写入工具完成契约校验与原子发布，前端界面通过 JSON Pointer 确定性读取最新状态模型，避免在业务库与 Agent 会话日志之间产生双写分裂 [35][37][45]。

---

## 4. Agent Runtime 切面深潜：DSH Seam 替换与非 TS 跨语言集成

### 4.1 同构内核与四组 Capability Seams 替换

在 Standalone 与端+云分离两种物理部署形态下，DSH 的 Agent Runtime 切面共享一套完全同构的逻辑内核 [78]。两种形态统一通过 `dsh --profile <name>` 与有序 `--patch` 组装 Cordis 插件树，禁止旁路启动入口 [78]；核心执行循环与状态投影机制——包括 `ctx.agents`、`ctx.agentLoop`、`ctx.systemPrompt`、`ctx.tools`、`ctx.llm`，以及基于追加式事件日志与纯投影重建上下文的 `ctx.sessionData` 与 `ctx.sessionProjections`——在单机与云端保持一致，自动上下文压缩、`dsh-mcp-manager`/`mcp-resources` 与 `dsh plugin` 社区插件体系亦全量复用 [78][79][82]。

部署形态切换带来的底层差异收敛于四组 Capability Seams 的实现替换 [78]：

- **持久化（`SessionPersistence`）**：Standalone 模式采用本地 JSONL 文件存储会话日志 [78][79]；云端替换为外置多租户 PostgreSQL，使无状态运行副本具备按租户路由存储与崩溃后检查点恢复能力 [54][64][72][78]。
- **执行域（`ctx.fs`/`ctx.subprocess`/`ctx.sandbox`）**：Standalone 模式直接映射本机文件系统与 PTY（`dsh-sdk-minimal` 默认的 `danger-full-access` 本地 Shell 仅限隔离目录使用）[78][79]；云端将其统一指向远程按需沙箱、无状态“牲畜（Cattle）”池或 Kubernetes Native Sidecar，使 Bash、PTY 与 LSP 能力自动迁移至隔离执行环境 [54][71][78]。
- **凭据与 Vault Proxy**：Standalone 模式读取本地 DSH Home 凭据并依赖 Desktop OAuth [78][82]；云端遵循 MCP OAuth 2.1 授权规范严禁令牌透传（Token Passthrough），以规避受众校验失效与困惑代理人（Confused Deputy）攻击 [55][56]，改由独立于 Harness 与沙箱的安全金库代理（Vault Proxy）按会话或调用方标识换取受众隔离令牌，确保执行环境始终无法接触真实凭据 [54][61][82]。
- **调度与传输**：Standalone 模式采用进程内 `ctx.schedule` 配合 Electron IPC 或 stdio JSON-RPC [78][82]；云端因进程态调度不可靠且禁用 HMR，需将定时与长周期编排外置至持久工作流引擎（如 Temporal），经 `ctx.webhookRuntime` 触发执行，并通过 Streamable HTTP/SSE 或 A2A 异步推送结果 [38][67][69][78][82]。

### 4.2 零到一必须新建的四个薄适配器

基于上述内核复用边界，Standalone 形态以 `dsh-base` 叠加 `dsh-web-app` 或 `dsh-sdk-app` 起步，云端形态以去 `dsh-base` 的 `dsh-sdk-minimal` 为基础装配 [78][79][82]。从零到一落地 Runtime 切面仅需新写四个薄 Cordis 适配器，避免将业务 CRUD 塞入 Agent 进程：

1. **`PostgresSessionPersistence`**：实现 `SessionPersistence` 契约，将追加式会话事件与检查点写入外置多租户 PostgreSQL，并依据调用上下文实施租户级存储隔离 [64][72][78]。
2. **`RemoteSandboxProvider`**：接管 `ctx.fs`、`ctx.subprocess` 与 `ctx.sandbox`，将文件与子进程调用路由至远程容器或沙箱池 [54][78]。
3. **`ControlPlaneBridge`**：作为 Runtime 与业务控制面的双向桥接层，实现 `approval/request` 与 `user-questions/request` 交互提供者，并将 `session/event` 映射为 AG-UI 双向事件流或 A2A 任务状态更新 [6][8][78][82]。
4. **`TenantGuardPlugin`**：注册于 `agent/pre-step` 与 `tools/pre-execute` 拦截钩子，透传租户与链路追踪元数据，并叠加输入输出护栏与 fail-closed 审批策略 [63][78]。依据“能力可见性过滤不等同于资源授权”原则，该插件不替代下游鉴权，真实资源所有权校验与 HTTP 403 拦截仍由业务侧及 MCP 服务端独立执行 [58][62]。

### 4.3 非 TS 主后端集成 Node/TS 内核的跨语言工程模式

当主业务后端采用 Python、Go 或 Java 时，与 Node/TS `dsh-app-kernel` 的跨语言协作遵循“MCP 桥接工具与数据、A2A 承载不透明 Agent 间委托”的协议分工 [8][68]，并按部署拓扑组合以下工程模式：

- **stdio JSON-RPC（本地与短命子进程）**：父子进程通过换行分隔的 JSON-RPC 在 `stdin`/`stdout` 通信，诊断日志定向至 `stderr`；任何插件不得向 `stdout` 输出非协议内容，以免破坏帧解析 [65][79]。宿主必须实施三段式回收——先关闭 `stdin`（EOF）触发跨平台优雅退出，超时后在 POSIX 依次升级 `SIGTERM` 至 `SIGKILL`（Windows 采用 `TerminateProcess` 或 Job Objects）——以防孤儿进程泄漏 [65]。
- **Kubernetes Native Sidecar（同 Pod 低延迟托管）**：Kubernetes 自 v1.33 起稳定支持原生 Sidecar（在 `initContainers` 中配置 `restartPolicy: Always`）[71]。kubelet 依赖 `startupProbe` 保障 Sidecar 先于主应用容器就绪，并在 Pod 终止时待主容器退出后逆序优雅关停，同时支持独立重启与探针 [71]。部署时须为 Node/TS Runtime 显式设定独立 CPU 与内存配额，防止上下文处理引发 OOM 波及主业务 [71]；本地环回 HTTP 端点必须仅绑定 `127.0.0.1` 并强制校验 `Origin` 头（非法返回 HTTP 403），以防御 DNS 重绑定攻击 [66][67]。
- **无状态 Streamable HTTP MCP 与 OAuth 2.1 防透传**：跨服务业务能力桥接采用 Streamable HTTP 单一 `POST` 端点，按请求返回单个 JSON 或请求级 SSE 流 [66][67]。需区分规范版本差异：2025-11-25 规范支持有状态 `MCP-Session-Id`、独立 `GET` SSE 流、`HTTP DELETE` 显式终止及基于 `Last-Event-ID` 的断线续传 [66]；2026-07-28 修订版转向无状态设计，移除协议级会话与独立 `GET` 流，改为单请求 `POST`、关闭 SSE 流即作为取消信号，通过多轮往返请求（MRTR / SEP-2322）处理服务端反向请求，并以 `subscriptions/listen` 承载长连接变更通知，显著降低跨语言负载均衡与水平扩容复杂度 [67]。受保护 MCP 端点须作为 OAuth 2.1 资源服务器落实 RFC 9728 元数据发现与 RFC 8707 受众校验，禁止接收或转发非本受众令牌 [55][56]。
- **A2A 异步委托与外置检查点恢复**：长耗时或跨框架科研子任务经 A2A（基于 Protobuf 规范模型，支持 JSON-RPC 2.0、gRPC 与 HTTP/REST 绑定）协作，通过 `Agent Card` 发现能力、`contextId` 关联多轮任务，并经 SSE、gRPC 或异步 Webhook Push Notifications 回传增量产出；鉴权凭证严格留在 HTTP 传输层头部，不混入 JSON-RPC 业务载荷 [8][69][70]。结合外置 PostgreSQL 会话日志与检查点机制，当任意 Node/TS 副本崩溃或滚动缩容时，调度层可在步骤边界将运行重新入队，由健康实例读取外部日志从最后事件恢复执行（如 `wake(sessionId)`），将进程故障转化为对上层透明的短暂重试 [54][72]。

---

## 5. 业务子模块切面深潜：契约中心化数据平面、在线 DAG 与多端投影

### 5.1 业务五大子模块的职责边界与单机/云端演进

在将 Agent Runtime 交由精简 DSH 内核承载后，业务切面围绕固定契约划分为五个正交子模块，单机（Standalone）与端+云分离仅替换底层实现，核心领域逻辑保持同构 [30][58][78]：

1. **身份与租户（IAM）**：负责主体认证、资源所有权校验与凭据隔离，严禁令牌透传 [55][56][57][58]。单机采用本地单用户会话 [79]；云端演进为 OAuth 2.1/RBAC、金库凭据代理与数据库行级隔离 [54][55][60][83]。
2. **契约与存储**：以 ODCS v3 定义实体，经预检与隔离发布落库 [30][31][35][37]。单机用 SQLite WAL 与 DuckDB 兼顾并发读与原子单写 [43][84]；云端升级为多租户 PostgreSQL 与 Apache Iceberg 分支表 [37][72]。
3. **在线 DAG 摄取与调度**：解耦用户自定义转换与确定性编排 [39][41]。单机用进程内定时调度与本地 dlt [43][82]；云端替换为 Temporal 混合编排及 Windmill/n8n [38][41][42][43]。
4. **领域核心（文献、阅读、批注与画像）**：经 MCP Tools/Resources 暴露阅读锚点、批注与演化画像，单机与云端完全同构；跨行业迁移时亦主要替换该模块与契约模型 [10][58][62][77]。
5. **多端投影与入口网关**：内部交互走 AG-UI 与 A2UI 1.0，外部协作走 A2A [1][4][8][80]。单机直连本地 Web [78]；云端扩展至原生移动端、微信小程序与 IM 机器人 [48][50][51][52]。

### 5.2 四层契约化数据与在线 DAG 摄取平面

针对异构科研数据源的在线自定义导入，数据平面遵循“自由在转换层，收口在写入层”原则，构建读写解耦的四层结构 [30][35][37][41]：

- **数据契约层**：以 Bitol ODCS v3 YAML 声明 `Objects`/`Properties`、质量规则、SLA 与 AI 语义上下文，前置接入 CI/CD 门禁 [30][31][32]。变换层配合 dbt `model contracts`（`enforced: true`）执行 preflight 与 DDL 约束，并以 `model versions` 和 `deprecation_date` 管理破坏性变更窗口；需权衡高频演化模型过早锁定的维护成本，及部分云数仓不强制写入主键/唯一约束的局限 [33][34]。
- **在线 DAG 编排层**：相较偏重静态血缘的 Dagster 与弱于长周期确定性重放的 Prefect，Temporal 凭持久化执行隔离确定性逻辑与外部副作用 [38]。其混合编排模式将认证、契约校验与发布硬编码于主工作流，仅开放异构解析子图为声明式 YAML/JSON DSL，由单一 DSL 解释器按历史事件确定性重放 [39][40][41]；轻量或事件/批一体场景可辅以具备幂等增量与 Error Workflow 的 n8n 或支持 CDC 的 Windmill [42][43]。
- **固定写入工具与 WAP 隔离发布层**：用户 DAG 禁持主库直写凭据，载荷须收口至平台托管的固定 MCP 写入工具 [10][35][41][68]。加载前由 dlt Schema Contracts 按表、列、类型粒度执行 `freeze`（异常阻断整批）或 `discard_row`（剔除违规行）并映射 Pydantic 规则，加载后执行跨批次聚合审计 [35][36]。批量落库采用 Write-Audit-Publish（WAP）模式：先写隔离分支或暂存区，审计通过后再经原子 `fast_forward` 发布，否则直接丢弃 [37]。
- **多租户业务真源层**：承载主数据、批注与审计记录，在业务后端、MCP 工具及 PostgreSQL RLS 层强制用户级隔离与 HTTP 403 拦截，不以工具可见性过滤替代授权 [58][62][83]。

### 5.3 统一语义视图、多端投影与传统页面混合挂载

多端交付采用“统一语义契约 + 分层渲染投影”架构 [1][44][46]。A2UI 1.0 通过扁平组件列表（`updateComponents`）与 RFC 6901 JSON Pointer 数据模型（`updateDataModel`）解耦结构与数据，使后端确定性工具直接注入记录而规避 LLM 转述幻觉 [1][45]。协议支持 `createSurface` 单消息首屏渲染与多目录混排，移除硬编码主题交由宿主样式接管，借 `supportedCatalogIds` 协商客户端白名单组件（无原始 HTML/CSS/脚本注入），并以 `callRendererFunction`/`callAgentFunction` 及 `allowedCallers` 提供受控双向 RPC [1][2][80]。

受限于宿主能力断层，网关按端实施差异化投影 [44][46]：

- **Web 与原生 App**：React、Lit、Angular、Flutter、SwiftUI 与 Jetpack Compose 具备官方 A2UI 渲染器，React Native 依赖社区适配 [3][44]。因部分 AG-UI 中间件存在 v0.9/v1.0 滞后及未实现 `sendDataModel`，客户端须限制组件树深度与节点数（如深度 32、5000 节点）[47]。
- **微信小程序**：尚无官方或主流社区 A2UI 渲染器 [44]，且 WXML 仅支持向静态模板绑定文本与属性值 [81]，须将白名单 Catalog 预编译为有限深度静态分发模板 [1][52][81]；为缓解双线程 `setData` 吞吐瓶颈，本地处理器须实施帧级节流、路径增量更新及 `glass-easel` 的 `updateData`/`groupUpdates` 批处理 [45][52][53]。
- **IM 机器人**：受封闭卡片协议与限额制约——Slack 单消息限 50 blocks、模态框 100 blocks [48]；Teams Adaptive Cards 限 40 KB，超限返 HTTP 413 [49][50]；聊天宿主嵌入式表格常限 25 行、视口约 732px [46]；飞书 JSON 2.0 流式与 `update_multi` 共享卡需客户端 ≥7.20 [51]——且缺乏客户端双向 RPC [1][2][49]，故降级为“分页摘要 + 轻量审批 + 深链回跳完整端” [46][50]。
- **传统页面混合挂载**：PDF/HTML 阅读与批注保留为固定宿主界面，通过侧栏或嵌入式 A2UI Surface [1][2] 或沙箱化 MCP Apps iframe [11] 挂载精读交互，并结合 UI 行为原语（`snapshot`/`act`/`query`）与 WebMCP 暴露可控读写桥 [18][19]。

---

## 6. 从 0 到 1 模块构建蓝图、核心交互链路与增量研发 SOP

### 6.1 从 0 到 1 分阶段模块构建蓝图

将前述六层架构与双切面变体落地为可运行的科研助理系统，工程上宜按“契约底座先行、控制面收口、内核无头化装配、多端视图固化”的四阶段顺序推进 [4][30][37][39][58][78][79][80]：

1. **第一阶段（契约与调度底座）**：建立 ODCS v3 数据契约库、Write-Audit-Publish（WAP）隔离发布管道与 Temporal 持久调度底座，确立全系统唯一数据真源 [30][37][39]。
2. **第二阶段（业务控制面与协议网关）**：搭建独立于 Agent 运行时的业务控制面（含多用户鉴权与领域服务）及 AG-UI/A2A 统一入口网关 [4][58]。
3. **第三阶段（DSH 无头内核与 Seam 适配）**：参照 `dsh-sdk-minimal` 打包去除 `dsh-base` 的无头内核 `dsh-app-kernel`，替换持久化与沙箱 Seam 并挂载薄适配插件 [78][79][82]。
4. **第四阶段（多端投影与阅读器挂载）**：在 Web、App、小程序与 IM 端固化 A2UI 1.0 静态组件目录（Catalog），并在传统 PDF/HTML 阅读页面嵌入交互挂载点 [1][80]。

在模块边界划分上，DSH 底座复用清单与新建模块清单分工明确：

| 类别 | 模块清单与工程职责 |
| :--- | :--- |
| **DSH 底座复用清单** | 经 `dsh --profile` 与有序 `--patch` 装配的核心循环与状态原语（`ctx.agents`/`ctx.agentLoop`、`ctx.systemPrompt`、`ctx.tools`、`ctx.llm`、`ctx.sessionData`/`ctx.sessionProjections`）、自动上下文压缩、`dsh-mcp-manager`/`mcp-resources` 及 `dsh plugin` 社区生态（Standalone 形态另可复用 `dsh-base` 与 `dsh-web-app`/`dsh-sdk-app`）[78][79][82]。 |
| **新建薄适配器（4 个）** | `PostgresSessionPersistence`（外置多租户会话日志）[72][78]、`RemoteSandboxProvider`（远程容器/沙箱执行域）[54][78]、`ControlPlaneBridge`（接管 `approval/request`、`user-questions/request` 及 `session/event` 至 AG-UI/A2A 的协议映射）[6][8][78][82]、`TenantGuardPlugin`（在 `agent/pre-step` 与 `tools/pre-execute` 注入租户上下文校验与 fail-closed 护栏）[63][78]。 |
| **新建业务模块（5 类）** | 身份与租户（IAM）[55][58][60][83]、契约与存储（ODCS v3 + dlt + WAP）[30][35][37]、在线 DAG 摄取与调度（Temporal 混合 DSL/Windmill/n8n）[38][39][41][43]、领域核心（文献/PDF-HTML 阅读/批注/画像，以 MCP Tools/Resources 暴露）[10][58][62]、多端投影与入口网关（AG-UI + A2UI 1.0 + A2A + 小程序/IM 适配）[1][4][6][8][80]。 |

### 6.2 四条核心端到端模块交互链路

上述底座与业务模块装配完成后，科研助理的核心运行流收敛为四条端到端交互链路：

1. **用户自定义在线 DAG 数据导入**：用户提交的数据源配置先经入口网关鉴权 [58]；调度域通过“固定核心代码 + 声明式 DSL 解释器”隔离执行用户自定义摄取与清洗 DAG [39][41]；入库前经平台固定写入工具触发 dlt 契约预检（`freeze`/`discard_row`）并写入 WAP 隔离分支，审计通过后原子发布至业务真源 [35][37]；领域核心随即建立检索索引，并向 Agent Runtime 发送事件通知以触发后续分析 [13]。
2. **定时主动推荐与 Agent Inbox 推送**：外部调度域按周期触发推荐工作流 [13][38]，经 `ControlPlaneBridge`（及 `ctx.webhookRuntime` 触发通道）唤醒无头 DSH Runtime [78][82]；Runtime 经 `dsh-mcp-manager` 调用领域 MCP 读取用户演化画像与新入库文献 [82]，将结构化推荐摘要写入人机协同 Agent Inbox（支持通知、提问与复核三类交互）[12][14]，最后依据终端协商的 `supportedCatalogIds` 投影推送至 Web、App、小程序或 IM 卡片 [80]。
3. **阅读器划词提问与 A2UI 批量精读回写**：用户在固定 PDF/HTML 阅读页面划词后，客户端携带选区锚点与 `supportedCatalogIds` 经 AG-UI 双向事件流发起请求 [1][6][80]；DSH 侧 `TenantGuardPlugin` 先行执行租户校验与 fail-closed 审批拦截 [63][78]，Runtime 调用领域 MCP 获取文献上下文后流式下发声明式 A2UI 1.0 精读卡片 [1]；用户确认采纳后，通过 A2UI 1.0 双向 RPC（`callRendererFunction`）将批注坐标与内容确定性回写至业务真源并同步阅读器高亮 [1][2]。
4. **外部 Code Agent 经 A2A 委托复现方案**：外部 Code Agent 检索科研助理发布的 A2A Agent Card 后发起任务委托 [8]；入口网关在 HTTP 传输层完成认证鉴权（与 A2A JSON-RPC 载荷解耦），并将请求映射至租户隔离的 `contextId` [8][70]；业务控制面委派无头 DSH Runtime 在远程沙箱与受控业务 MCP 环境中执行论文方法解析或代码复现 [54][68]，长耗时任务进度与最终产物经 A2A 的 SSE 流或异步 Webhook 通知回传调用方 [8][69]。

### 6.3 增量业务模块四步研发 SOP 与跨垂直域复用检查清单

团队在底座之上新增业务能力（如“论文批注与批量精读”）时，需遵循标准四步研发 SOP：

1. **契约先行**：使用 ODCS v3 YAML 声明实体业务与物理 Schema、质量规则、`freeze`/`discard_row` 预检策略及破坏性变更的版本废弃迁移窗口 [31][34][35]。
2. **幂等租户隔离 MCP 工具**：在业务后端实现无状态 Streamable HTTP MCP 工具（单 POST JSON/SSE，强制 Origin 与 OAuth 2.1 受众校验），在服务端独立执行幂等控制与资源所有权校验，越权请求统一返回 HTTP 403 [55][58][63][67]。
3. **聚焦 Skill 与确定性 A2UI 视图**：编写单一职责的官方签发 Skill——SkillsBench 实证表明，2—3 个聚焦型 Skill 可使任务通过率提升 18.6 个百分点，而巨型综合文档反降 2.9 个百分点，且须隔离公共生态中 36% 的提示注入风险 [29]；视图层通过 A2UI 1.0 JSON Pointer 将业务真源数据确定性绑定至静态 Catalog 组件，避免模型直接生成业务数值 [45][80]。
4. **CI 四重门禁**：在持续集成中依次强制执行 ODCS/dbt 契约与 DDL 预检 [32][33]、MCP 跨租户越权与 OAuth 鉴权测试 [55][58]、无密钥会话回放快照验证，以及官方 Skill 提示注入安全评测 [29]。

将该样例架构向其他垂直行业迁移时，定时与可恢复工作流、ODCS/WAP 数据平面、A2UI 确定性注入、Agent Inbox 及多端协议网关可直接复用 [1][6][8][12][13][30][37][38][45]，但须按领域硬边界完成以下核查与替换：

- **量化金融核查项**：替换领域核心与 ODCS 模型，强制实施点时（point-in-time）数据隔离以防前视偏差（缺乏隔离时标准 LLM 的 alpha 衰减可超过 15 个百分点）[75]；将模型限定于声明式假设生成，由确定性 CPU 代码执行回测并写入哈希链审计账本（附非执行戳）[74]；同时满足 FINRA Rule 3110 对提示词、输出、模型版本留痕及人工复核的监管要求 [73]。
- **考试培训核查项**：替换领域核心与教学 Skill，将直接输出答案的交互模式反转为苏格拉底式脚手架启发并保留导师监督闭环 [76]；在业务真源中引入跨轮次知识追踪（Knowledge Tracing）状态库，持续建模学习者掌握度演化而非执行无状态问答 [77]。

---

## References

- [1] v1.0 Protocol Specification - A2UI — https://a2ui.org/specification/v1.0-a2ui/ — accessed 2026-12-07
- [2] v1.0 Evolution Guide - A2UI — https://a2ui.org/specification/v1.0-evolution-guide/ — accessed 2026-12-07
- [3] A2UI 1.0: Build delightful, fast, reliable, agentic experiences — https://developers.googleblog.com/a2ui-10-build-delightful-fast-reliable-agentic-experiences/ — accessed 2026-12-07
- [4] Developer's Guide to AI Agent Protocols — https://developers.googleblog.com/developers-guide-to-ai-agent-protocols/ — accessed 2026-12-07
- [5] A2UI v0.9: The New Standard for Portable, Framework-Agnostic Generative UI — https://developers.googleblog.com/a2ui-v0-9-generative-ui/ — accessed 2026-12-07
- [6] AG-UI Overview - Agent User Interaction Protocol — https://docs.ag-ui.com/introduction — accessed 2026-12-07
- [7] MCP, A2A, and AG-UI - Agent User Interaction Protocol — https://docs.ag-ui.com/agentic-protocols — accessed 2026-12-07
- [8] Agent2Agent A2A Protocol Specification — https://a2a-protocol.org/latest/specification/ — accessed 2026-12-07
- [9] What is A2A? - A2A Protocol — https://a2a-protocol.org/latest/topics/what-is-a2a/ — accessed 2026-12-07
- [10] Architecture overview - What is the Model Context Protocol MCP? — https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture — accessed 2026-12-07
- [11] MCP Apps - Model Context Protocol — https://modelcontextprotocol.io/extensions/apps/overview — accessed 2026-12-07
- [12] UX for Agents, Part 2: Ambient - LangChain — https://www.langchain.com/blog/ux-for-agents-part-2-ambient — accessed 2026-12-07
- [13] Reactive vs Proactive AI Agents Explained 2026 - QX Labs — https://www.qxlabs.com/blog/reactive-vs-proactive-ai-agents — accessed 2026-12-07
- [14] Ambient Agents: AI Agents That Act on Events, Not Prompts - Taskade — https://www.taskade.com/wiki/ai-agents/ambient-agents — accessed 2026-12-07
- [15] OpenClaw and Ollama in Agentic AI: Toward Fully Autonomous and Layered Systems — https://arxiv.org/html/2607.28629 — accessed 2026-12-07
- [16] The 5 AI-Native ERPs of 2026 That Earn the Label | ERPClaw — https://www.erpclaw.ai/blog/5-ai-native-erps-that-earn-the-label/ — accessed 2026-12-07
- [17] UI SDK — https://ui-sdk.dev/ — accessed 2026-12-07
- [18] Built for Agents - UI SDK — https://ui-sdk.dev/docs/agents — accessed 2026-12-07
- [19] WebMCP - UI SDK — https://ui-sdk.dev/docs/agents/connect-an-agent/webmcp — accessed 2026-12-07
- [22] Built by Agents, Used by Agents: Vercel's UI SDK - azukiazusa.dev — https://azukiazusa.dev/en/blog/ui-sdk-agent-ready-behaviors/ — accessed 2026-12-07
- [23] Vercel UI SDK Explained: Agent Bridge and Its Benchmarks — https://blog.pebblous.ai/blog/vercel-ui-sdk-agent-bridge/en/ — accessed 2026-12-07
- [24] Vercel Releases UI SDK for Agents to Compose UI from Reusable Behaviors - InfoQ — https://www.infoq.com/news/2026/11/vercel-ui-sdk/ — accessed 2026-12-07
- [25] Vercel UI SDK for Agent-Ready Components - Deepak Kumar — https://officialdeepak.in/blog/composing-agent-ready-interfaces-with-vercel-ui-sdk — accessed 2026-12-07
- [26] March 2026 - shadcn/cli v4 — https://ui.shadcn.com/docs/changelog/2026-03-cli-v4 — accessed 2026-12-07
- [27] Skills - shadcn/ui — https://ui.shadcn.com/docs/skills — accessed 2026-12-07
- [29] The Agent Skills Ecosystem in 2026: Who's Building, What's Working — https://agentman.ai/blog/agent-skills-ecosystem-report-2026 — accessed 2026-12-07
- [30] Open Data Contract Standard ODCS — https://bitol.io/odcs/ — accessed 2026-12-07
- [31] Open Data Contract Standard ODCS v3.0.2 — https://bitol-io.github.io/open-data-contract-standard/v3.0.2/ — accessed 2026-12-07
- [32] Data modernization: A practical guide for getting it right — https://www.thoughtworks.com/en-cl/insights/blog/legacy-modernization/what-is-data-modernization — accessed 2026-12-07
- [33] Model contracts - dbt Developer Hub — https://docs.getdbt.com/docs/mesh/govern/model-contracts — accessed 2026-12-07
- [34] Model versions - dbt Developer Hub — https://docs.getdbt.com/docs/mesh/govern/model-versions — accessed 2026-12-07
- [35] Schema contract - dlt Docs - dltHub — https://dlthub.com/docs/general-usage/schema-contracts — accessed 2026-12-07
- [36] Data Quality Management: Where Checks Should Run - dltHub — https://dlthub.com/discover/data-quality-management — accessed 2026-12-07
- [37] Build Write-Audit-Publish pattern with Apache Iceberg branching and AWS Glue Data Quality — https://aws.amazon.com/blogs/big-data/build-write-audit-publish-pattern-with-apache-iceberg-branching-and-aws-glue-data-quality/ — accessed 2026-12-07
- [38] Temporal vs Prefect vs Dagster for AI Workflows - GMI Cloud — https://www.gmicloud.ai/en/blog/temporal-vs-prefect-vs-dagster — accessed 2026-12-07
- [39] Temporal DSL — https://temporal.io/code-exchange/temporal-dsl — accessed 2026-12-07
- [40] How are DSL workflows deterministic - Temporal Community Forum — https://community.temporal.io/t/how-are-dsl-workflows-deterministic/18537 — accessed 2026-12-07
- [41] Combination of Normal and DSL workflow - Temporal Community Forum — https://community.temporal.io/t/combination-of-normal-and-dsl-workflow/3467 — accessed 2026-12-07
- [42] ETL pipeline patterns for reliable, scalable automation - n8n Blog — https://blog.n8n.io/etl-pipeline/ — accessed 2026-12-07
- [43] Data pipeline orchestration on DuckDB and DuckLake - Windmill — https://www.windmill.dev/use-cases/data-pipelines — accessed 2026-12-07
- [44] Step-by-Step Walkthrough - A2UI — https://a2ui.org/quickstart/step-by-step/ — accessed 2026-12-07
- [45] Data Model and Data Binding - A2UI — https://a2ui.org/concepts/data-binding/ — accessed 2026-12-07
- [46] A2UI + MCP Apps: Build a Component Catalog - Alation — https://www.alation.com/blog/a2ui-mcp-apps-component-catalog/ — accessed 2026-12-07
- [47] A2UI over AG-UI - assistant-ui — https://www.assistant-ui.com/docs/tools/a2ui — accessed 2026-12-07
- [48] Block Kit - Slack Developer Docs — https://docs.slack.dev/block-kit/ — accessed 2026-12-07
- [49] Adaptive Cards Overview - Microsoft Learn — https://learn.microsoft.com/en-us/adaptive-cards/ — accessed 2026-12-07
- [50] bot message limitation and alternative for that limitation - Microsoft Tech Community — https://techcommunity.microsoft.com/discussions/teamsdeveloper/bot-message-limitation-and-alternative-for-that-limitation/3941571 — accessed 2026-12-07
- [51] 卡片JSON 2.0 结构 - 开发文档 - 飞书开放平台 — https://open.feishu.cn/document/feishu-cards/card-json-v2-structure?lang=zh-CN — accessed 2026-12-07
- [52] 合理使用数据更新方法 - 微信开放文档 — https://developers.weixin.qq.com/miniprogram/dev/framework/performance/tips/runtime_setData.html — accessed 2026-12-07
- [53] 高级数据更新方法 - 微信开放文档 — https://developers.weixin.qq.com/miniprogram/dev/framework/component-framework/data-updates.html — accessed 2026-12-07
- [54] Scaling Managed Agents with stable interfaces - Anthropic — https://www.anthropic.com/research/managed-agents — accessed 2026-12-07
- [55] Authorization - What is the Model Context Protocol MCP? — https://modelcontextprotocol.io/specification/draft/basic/authorization — accessed 2026-12-07
- [56] Security Best Practices - What is the Model Context Protocol MCP? — https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices — accessed 2026-12-07
- [57] Authentication & access control - Docs by LangChain — https://docs.langchain.com/langsmith/auth — accessed 2026-12-07
- [58] Going to production - Docs by LangChain — https://docs.langchain.com/oss/python/deepagents/going-to-production — accessed 2026-12-07
- [60] Role-based access control - Docs by LangChain — https://docs.langchain.com/langsmith/rbac — accessed 2026-12-07
- [61] Set up Agent Auth - Docs by LangChain — https://docs.langchain.com/langsmith/agent-auth — accessed 2026-12-07
- [62] Context management - OpenAI Agents SDK — https://openai.github.io/openai-agents-python/context/ — accessed 2026-12-07
- [63] Model context protocol MCP - OpenAI Agents SDK - GitHub Pages — https://openai.github.io/openai-agents-python/mcp/ — accessed 2026-12-07
- [64] Overview - OpenAI Agents SDK — https://openai.github.io/openai-agents-python/sessions/ — accessed 2026-12-07
- [65] stdio - Model Context Protocol — https://modelcontextprotocol.io/specification/draft/basic/transports/stdio — accessed 2026-12-07
- [66] Transports - What is the Model Context Protocol MCP? — https://modelcontextprotocol.io/specification/2025-11-25/basic/transports — accessed 2026-12-07
- [67] Streamable HTTP - What is the Model Context Protocol MCP? — https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http — accessed 2026-12-07
- [68] A2A Protocol — https://a2a-protocol.org/latest/ — accessed 2026-12-07
- [69] Specification - A2A Protocol — https://a2a-protocol.org/v0.3.0/specification/ — accessed 2026-12-07
- [70] Core Concepts - A2A Protocol — https://a2a-protocol.org/latest/topics/key-concepts/ — accessed 2026-12-07
- [71] Sidecar Containers - Kubernetes — https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/ — accessed 2026-12-07
- [72] LangSmith Cloud changelog - Docs by LangChain — https://docs.langchain.com/langsmith/changelog — accessed 2026-12-07
- [73] GenAI: Continuing and Emerging Trends | FINRA.org — https://www.finra.org/rules-guidance/guidance/reports/2026-finra-annual-regulatory-oversight-report/gen-ai — accessed 2026-12-07
- [74] Hard to Fool: A Bounded LLM Research Loop for Quantitative Finance — https://arxiv.org/html/2611.06607v1 — accessed 2026-12-07
- [75] Look-ahead-bench: A Standardized Benchmark of Look-ahead Bias in Point-in-Time LLMs for Finance — https://arxiv.org/html/2601.13770v1 — accessed 2026-12-07
- [76] AI tutoring can safely and effectively support students — https://arxiv.org/abs/2512.23633 — accessed 2026-12-07
- [77] Exploring Knowledge Tracing in Tutor-Student Dialogues using LLMs — https://arxiv.org/html/2409.16490v2 — accessed 2026-12-07
- [78] DeepSeek Harness Architecture — docs/architecture.md — accessed 2026-12-07
- [79] @deepseek-ai/dsh-sdk-minimal — packages/bundle/sdk-minimal/README.md — accessed 2026-12-07
- [80] Catalogs - A2UI — https://a2ui.org/concepts/catalogs/ — accessed 2026-12-07
- [81] 数据绑定- 微信开放文档/ 小程序-开发-框架/ WXML 语法参考 — https://developers.weixin.qq.com/miniprogram/dev/reference/wxml/data.html — accessed 2026-12-07
- [82] @deepseek-ai/dsh-sdk-app — packages/bundle/sdk-app/README.md — accessed 2026-12-07
- [83] Documentation 19 5.10. Row Security Policies - PostgreSQL — https://www.postgresql.org/docs/current/ddl-rowsecurity.html — accessed 2026-12-07
- [84] Write-Ahead Logging - SQLite — https://www.sqlite.org/wal.html — accessed 2026-12-07
