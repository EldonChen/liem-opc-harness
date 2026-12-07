## 1. 产品市场定位、差异化护城河与目标用户分层

### 1.1 业界三层栈分化与「可插拔多端 Agent Harness」定位

当前 Agent 工程生态已分化为清晰的三层技术栈：**Framework（积木层）** 侧重模型调用与工具抽象，**Runtime（状态编排层）** 侧重有状态工作流与检查点调度，**Harness（长程上下文工程与执行底座）** 则聚焦跨轮次持久化会话、上下文管理、沙箱化工具执行循环与可观测交付闭环 [55][56]。DeepSeek Harness（DSH）在架构上属于基于 Cordis 微内核的全插件化 Agent Harness（all-plugin Cordis agent harness），已内置核心会话与执行循环（`packages/core/`、`packages/session/`、`packages/compaction/`）、沙箱与工具环境（`packages/shell/`、`packages/sandbox/`、`packages/fs/`、`packages/mcp/`）、多 Agent 与编排能力（`packages/subagent/`、`packages/team/`、`packages/workflow/`、`packages/schedule/`）、Profile 配置组合层（`packages/bundle/`）以及前后端 GUI 宿主底座（`packages/host/`、`packages/client/`、`packages/api/`）[1][2]。

基于上述技术栈分化与仓库既有资产，本框架（基于 DSH Fork 改造）的产品定位应确立为**「可插拔多端 Agent Harness（应用级运行底座）」** [1][2][55][56]。该定位明确规避与既有成熟生态在底层流式 UI 基础设施（Vercel AI SDK）[20]、轻量级代码优先编排原语（OpenAI Agents SDK）[23][25] 或通用状态图运行时（LangGraph）[16] 展开同质化竞争，转而承接从“模型能力”到“完整可交付多端 Agent 应用”之间的工程运行底座层 [1][2]。

### 1.2 主流生态横向对比与不可替代的差异化交集

为界定本框架的生态位，以下从抽象层级、核心能力、分发与扩展模式及目标开发者四个维度，将其与业界五大代表性生态进行横向对比：

| 生态 / 框架 | 抽象层级与核心定位 | 核心能力重心 | 分发与扩展模式 | 典型目标用户 |
| :--- | :--- | :--- | :--- | :--- |
| **Mastra** | TypeScript 全栈 Agent 应用框架（Node 20+）[11] | Agents、Tools、Workflows、本地可视化调试台（Mastra Studio，`localhost:4111`）[11] | `create-mastra` / `mastra init` 非交互 CLI + `@mastra/core` NPM 包；配套 `@mastra/mcp-docs-server`、随包 `SKILL.md` 文档及内置 `/api/mcp` 端点 [11][12][13][14][15] | 希望快速搭建全栈应用的 TypeScript/Node.js 开发者 [11] |
| **LangGraph** | 状态图编排与持久化执行引擎 [16] | 底层有状态、可循环的多角色 Agent 编排与持久化检查点（checkpointing）[16][17] | `langgraph new` 拉取开源模板仓库（clone-and-own 代码所有权）+ NPM/PyPI 运行时 + `langgraph.json` 声明式配置 [17][18][19] | 需要精细控制状态图与路由逻辑的 Python/JS AI 工程师 [16][17] |
| **Vercel AI SDK** | 前端 / 全栈 Web 流式 AI 基础设施 [20] | 模型推理抽象、结构化输出、工具调用、流式 UI Hooks（`useChat`、`streamText`）[20][21] | 轻量 NPM SDK（`ai`、`@ai-sdk/*`）+ 全栈模板市场（`vercel.com/templates`）+ `npx ai-elements`，强调 Serverless/Edge 与 AI Gateway [20][21][22] | 全栈 Web 与前端工程师（深度适配 Next.js）[20] |
| **OpenAI Agents SDK** | 轻量级、最小抽象的代码优先编排库 [23] | Agent 循环、多 Agent 交接（handoffs）、护栏（guardrails）、追踪与沙箱集成，运行于宿主自有进程 [23][24] | 纯包管理器依赖（`pip install openai-agents` / `npm install @openai/agents zod`）+ 可选扩展包，不强制目录结构 [24][25] | 希望完全掌控主循环、排斥重型框架的 Python/TS 开发者 [23][25] |
| **Koishi / Cordis** | 运行时动态可组合插件元框架与机器人生态 [26][27] | 基于 `Context` 依赖注入与分层生命周期管理，支持插件热加载、配置热更新与无泄漏卸载 [26][27] | `create-koishi`（`koishijs/boilerplate`）+ `koishi.yml` 声明式插件树 + `external/` 本地插件目录 + 内置插件市场 [26][27][28] | 跨平台长连接机器人组装者与插件开发者 [26][27] |
| **本框架（DSH Fork）** | **可插拔多端 Agent Harness（应用级运行底座）** [1][2][55][56] | 长程 append-only 会话、沙箱/工具循环、前后端编译面隔离、Cordis 动态插件树、多端宿主与 IM 连接器 [1][2][6][9][10][55] | NPM 核心包与 Bundle + 单文件 JSON 插件市场 + 声明式 `cordis.yml`/overlay + 面向 Coding Agent 的轻量骨架（详见第 3 节）[1][5][7][48][49] | 需交付完整多端产品的独立开发者（OPC）与 AI 原生小团队 [1][2] |

对比可见，本框架的不可替代护城河并非来自单一维度，而是由四项能力的交集共同构成：

1. **生产级长程 Harness 执行底座**：内置基于追加式（append-only）`SessionEvent` 日志的持久化会话体系，强制执行“对模型可见 ⟺ 必须落盘日志（Model-visible ⟺ logged）”不变量以支撑确定性回放 [1][2]；同时具备工具守卫循环、本地/受限沙箱执行、远程 BFF 协议层（`packages/api`）以及 Host 与 Client 严格物理隔离的双编译面架构 [1][2][6][55]。
2. **Cordis 动态插件树与单文件插件市场闭环**：与传统静态 import 组合的框架不同，底座完整继承了 Cordis 的 `ctx.effect()`/`ctx.on()` 副作用自动回收机制、三维能力接缝（Service Definition / Service Provider / Consumer）以及 Profile/Bundle 叠层配置（`dsh.bundle.patch` 与 `cordis.yml`）[1][2][5]，并原生配套运行时插件管理器（`packages/boot/plugin-manager`）[49]、无依赖的单文件 Format 1 插件市场索引校验器（`packages/util/plugin-market-index`）[48] 与索引生成器（`apps/plugin-market-generator`）[7]，打通了“底座受控升级 + 插件按需拼装”的生态闭环。
3. **原生 IM 适配器与第三方连接器基础**：仓库内已具备 `vendor/im` IM 适配器基础以及覆盖飞书、钉钉、企业微信、Notion、Linear 等协作平台的连接器插件族（`packages/connector/`）[9][10]，使框架天然具备向“IM 数字同事”与跨平台业务自动化延伸的土壤，而无需从零构建通道接入层。
4. **以 Coding Agent 为一等公民的工程基因**：底座原生沉淀了 `AGENTS.md` 工程契约与 `packages/skill/` 技能加载体系，能够直接对齐 `agentskills.io` 开放技能规范，使外部开发者借助主流 Coding Agent 进行项目初始化与插件开发成为一等工作流 [1][26][32]。

### 1.3 目标用户分层与 Pre-Stable API 约束

结合产品能力深度与上游仓库的当前成熟度，目标用户需划分为两个梯度，并明确各梯度的适配边界：

- **首选目标群体：独立开发者（OPC，One-Person Company）与 2–10 人 AI 原生小团队** [1][2]。这类团队的核心诉求是以单套 TypeScript 插件栈快速交付完整可运行的垂直领域 Agent 产品——不仅需要模型调用，还必须同时交付 Web/Desktop GUI、持久化会话、工具沙箱、凭权管理与业务插件 [1][2]。若基于 Vercel AI SDK 或 OpenAI Agents SDK 从零组装整套会话存储、UI 视图与安全沙箱，前期工程搭建成本过高；借助本框架的完整 Harness 底座、插件市场与 Agent 快速初始化能力，可将基础设施搭建周期压缩至小时级，使团队精力聚焦于垂直领域插件开发 [1][20][23]。
- **次选目标群体：企业内部 AI 应用平台团队** [1]。企业平台团队对多应用能力共享、执行沙箱、统一声明式配置（`cordis.yml`）及私有插件市场存在天然需求 [1]，但同时对公共 API 稳定性、严格 SemVer 语义化版本承诺与平滑升级路径要求极高。本仓库 `AGENTS.md` 明确标注 DSH 公开 API 当前处于 **pre-stable** 阶段（公共 API 变更需同步更新全部消费者），且核心引擎 Cordis 采用固定上游 SHA 的源码 vendoring 方式维护于 `vendor/` 目录 [1]。因此，在公共 API 契约趋于稳定、并建立起完善的私有 Registry 与 Bundle 版本治理机制之前，短期不宜将重治理的企业级市场作为主攻方向，避免陷入高频升级与契约摩擦 [1]。

### 1.4 警惕“五端形态平权”风险：旗舰宿主应用与薄导出面的分层策略

本框架在架构上计划覆盖五类应用与集成形态：单体云应用（Web UI / 小程序 / Native App）、Standalone Desktop App、IM Chat Bot / 数字同事、编码 Agent 插件生态，以及 MCP / A2A / ACP 开放协议接口。然而，在公开 API 仍处于 pre-stable 的早期阶段，**最大的产品定位风险在于将五类形态全部列为一级研发目标的“形态平权”倾向**——这不仅会在核心循环或 `SessionEventMap` 演进时成倍放大跨端联动与回归测试成本 [1]，还会造成平台边界蔓延与开发者心智稀释，使产品失去清晰的杀手级默认入口 [1]。

从运行时控制权与集成方向审视，五类形态本质上分属三个不同层级，应在产品路线中严格区分**「旗舰宿主应用」**与**「薄协议/插件导出面」**：

1. **旗舰宿主应用层（单体云应用 / Standalone Desktop App / IM 数字同事）**：三者均属于完整的应用宿主，直接承载用户交互入口、会话生命周期以及 `packages/api` 远程 BFF 或 IM 通道网关 [1][6][9]。在框架演化初期，团队应从中选定 **1–2 个旗舰形态**作为首选主入口优先跑通端到端体验，并以该旗舰形态的真实业务诉求牵引底座裁剪与能力演进，而非在五个战线上同步铺开。
2. **外部编码 Agent 插件壳（薄导出面）**：面向 Claude Code、OpenAI Codex CLI、Cursor、Antigravity 等外部编码 Agent 生态时，主循环与交互界面由外部宿主掌控，扩展资产必须遵循各宿主平台的声明式清单与技能规范（如 `agentskills.io` `SKILL.md`、Claude Code `.claude-plugin/plugin.json`、Cursor `.cursor-plugin/plugin.json`、Codex 与 Antigravity 的 `plugin.json`）[32][41][42][45][60]。此类形态不应建设为独立维护的厚宿主，而应定位为从核心领域能力自动生成的薄插件壳。
3. **开放协议接口层（薄导出面）**：MCP（Agent 连接外部工具与数据的标准）[33]、A2A（跨 Agent 异步任务委派标准）[38] 与 ACP（编辑器与编码 Agent 解耦标准）[40] 均属于标准化协议暴露面。它们应在统一 Harness 内核之上以轻量适配层按需挂载，避免在早期阶段与旗舰宿主应用争夺核心研发资源（五类形态的具体集成架构与协议映射详见第 4 节）。
