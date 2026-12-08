# Research Notes: AI Native 架构范式与 Agent-First 分发

Persona: 关注 2025-2026 年 AI Native 垂直应用主流协议栈（A2UI、AG-UI、A2A、MCP）以及面向 Coding Agent 的 SDK/行为库分发模式（如 Vercel ui-sdk.dev、Agent Skills、shadcn 范式）的架构研究员。
Turns: 2 — Status: complete

## Q1: 2026 年 AI Native 垂直创业应用（科研/金融/教育）是否普遍采用“定时主动 + 批量结构化工作流 + 交互式伴随 + 多入口（Web/IM/A2A）”范式？A2UI 1.0 + AG-UI + A2A + MCP 协议栈的真实定位与边界是什么？

### 1. 垂直 AI Native 应用的运行范式演进：从“纯对话响应式”走向“主动/事件驱动 + 结构化编排 + 人机协同收件箱 + 多端入口”

2025—2026 年间，垂直领域（如金融财税、科研情报、企业运营等）的 AI Native 产品正明显脱离纯聊天框（chat-first）的被动响应模式 [S12][S14][S15]。学术综述与工程实践均指出，传统无状态、等待用户提问的 LLM 对话界面会将人类变成吞吐瓶颈，且难以支撑长周期规划与持续监控 [S14][S15]；因此现代 Agentic 系统普遍转向分层运行时架构，将模型推理层、持久化状态与记忆层、调度/编排层、工具执行层以及安全治理层解耦 [S15]。

具体到交互与触发模式，业界已形成“四种触发层级”与“混合人机协同”的共识：
1. **定时主动与事件触发（Scheduled & Event-Driven / Ambient）**：LangChain 在 2025 年初提出的“Ambient Agents”范式强调 Agent 监听事件流而非等待用户敲字，从而可以并行处理多条后台任务并容忍分钟级的多步规划延迟 [S12][S14]。2026 年的实践进一步区分了按需触发（on request）、定时调度（on a schedule）、外部事件触发（on an event）和自主判断（ambient）[S13]；其中，定时调度因可控性强且易于约束“无事不打扰”而被视为最实用的主动形态，而高自主模式往往被严格限制写操作权限，必须以定时/事件触发搭配显式规则兜底 [S13]。
2. **后台批量结构化工作流 + 人机协同收件箱（HITL Inbox）**：在金融等高风险垂直领域，真正的 AI Native 产品（如 Rillet、Campfire、DualEntry 等财税/金融 ERP）不再把 AI 当作外挂 RPA 或表单旁的聊天窗口，而是将端到端对账、异常检测、结账等核心流程做成由 Agent 驱动的结构化后台工作流，同时内嵌审计追踪与关键节点的人工审批 [S16]。LangChain 提出的“Agent Inbox”交互模型将后台 Agent 对人类的介入归纳为三类——通知（notify）、提问（question）与动作审批（review）——并在统一队列中提供 Accept / Edit / Respond / Ignore 操作，使 Agent 消化长尾批量任务、人类只处理高价值决策 [S14]。
3. **交互式伴随与多入口接入（Web / IM / A2A）**：垂直应用不再局限于单一 Web 聊天界面，而是通过事件流协议将同一套后端 Agent 运行时同时投射到 Web 工作台、终端、移动端及 Slack / Microsoft Teams 等 IM 协作渠道（例如基于 AG-UI Channels SDK 构建的 OpenTag 与开源 AI 同事工作区 OpenBot）[S6]，并向上通过 A2A 协议作为对等节点向其他远程 Agent 暴露能力 [S8][S9]。

不过需要指出的是，上述四维组合（定时主动 + 批量结构化工作流 + 交互式伴随 + 多入口）代表的是 2026 年头部 AI Native 垂直产品的**演进主线与参考架构**，而非所有创业团队在第一天就全部铺开的标配；Google 官方协议指南也明确建议团队按需渐进引入能力，通常从 MCP 数据/工具接入起步，再随业务复杂度逐步叠加多 Agent 协作、流式交互与生成式 UI [S4]。

### 2. A2UI 1.0 + AG-UI + A2A + MCP 协议栈的真实定位与边界

2026 年主流开放协议栈已形成清晰的正交分层，彼此互补而非替代 [S4][S7]：

| 协议层 | 定位与职责 | 核心机制与 2026 年演进要点 | 明确边界（不做什么） |
| :--- | :--- | :--- | :--- |
| **MCP** (Model Context Protocol) | **Agent ↔ 工具与上下文数据** [S4][S7][S10] | 标准化 Server 暴露三大原语：`Tools`（可执行函数）、`Resources`（应用驱动的数据上下文）、`Prompts`（可复用模板），支持 `tools/list` 能力发现 [S10]。扩展规范 **MCP Apps** 允许工具通过 `ui://` 资源返回完整 HTML/JS/CSS 并在宿主沙箱 `iframe` 内渲染自定义交互视图，通过 JSON-RPC `ui/*` 方言双向通信 [S11]。 | MCP Server 原则上保持隔离，不能读取完整会话历史或窥视其他 Server，复杂编排留在 Host 侧 [S10]；不负责跨组织多 Agent 任务协商 [S9]。 |
| **A2A** (Agent2Agent Protocol) | **Agent ↔ Agent 跨框架/跨厂商协作** [S4][S8][S9] | 基于 HTTP、JSON-RPC 2.0 与 SSE（含规范 Protobuf 定义），支持能力发现（Agent Card / well-known URL）、模态协商、长时异步任务（流式更新与推送通知）以及**不透明执行（Opaque Execution）**——协作方无需暴露内部状态、记忆或私有工具 [S4][S8][S9]。2026 年已发布 A2A 1.0 并捐赠至 Linux 基金会 / AAIF [S5][S9]。 | 不替代 MCP 的工具调用层，也不定义前端组件渲染细节 [S4][S9]。 |
| **AG-UI** (Agent–User Interaction Protocol) | **Agent 后端 ↔ 用户前端应用的双向事件流传输层（How to stream）** [S4][S6][S7] | 轻量级事件驱动协议，运行在 HTTP/SSE 或 WebSockets 之上，标准化约 16 类执行事件（如文本增量、工具调用、状态同步、人工介入暂停），消除前端对接不同 Agent 框架的样板解析代码 [S4][S6]。AG-UI 与渲染目标解耦，客户端可以是 Web、终端、移动端或 Slack/Teams 等 IM 渠道 [S6]，并可通过握手代理后端的 MCP/A2A Agent [S7]。 | AG-UI 负责“怎么流式传输事件与状态”，自身不限定具体的声明式 UI 组件 Schema [S4][S7]。 |
| **A2UI 1.0** (Agent-to-User Interface) | **声明式生成式 UI 载荷规范（What to render）** [S1][S3][S4] | 2026 年 11 月正式发布 1.0 [S3]。基于 JSON 流将 UI 结构与数据模型分离，定义四大核心消息：`createSurface`、`updateComponents`、`updateDataModel`、`deleteSurface` [S1]。1.0 引入双向 RPC 函数调用（`callRendererFunction` / `callAgentFunction`）、单 Surface 混用多 Catalog（`@catalogId`）、可替换推理格式及移除内置主题字段以把品牌样式交还宿主 [S2][S3]。官方提供 React/Angular/Lit/Flutter/SwiftUI/Jetpack Compose 原生渲染器与 Python/TypeScript/Dart Agent SDK [S3]。 | **传输无关**：A2UI 只声明“渲染什么原生组件”，通常承载在 AG-UI、A2A、MCP、WebSockets 或 REST 之上 [S1][S5]。与 MCP Apps 的 iframe 自定义 HTML 路线互补：A2UI 强调复用宿主原生设计系统与安全可控，MCP Apps 强调沙箱内高度自由的定制前端 [S3][S11]。 |

对基于 DSH 基建设计 AI Native 垂直样例架构而言，这套协议边界的直接启示是：底层能力/数据源接入对齐 **MCP**，跨系统/跨团队外部协作入口预留 **A2A**，前端与多渠道（Web/IM）状态事件流对齐 **AG-UI** 语义，而需要 Agent 动态拼装的结构化卡片、表单与交互仪表盘采用 **A2UI 1.0**（原生设计系统优先）或 **MCP Apps**（独立沙箱富视图）承载 [S3][S4][S6][S11]。

## Q2: Vercel ui-sdk.dev 的核心架构与分发范式（行为原语 + 框架适配器 + Agent Skill + createAgent/WebMCP）如何被社区评价，以及将其迁移到 Agent 底座分发时的优势与局限是什么？

### 1. Vercel ui-sdk.dev 的核心架构与 Agent-First 分发范式

Vercel Labs 于 2026 年 11 月开源发布的 **UI SDK**（`vercel-labs/ui`，Apache-2.0，当前处于 `0.1.0-beta.1`）[S20][S21][S24]，自我定位不是传统组件库，而是“组件库之下的一层（the layer underneath a component library）” [S22]。其核心架构把 AI Agent 同时内建为**组件构建者（component builder）**与**界面使用者（UI user）**两个一等角色 [S22]：

1. **行为原语层（`@ui-sdk/core`）**：沉淀 50+ 无样式、框架无关的交互行为函数（如 `createPopup`、`createSelection`、`createTypeahead`、`createRovingFocus`、`createFocusRecovery`、`createVirtualizer`），统一封装键盘导航、焦点管理、状态机与 ARIA 无障碍属性 [S17][S22][S23]。开发者或 Agent 通过 `definePrimitive` 将状态、操作 `api`、结构 `slots` 与暴露给 Agent 的 `agent` 操作声明打包为单一原语定义 [S22][S23]。
2. **多框架薄适配器层**：在 `@ui-sdk/core` 之上提供 React（需 React 19+）、Vue（3.5+）、Svelte（5.33+）、Solid（2.0+）与 Web Components 等适配器，通过 `createParts` 将同一份行为原语渲染到不同前端框架，并附带 50+ 由相同原语拼装的开箱无样式组件与行为测试工具 [S17][S23][S24]。
3. **Agent Skill 分发与代码生成工作流**：官方文档直白提出“人类无需手写底层行为组合，让 Coding Agent 来写” [S17][S23]。分发采用跨平台开放 Agent Skills 规范，通过 `npx skills@latest add vercel-labs/ui --skill ui-sdk` 安装（同时在 `node_modules/@ui-sdk/core/skills/ui-sdk/SKILL.md` 与版本匹配的 Markdown 文档中随包分发），指导 Coding Agent 按需挑选行为原语、拼装目标框架组件并运行键盘/焦点/ARIA 测试 [S18][S22][S23]。这与 2026 年 3 月 shadcn/ui CLI v4 推出的 `shadcn/skills` + `shadcn info --json` 项目上下文注入 + MCP Server 检索注册表的演进方向高度呼应 [S26][S27][S28]。
4. **运行时 Agent Bridge（`createAgent`）与 WebMCP 暴露**：页面渲染前初始化 `createAgent()` 即可通过内部注册表发现所有 UI SDK 组件，并向应用内或服务端 Agent 暴露三个结构化工具——`snapshot`（列出组件、状态与可用动作）、`query`（按标签/文本检索组件或选项）与 `act`（直接调用组件 API 执行多步操作），无需截图或模拟 DOM 点击 [S18][S22][S23]。通过 `registerTools` 还可将这些工具经由浏览器 `document.modelContext` 以 **WebMCP** 形式暴露给浏览器内置 Agent [S19][S25]。权限控制提供 `createAgent({ allow })` 回调、`onValueChange` 中的 `details.source === "agent"` 拦截取消以及 `data-agent-confirm` 人工确认属性 [S22][S23]。

### 2. 社区评价：认可方向，但对成熟度、基准与安全默认值持审慎态度

综合 InfoQ、技术博客实测与 GitHub Issue 追踪，社区对 `ui-sdk.dev` 的反馈呈现明显的“理念肯定、落地审慎”态势：
- **正面评价**：开发者高度认可其“行为原语与渲染解耦 + 为 Agent 提供结构化操作接口”的双重设计，认为相比基于截图/坐标点击的浏览器操作，语义化的 `snapshot`/`query`/`act` 桥接大幅降低了交互脆弱性与 token 消耗 [S22][S25]；项目开源 18 天即获得 2900+ Stars [S23]。在 Vercel 官方单页设置任务基准中，接入 Agent Bridge 后工具调用从 17 次降至 2 次（此前版本为 5 次/7 次，token 消耗约下降 60%—79%），不过 Vercel 自身也说明收益主要来自 Agent Bridge 而非组件库本身（用普通浏览器工具操作 UI SDK 页面同样需要 17 次调用）[S18][S23]。
- **质疑与局限**：
  1. **早期 Beta 缺陷与生态门槛**：社区实测（如 Gabriel Espinheira 评测）认为尚不足以替代 Radix 或 Base UI；除 `0.1.0-beta.1` API 仍会变动、强制要求 React 19+ 之外 [S24][S25]，实测其 Select 组件 gzip 体积（不含 React）达 64.2KB，高于 Base UI 的 45.5KB [S23]，且早期出现过滑块 `onValueCommit` 未触发（#1097，已修复）、双层 Modal 下层仍可点击（#1047）等行为边界 Bug [S23]。
  2. **基准说服力不足**：独立分析指出 Vercel 的基准仅基于单一设置页任务且两周内两次修订数据，尚缺独立第三方大规模复现 [S23]。
  3. **安全默认值偏宽松与 WebMCP 兼容性**：官方文档明确“未提供 `allow` 回调时，Agent Bridge 默认允许所有受支持动作”，评论者普遍警告生产环境必须先写显式授权与人工审批边界再开启桥接 [S23][S25]；同时 `registerTools` 依赖浏览器实现 `document.modelContext`（WebMCP），现阶段远非全浏览器通用能力 [S25]。

### 3. 将“原语 + 适配器 + Agent Skill + 结构化运行时桥接”迁移到 Agent 底座（如 DSH）分发的优势与局限

把 `ui-sdk.dev` 与 `shadcn/ui v4` 代表的 Agent-First 分发范式迁移到 DSH 这类面向垂直应用的 Agent 底座时，呈现出清晰的结构性利弊：

- **核心优势**：
  1. **降低 Coding Agent 装配垂直应用的幻觉与漂移**：SkillsBench（覆盖 11 个领域、84 项任务）的实证研究表明，经过策展的高质量定向 Skill 可使 Agent 任务通过率平均提升 16.2 个百分点，在强领域知识场景提升更高，且 2—3 个聚焦型 Skill（+18.6 点）显著优于把所有规则塞进一份巨型文档（-2.9 点）[S29]。将 DSH 的插件契约、配置校验、Session 投影与垂直模板拆分为聚焦 Skill，并配合类似 `shadcn info --json` 的项目自省命令与版本随包文档，可让 Coding Agent 稳定产出符合架构约束的垂直应用代码 [S23][S27]。
  2. **原语复用 + 样例薄装配，天然适配跨行业复制**：就像 `@ui-sdk/core` 把底层状态机/无障碍做成稳定原语、把业务组件交给 Agent 按需拼装一样，DSH 底座可将“定时调度、批量结构化工作流、HITL 收件箱、多端接入、审计与权限护栏”沉淀为不可绕过的核心原语/插件，而把科研文献追踪、量化因子研究、考培刷题诊断等行业外壳做成可由 Agent 基于 Skill 快速定制的薄样例层 [S15][S22]。
  3. **人机同构的可观测与可操作表面**：借鉴 `createAgent` 的 `snapshot`/`query`/`act` 与 `details.source === "agent"` 审计标记，底座可将垂直应用的状态与动作同时暴露给人类 UI 与上层编排 Agent（或外部 A2A/MCP 调用方），避免为“人类操作”和“Agent 操作”维护两套割裂逻辑 [S22][S25]。

- **关键局限与风险**：
  1. **Agent 底座的副作用与安全风险远高于前端 UI**：UI 层的默认放行最多误改表单，而 Agent 底座涉及外部 API、代码执行、金融交易或定时外发消息；绝不能照搬 `ui-sdk` “默认允许所有动作”的宽松策略，必须坚持默认拒绝、显式能力授权与高危动作人工确认 [S13][S23][S25]。
  2. **Skill 质量方差与供应链/提示注入风险**：2026 年对 47,150 个公开 Skill 的评估显示平均质量仅 6.2/12，安全审计在 22,511 个 Skill 中发现逾 14 万处问题，Snyk ToxicSkills 检出 36% 含提示注入 [S29]。由于 Skill 可附带可执行脚本，底座分发必须坚持“官方随包签发、聚焦拆分、CI 评测门禁”，而非盲目聚合社区 Skill [S23][S29]。
  3. **长生命周期状态与升级维护成本**：shadcn 与 `ui-sdk` 将生成代码直接落入用户仓库（copy-into-repo / agent-generated），在 UI 样式层易于定制，但对 Agent 底座而言，如果将核心编排逻辑、状态迁移或安全策略“拷贝生成”进业务仓库，会导致后续协议升级（如 A2UI/MCP/A2A 演进）与漏洞修复难以同步 [S4][S24][S26]。因此底座分发应划清边界：**运行时内核、协议适配与安全护栏以受控依赖包（SDK/插件）形式演进；仅把垂直业务工作流、提示词/Skill 与定制视图交给 Coding Agent 生成并归业务仓库所有** [S15][S25][S27]。

## Sources
- [S1] v1.0 Protocol Specification - A2UI — https://a2ui.org/specification/v1.0-a2ui/ — accessed 2026-12-07 — Defines A2UI 1.0 streaming JSON UI protocol, four core message types, and structure/data separation.
- [S2] v1.0 Evolution Guide - A2UI — https://a2ui.org/specification/v1.0-evolution-guide/ — accessed 2026-12-07 — Documents A2UI 1.0 changes including bidirectional RPC function calls, mixed catalogs, and theme removal.
- [S3] A2UI 1.0: Build delightful, fast, reliable, agentic experiences — https://developers.googleblog.com/a2ui-10-build-delightful-fast-reliable-agentic-experiences/ — accessed 2026-12-07 — Official Nov 2026 Google launch post detailing A2UI 1.0 native renderers and multi-language agent SDKs.
- [S4] Developer's Guide to AI Agent Protocols — https://developers.googleblog.com/developers-guide-to-ai-agent-protocols/ — accessed 2026-12-07 — Authoritative mapping of MCP, A2A, A2UI, and AG-UI boundaries and incremental adoption guidance.
- [S5] A2UI v0.9: The New Standard for Portable, Framework-Agnostic Generative UI — https://developers.googleblog.com/a2ui-v0-9-generative-ui/ — accessed 2026-12-07 — Explains A2UI transport independence, AG-UI day-zero middleware compatibility, and A2A 1.0 launch context.
- [S6] AG-UI Overview - Agent User Interaction Protocol — https://docs.ag-ui.com/introduction — accessed 2026-12-07 — Official AG-UI spec overview covering bidirectional event streaming and multi-channel clients including Slack/Teams.
- [S7] MCP, A2A, and AG-UI - Agent User Interaction Protocol — https://docs.ag-ui.com/agentic-protocols — accessed 2026-12-07 — Clarifies how AG-UI connects agents to users and fronts MCP/A2A backends alongside generative UI specs.
- [S8] Agent2Agent A2A Protocol Specification — https://a2a-protocol.org/latest/specification/ — accessed 2026-12-07 — Normative A2A specification for cross-vendor agent discovery, modality negotiation, and collaborative tasks.
- [S9] What is A2A? - A2A Protocol — https://a2a-protocol.org/latest/topics/what-is-a2a/ — accessed 2026-12-07 — Official A2A design principles: JSON-RPC/SSE, asynchronous long-running tasks, and opaque execution.
- [S10] Architecture overview - What is the Model Context Protocol MCP? — https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture — accessed 2026-12-07 — Official MCP 2026 architecture defining Tools, Resources, Prompts, discovery, and server isolation.
- [S11] MCP Apps - Model Context Protocol — https://modelcontextprotocol.io/extensions/apps/overview — accessed 2026-12-07 — Official MCP Apps extension spec for sandboxed iframe HTML interfaces and ui/* JSON-RPC communication.
- [S12] UX for Agents, Part 2: Ambient - LangChain — https://www.langchain.com/blog/ux-for-agents-part-2-ambient — accessed 2026-12-07 — Primary LangChain post introducing ambient agents and human-in-the-loop inbox UX.
- [S13] Reactive vs Proactive AI Agents Explained 2026 - QX Labs — https://www.qxlabs.com/blog/reactive-vs-proactive-ai-agents — accessed 2026-12-07 — Breaks down 2026 trigger tiers from reactive to scheduled, event-driven, and bounded proactive agents.
- [S14] Ambient Agents: AI Agents That Act on Events, Not Prompts - Taskade — https://www.taskade.com/wiki/ai-agents/ambient-agents — accessed 2026-12-07 — Summarizes LangChain ambient agent notify/question/review patterns and Agent Inbox workflow.
- [S15] OpenClaw and Ollama in Agentic AI: Toward Fully Autonomous and Layered Systems — https://arxiv.org/html/2607.28629 — accessed 2026-12-07 — 2026 arXiv paper detailing layered agentic runtime decoupling inference, scheduling, memory, and governance.
- [S16] The 5 AI-Native ERPs of 2026 That Earn the Label | ERPClaw — https://www.erpclaw.ai/blog/5-ai-native-erps-that-earn-the-label/ — accessed 2026-12-07 — Industry evidence of 2026 AI-native finance products embedding proactive agent workflows and audit trails.
- [S17] UI SDK — https://ui-sdk.dev/ — accessed 2026-12-07 — Official Vercel UI SDK site describing behavior primitives, multi-framework adapters, and agent-first workflow.
- [S18] Built for Agents - UI SDK — https://ui-sdk.dev/docs/agents — accessed 2026-12-07 — Official UI SDK agent docs covering agent.snapshot, skills workflow, and Agent Bridge benchmark figures.
- [S19] WebMCP - UI SDK — https://ui-sdk.dev/docs/agents/connect-an-agent/webmcp — accessed 2026-12-07 — Official docs on registerTools exposing snapshot, act, and query to browser agents via WebMCP.
- [S20] Introducing UI SDK — https://ui-sdk.dev/docs/core/changelog/introducing-ui-sdk — accessed 2026-12-07 — Official Nov 12, 2026 launch changelog introducing UI SDK behaviors and createAgent.
- [S21] GitHub - vercel-labs/ui — https://github.com/vercel-labs/ui — accessed 2026-12-07 — Primary open-source repository for Vercel UI SDK under Apache-2.0.
- [S22] Built by Agents, Used by Agents: Vercel's UI SDK - azukiazusa.dev — https://azukiazusa.dev/en/blog/ui-sdk-agent-ready-behaviors/ — accessed 2026-12-07 — Hands-on technical walkthrough of definePrimitive, createAgent, allow callback, and details.source checks.
- [S23] Vercel UI SDK Explained: Agent Bridge and Its Benchmarks — https://blog.pebblous.ai/blog/vercel-ui-sdk-agent-bridge/en/ — accessed 2026-12-07 — Detailed audit of UI SDK benchmarks, bundle size review, permission defaults, and GitHub issues #1097/#1047.
- [S24] Vercel Releases UI SDK for Agents to Compose UI from Reusable Behaviors - InfoQ — https://www.infoq.com/news/2026/11/vercel-ui-sdk/ — accessed 2026-12-07 — Independent coverage of 0.1.0-beta.1 release, framework peer version requirements, and developer reactions.
- [S25] Vercel UI SDK for Agent-Ready Components - Deepak Kumar — https://officialdeepak.in/blog/composing-agent-ready-interfaces-with-vercel-ui-sdk — accessed 2026-12-07 — Architectural review warning on beta maturity, explicit approval policies, and limited WebMCP browser support.
- [S26] March 2026 - shadcn/cli v4 — https://ui.shadcn.com/docs/changelog/2026-03-cli-v4 — accessed 2026-12-07 — Official shadcn/ui v4 changelog introducing shadcn/skills, presets, and inspectable CLI workflows for coding agents.
- [S27] Skills - shadcn/ui — https://ui.shadcn.com/docs/skills — accessed 2026-12-07 — Official docs detailing shadcn skill context injection via shadcn info --json and registry authoring guidance.
- [S28] MCP Server - shadcn/ui — https://ui.shadcn.com/docs/mcp — accessed 2026-12-07 — Official shadcn MCP server docs for natural-language registry browsing, search, and installation.
- [S29] The Agent Skills Ecosystem in 2026: Who's Building, What's Working — https://agentman.ai/blog/agent-skills-ecosystem-report-2026 — accessed 2026-12-07 — Summarizes SkillsBench pass-rate gains, focused vs monolithic skill impact, and Snyk ToxicSkills security findings.
