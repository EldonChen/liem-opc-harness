# 基于 DeepSeek Harness Fork 改造可拓展多端 Agent 应用开发框架 — Roundtable Report

> 本报告基于 **liem-opc-harness 架构改造圆桌会议**（3 拍深度研讨、4 位架构专家与仓库源码实查）整理而成。会议围绕 Fork 自 DeepSeek Harness（DSH）的 419 包工作区，系统明确了“可插拔多端 Agent Harness”的产品定位与目标人群，针对团队刚拉取仓库、对代码掌握尚浅的现状制定了“先摸底、后逻辑隔离、三波渐进裁剪”的低风险路径，并确立了“平台 NPM 核心包 + 插件市场”与“用户非交互 CLI 业务大仓”的双轨分层分发架构，以及单体内核向 Web/小程序/Native、Standalone Desktop、IM 数字同事、主流编码 Agent 插件与 MCP/A2A/ACP 协议的统一集成方案 [1][2][4][61]。

---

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

---

## 2. 仓库全景结构盘点与低风险渐进式裁剪方案

基于 DeepSeek Harness（DSH）Fork 开展二次开发时，首要工程前提是准确掌握仓库的真实规模、依赖拓扑与运行时边界 [1][4][61]。在尚未建立完整的依赖视图前直接大规模物理删包，极易触发工作区安装断裂、本地测试失败以及后续上游同步时的大量冲突 [4][5][57][62]。因此，仓库整理应先完成全景盘点与核心底座定界，再通过“逻辑隔离先行、零耦合孤岛跟进、随业务演进物理剥离”的三波渐进策略稳妥推进 [2][3][5][63]。

### 2.1 仓库真实规模与模块拓扑全景

对本仓库工作区配置与目录结构的实查表明，仅 `packages/*/*` 目录下即包含 **419 个工作区包**，同时外围还分布着 vendored 依赖、原生扩展、独立应用、文档站点、性能基准与 Python 运行时等目录 [1][4][61]。其整体拓扑与体量分布如下表所示：

| 层级 / 目录 | 规模与代表性分组 | 核心定位与现状说明 |
| :--- | :--- | :--- |
| **`packages/*/*`（体量集中区）** | `client`（80）、`experimental`（79）、`util`（24）、`session`（23） [1][4][61] | 前端 UI 组件与状态、实验性能力孵化、零依赖通用工具及持久化会话实现占据了工作区包数量的主要份额 [1][3][8][61]。 |
| **`packages/*/*`（核心与能力骨干）** | `host`（11）、`core`（10）、`shell`（10）、`api`（9）、`connector`（9）、`llm`（9）、`subagent`（9）及 `boot`/`bundle`/`typert`/`skill`/`mcp` 等分组 [1][3][4][61] | 承载 Agent 循环、模型抽象、命令执行、远程网关、外部连接器、子代理编排、启动与组合等运行时骨架 [1][2][3][6][10]。 |
| **`vendor/*` 与 `vendor/im/*`** | vendored Cordis 引擎与 IM 适配器源码 [1][9][61] | 锁定上游源码副本并维护上游 SHA 清单；`vendor/im/*` 提供既有 IM 渠道适配基础 [1][9]。 |
| **`native/system`** | `@deepseek-ai/node-addon-system` 原生扩展 [1][53][61] | 承载 Landlock 沙箱启动器，并与本地默认测试链路绑定 [4][53][61]。 |
| **`apps/*`** | 含 `apps/plugin-market-generator`、`apps/desktop-publisher` 等应用 [7][51][61] | 混合了可复用的插件市场索引生成器与仅服务 DSH 官方发版的桌面发布器 [7][51]。 |
| **外围独立目录** | `benchmarks`、`website`、`python/sdk-runtime` [1][4][54][61] | 分别对应仓库级性能门禁、VitePress 文档站点投影以及 Python SDK 与运行时 [1][4][54]。 |

在评估裁剪范围时，必须严格区分**“仓内存在”**与**“运行时加载”**两个概念 [63]。仓库中的 `scripts/product-package-policy.ts` 已对非默认运行时包建立了显式分类机制：将 `browser-use`、`computer-use`、`lsp/*`、`ssh/*`、`connector/*`、`subagent-claude-code`/`codex` 等能力明确标记为 `optional`，这些包在默认情况下并不会进入 `dsh-base` 运行时 [63]。同样，`packages/experimental/` 遵循“实验状态与可选分发解耦、非实验包须有产品消费方”的治理原则，实验包默认亦不构成核心运行时的必选依赖 [1][8]。这意味着 419 个工作区包并不等同于运行期全部加载的体积与复杂度，暂留未启用的 `optional` 与 `experimental` 包几乎不带来运行期负担 [8][63]。

### 2.2 不可动摇的核心底座边界

无论上层业务形态如何演进，以下四层能力共同构成可插拔多端 Agent Harness 的最小不可动摇底座，在任何裁剪阶段均应完整保留并维持其核心契约 [1][2]：

1. **微内核与扩展法则（`vendor/` Cordis 引擎）**：完整保留 vendored Cordis 引擎及其 `ctx.effect()` / `ctx.on()` 副作用自动回收机制、服务定义/提供方/消费方三元能力接缝（Capability Seam），以及“扩展点优先、不直接修改 `agent-loop`”的插件化架构约束 [1][2]。
2. **核心执行与持久化会话层（`core` / `llm` / `session`）**：保留 `packages/core/*` 的 Agent 与会话核心接口、`packages/llm/*`（以 `ctx.llm` 配合 `llm-pi-ai` 作为多模型接入基线），以及 `packages/session/*` 的 append-only 持久化日志与“Model-visible ⟺ logged”可重放原则 [1][2][3]。
3. **远程网关与前后端编译面隔离层（`api` / `typert` / `host` / `client`）**：保留 `packages/api/`（Typert RPC Gateway）与 `packages/typert/` 的类型图与远程接口层 [1][6]，同时保留 `packages/host/` 与 `packages/client/` 显式分离的 Host/Client 编译面架构，为多端复用与前端壳演进提供清晰边界 [1]。
4. **启动组合、协议与插件生态工具链（`boot` / `bundle` / `skill` / `mcp` 及市场工具链）**：保留 `packages/boot/`（含 `plugin-manager`）、`packages/bundle/` 的声明式 Profile 与 Bundle 叠层能力，保留 `packages/skill/` 与 `packages/mcp/` 的开放技能与工具协议底座，以及 `apps/plugin-market-generator` 与 `packages/util/plugin-market-index` 组成的单文件 JSON 插件市场生成与校验链路 [1][5][7][32][33][48][49]。

### 2.3 低风险、可回退的三波渐进裁剪方案

针对 Fork 初期团队对 419 个包依赖关系掌握尚浅的现实，若在首轮直接采取“立砍深层包”的激进策略，不仅容易因隐藏的直接依赖链导致安装和构建中断，还会在后续向上游 DSH 执行 `git rebase` 时制造大量 delete/modify 冲突，削弱 `git rerere` 对冲突解决记录的复用收益 [1][4][5][57][62]。更稳妥的工程路径是执行**可观测、可回退的三波渐进裁剪方案** [2][5][63]：

| 阶段 | 核心目标 | 源码变更方式 | 关键动作与前置条件 |
| :--- | :--- | :--- | :--- |
| **Wave 0：摸底与逻辑隔离** | 厘清全景依赖，跑通最小自有业务链路 | **零删源码**（纯配置/Profile 软屏蔽） | 对照 `packages/README.md` 与 `scripts/product-package-policy.ts` 绘制依赖全景 [3][63]；新建自有 Profile，在 `cordis.patch.yml` 中通过 `disabled: true` 逻辑关闭 DeepSeek 专属及非必需插件 [2][5]。 |
| **Wave 1：零耦合孤岛物理清理** | 消除明确无用的外围目录与双端维护税 | **仅清理零耦合外围目录** | 物理移除仅服务官方发布与展示的 `apps/desktop-publisher`、`website`、`benchmarks`，以及确认不需要的 `python/sdk-runtime`（同步解除修改 `SessionEventMap` 时联动 TypeScript 与 Python 双 SDK 的维护包袱）[1][4][51][54][61]。 |
| **Wave 2：随业务演进审慎物理剥离** | 解耦上游品牌绑定并精简工作区体量 | **解除依赖后分批物理剥离** | **硬前置条件**：自建基础 Bundle 已稳定替代 `dsh-base` 并彻底解除包依赖 [5][62]。随后分批剥离 DeepSeek 账号/认证/日志扩展、OTel 遥测、未启用 `optional` 分组、`packages/experimental/` 79 包三档治理对象，以及面向 DSH 内核过重的 `scripts/verify-*` 校验规则 [1][4][5][8][50][52][62][63]。 |

#### Wave 0 的工程价值

DSH 应用统一由 `dsh` Profile 启动并通过 `cordis.patch.yml` 组合或关闭插件 [1][2][5]。在 Wave 0 阶段坚持零删源码、以独立 Profile 与 patch 文件实现逻辑隔离，具备三项直接收益：第一，开发者无需在首周通读 419 个包，即可绕开误删依赖链后的连环报错 [4][61][62]；第二，配置完全可逆，排查故障时可随时对照上游默认 Profile 定位问题，避免过早陷入修复工作区门禁的消耗 [1][2][4]；第三，所有定制收拢在独立 Profile 与 patch 文件中，能将上游同步时的冲突面压至最低 [1][5][57]。

#### Wave 2 中的深层解耦与 `packages/experimental/` 79 包三档治理

进入 Wave 2 时，在自建基础 Bundle 替代 `dsh-base` 并解除 `deepseek-official` 默认模型硬编码之后，再有序移除 `packages/account/` 等 DeepSeek 专属绑定与 `packages/telemetry/` 等遥测包，并将 `packages/computer-use/`、`packages/browser-use/` 等重交互能力保持或降级为按需加载的外部可选插件 [1][5][50][52][62][63]。同时，可结合自有研发流程逐步精简原仓库中针对 DSH 内核设计的过重 `scripts/verify-*` 门禁规则 [1][4]。

对于体量庞大的 `packages/experimental/`（79 个工作区包），应依据“非实验包须有明确产品消费方、实验状态与可选分发解耦”的原则，实施**转正、外移、清理**三档分流治理 [1][8][61]：

| 治理档位 | 目标包范围 | 落地标准与去向 |
| :--- | :--- | :--- |
| **转正** | `im` / `im-bundle`（配合 `vendor/im`）、`webhook`、`plugin-market-bundle` [1][8][9][49] | 紧扣多端宿主、IM 通道与插件市场核心目标，在补齐能力接缝与测试覆盖后升级为正式受支持包 [1][8][9][49]。 |
| **外移** | `cua-mcp`、`hooks-claude-code`、`hooks-codex` 等生态桥接包 [7][8][41][42][49] | 迁出主仓库，改由单文件 JSON 插件市场按需分发，降低主仓维护负担 [7][8][41][42][49]。 |
| **清理** | 其余无明确产品消费方的实验包 [1][4][8] | 在确认无跨包引用后移出主工作区，停止拖累工作区构建与测试 [1][4][8]。 |

### 2.4 首轮禁删踩坑预警

在 Wave 0 与 Wave 1 阶段，以下三类目录与包群存在显式或隐式强耦合，**严禁在未满足前置条件前直接 `rm -rf`** [4][5][53][62][63]：

1. **`dsh-base` 直接依赖链**：`packages/bundle/base/package.json` 直接声明了对 `dsh-deepseek-account`、`dsh-deepseek-auth`、`dsh-deepseek-llm-api-extensions`、`dsh-llm-deepseek-account`/`api-key`、`dsh-plugin-package-inventory-deepseek`、`dsh-session-log-deepseek`、`dsh-otel`、`dsh-session-telemetry-otel` 与 `dsh-sandbox-local` 的依赖 [4][5][62]。在自建基础 Bundle 尚未替换 `dsh-base` 前，删除上述任意一环都会直接打断工作区依赖安装与构建流程 [4][5][62]。
2. **`native/system` 与 `dsh-sandbox-local` 耦合链路**：`native/system` 承载 Landlock 沙箱启动器，且根目录 `pnpm run test` 默认执行 `build:native-system`，同时 `dsh-sandbox-local` 位于 `dsh-base` 的直接依赖链中 [4][53][61][62]。首轮若为规避原生编译负担而贸然删除 `native/system`，将直接破坏本地单元测试与默认沙箱链路 [4][53][61][62]。
3. **`experimental` 与 `optional` 分组的跨包与复用风险**：`optional` 分组默认不进入运行时，暂留几乎无运行开销 [63]。在缺乏运行期实证基线的情况下对 `experimental`（79 包）或 `optional` 分组一刀切物理删包，极易误伤隐藏的跨包引用，或提前删除后续在多端与 IM 场景可直接复用的 `packages/connector/` 与 `vendor/im/` 能力 [8][9][10][63]。

### 2.5 立即可落地的日常缩容与认知降噪手段

在尚未开展任何大规模物理删包之前，开发团队即可通过以下三项零风险工程实践，在日常研发中立刻实现“逻辑缩容”与认知降噪：

1. **导出运行期真实插件树作为实证基线**：执行 `dsh --profile <name> --dump-config` 导出当前 Profile 在运行期实际生效的插件树 [2][8][63]。该输出能够直接过滤掉所有未启用的 `experimental` 与 `optional` 噪音，使开发者只需关注真实加载的插件子集，并可作为后续 Wave 1/2 物理裁剪的实证依据 [2][8][63]。
2. **使用 `pnpm --filter` 按变更面定向构建与单测**：遵循仓库“按变更面定向检查、不默认跑全仓”的既有约定，日常开发仅通过 `pnpm --filter` 针对自有 Bundle 与本次改动的包执行构建与单元测试，避免被 419 个包的全量任务拖慢反馈循环 [1][4][61]。
3. **沉淀面向业务开发的精简版 `AGENTS.md`**：基于 `packages/README.md` 的模块地图，在自有工作目录补充一份精简业务版 `AGENTS.md`，显式划分**“常改区 / 只读上游区 / 禁碰区”** [1][3][58]。该分区契约不仅能帮助新加入的人类开发者快速聚焦工作面，也能为接入仓库的 Coding Agent 划定清晰的修改边界与检索范围 [1][3][58]。

---

## 3. 分层所有权分发架构、上游 DSH 同步与 Agent 快速初始化

在确立“可插拔多端 Agent Harness”的产品定位并制定面向底座仓库的三波渐进式裁剪路线之后，框架对外分发形态决定了下游业务演进成本、上游 DeepSeek Harness（DSH）同步税以及 Coding Agent 的冷启动效率。综合仓库现有工程约束与外部主流生态实践，框架对外分发应明确否定“下游直接 Fork 精简大仓”的模式，转而采用“平台拥有 vs 用户拥有”的双轨分层所有权架构，并在维护方一侧建立低冲突的上游同步机制，在用户侧交付面向 Coding Agent 的快速初始化三件套 [1][11][27][29]。

### 3.1 否定下游直接 Fork：分发形态的结构性权衡

直接让独立开发者（OPC）或 AI 原生小团队 Fork 精简后的 DSH 仓库，在工程治理、上游升级与 AI 辅助开发三个维度均存在结构性缺陷：

- **Pre-stable API 契约演进与高频合并冲突**：DSH 当前公开 API 处于 `pre-stable` 阶段，契约变更要求同步更新全部消费方 [1]。若业务代码与 Harness 核心源码同处一个 Fork 仓库，上游核心的持续迭代将直接穿透至业务分支，引发高频 Git 合并与变基冲突 [1][29][30]。
- **重型内核门禁向业务开发泄漏**：DSH 主仓绑定了面向底层框架维护者的多包工作区门禁（包括逐文件 100% 覆盖率门槛 `test:coverage`、`doc-sync`、`hygiene` 及多项 `verify-*` 结构校验脚本）[1][4]。将其整体暴露给下游应用开发者，不仅增加本地构建与提交负担，还会通过内核版 `AGENTS.md` 中的海量维护规则干扰聚焦于业务开发的 Coding Agent [1]。
- **纯模板复制的传播问题（Propagation Problem）**：若采用包含内核源码的 Monorepo Template（直接拷贝整仓源码），上游安全补丁与核心缺陷修复将无法通过依赖升级自动传播至已创建的业务项目 [29]。

结合本仓库特征（`@deepseek-ai/dsh-<name>` 多包发布、强制 `dsh` profile 启动、`node --import tsx/esm` 纯 ESM 契约）[1] 以及社区对源码分发与包管理分发的实证权衡 [29][30]，四种候选分发形态的对比如下：

| 分发形态 | 上游 DSH 同步能力 | 二次开发自由度 | Coding Agent 辅助初始化体验 | 适用定位判断 |
| :--- | :--- | :--- | :--- | :--- |
| **1. Git Fork（直接 Fork 精简大仓）** | 极差；`pre-stable` API 演进导致高频 merge/rebase 冲突 [1][29] | 最高；可直接修改 `packages/core/` 与 `vendor/` 底层代码 [1] | 中等偏重；仓库体量与内核门禁规则易干扰业务开发 Agent [1][4] | 仅适合深度改造内核的框架维护方，不宜作为对外应用开发主入口 [1][29] |
| **2. Monorepo Template（含内核源码 vs 仅应用骨架）** | 含内核源码时较差（存在修复无法传播问题）；仅含应用骨架加 NPM 依赖时良好 [29] | 高；业务端掌握完整应用层源码，支持多端即时联调 [29][30] | 极佳；源码直接暴露于工作区，Agent 读写本地文件远高效于穿透 `node_modules` 黑盒 [29][31] | 适合作为用户业务大仓载体，但必须剥离 DSH 内核源码 [29][30] |
| **3. NPM SDK & Bundle（发布 `@deepseek-ai/dsh-*` 与 `bundle`）** | 最佳；通过版本号升级即可批量吸收上游补丁与更新 [29] | 中低；核心逻辑黑盒化，定制能力受限于已暴露的 Cordis 扩展点与配置项 [1][29] | 中等；若缺少版本化本地文档或 `SKILL.md`，Agent 易因 `pre-stable` API 变动产生幻觉 [1][13][14] | 极适合作为 Harness 核心运行时与官方插件市场的分发载体 [1][26] |
| **4. 非交互 CLI Scaffolding + 插件注册表** | 较好；CLI 生成轻量骨架并锁定核心 NPM 依赖版本，核心升级走包管理链路 [11][27][29] | 中高；业务插件、前端壳与 `cordis.yml` 归用户所有，底层由 DSH 包承载 [27][28][29] | 极佳；支持无提示词参数与机器可读输出，并自动注入 `AGENTS.md` 与技能包 [12][31][32] | **综合最优主入口**，融合 Mastra 与 Koishi 已验证的生态范式 [11][27] |

### 3.2 双轨分层所有权架构：平台拥有 vs 用户拥有

为兼顾“上游可同步”与“业务可深度二开”，框架对外分发应吸收 Koishi（`create-koishi` + `external/` 本地插件 + `koishi.yml` + 插件市场）[26][27][28]、Mastra（`create-mastra` + NPM 核心包）[11][12]、LangGraph（模板“克隆即拥有”代码所有权理念）[19] 与 shadcn/ui（源码所有权分发模式）[29] 的各自优势，建立清晰的**双轨分层所有权边界**：

#### 平台拥有层（Platform-Owned：NPM 核心包 + 插件市场链路）

平台维护方拥有裁剪并稳定化后的 Harness 运行底座与官方插件生态，全部以版本化 NPM 包形式对外交付，作为受控升级的单一通道 [1][29]：

- **核心运行时与能力包**：将裁剪后的 `@deepseek-ai/cordis`、`core`、`llm`、`session`、`api`、`typert`、`host`、`client`、`boot` 与基础 `bundle` 发布为版本化 NPM 包，下游项目通过常规依赖升级获取上游能力演进与缺陷修复 [1][29]。
- **声明式装配补丁（`dsh.bundle.patch`）**：官方与第三方插件通过包清单中的 `dsh.bundle.patch` 及配套 `cordis.patch.yml` 向 Profile 插件树注入或修补服务配置 [1][5]。配置加载遵循既定安全与解析约束：`cordis.yml` 仅允许在插件 `config` 与 `disabled` 字段中使用 `!!js`（禁止 `!js`），且裸插件名必须显式声明于解析清单的 `dependencies` 中 [1]。
- **单文件 `index.json` 插件市场链路**：复用仓库既有的三段式插件市场工具链——由 `apps/plugin-market-generator` 读取包含 npm 包名或 Git URL 的清单并生成标准化单文件 `index.json`（Format 1）[7]；由零运行时依赖的 `packages/util/plugin-market-index` 承担 Schema 校验、相对图标路径解析、SemVer 版本排序，并通过 `marketInstallTarget` 将索引条目映射为精确安装目标（npm 包映射为 `name@version`，Git 源映射为锁定提交哈希的 `git+https://...#<commit>` 并支持 `&path:/...` 子目录参数）[48]；最终由位于 `boot/` 层的 `packages/boot/plugin-manager` 负责运行时启用、禁用、`installBundle` 安装与卸载 [48][49]。

#### 用户拥有层（User-Owned：非交互 CLI 生成的轻量全栈 pnpm Monorepo 骨架）

下游开发者通过非交互 `create-*` CLI 脚手架生成一个轻量级 pnpm Monorepo 业务大仓，享有全部业务代码与产品界面的源码所有权，并在单一工作区内实现前后端与本地插件的即时联调 [11][12][27][30]：

- **本地业务插件目录**：对标 Koishi `koishijs/boilerplate` 中的 `external/` 目录与 `npm run setup <plugin>` 脚手架机制，在用户工作区内开辟独立本地插件区，用于编写领域业务 Service 与工具插件，同时允许直接从插件市场安装社区或官方 NPM 插件并挂载至同一插件树 [26][27][28]。
- **声明式 `cordis.yml` 与 Overlay 组合层**：用户仓库通过 `cordis.yml` 主配置与多环境/多形态 overlay 组合所需 Profile，决定启停哪些平台插件与本地业务插件，避免侵入底层启动逻辑 [1][5][27]。
- **shadcn 源码所有权模式前端壳与受控 NPM 协议边界**：前端界面壳（视图布局、业务卡片、主题与交互组件）采用类似 shadcn/ui 的源码所有权模式直接生成在用户工作区内，赋予业务团队与 Coding Agent 完全的局部改写自由度 [29][31]；但底层通信协议与类型图边界（`packages/api`、`packages/typert` 及 SDK 入口）严格锁定在平台拥有的版本化 NPM 包中，既避免前端定制被黑盒组件库卡死，又防止前后端 RPC 协议随本地魔改发生静默漂移 [1][6][29]。

### 3.3 维护方压低 DSH Pre-Stable 上游同步成本的工程机制

在双轨架构下，上游 DSH 的 `pre-stable` 演进波动由框架维护方在内部 Fork 仓库中先行消化，再以受控的 NPM 版本发布给下游用户 [1][4]。为避免 Fork 仓库自身陷入高昂的同步维护税，维护方需落地四项协同工程机制：

1. **严格遵守“插件优先、不改 `agent-loop`”原则**：DSH 明确规定新行为必须挂载在既定扩展点上（通过 `ctx.effect()` / `ctx.on()` 注册副作用并遵循 Service Definition / Service Provider / Consumer 能力接缝），非必要不修改 `packages/core/agent-loop` [1][2]。将框架自有定制能力外置为独立插件、overlay 与 `dsh.bundle.patch`，可将对上游核心包的源码 diff 压缩至最小 [1][2][5]。
2. **以 Wave 0 逻辑软屏蔽替代过早物理删包**：在业务边界尚未完全定型前，优先通过新建自有 Profile 与 `cordis.patch.yml` 的 `disabled: true` 逻辑关闭非必需插件，而非过早对上游包执行物理删除，从而避免在后续上游同步时触发大面积 `delete/modify` 冲突 [1][5][57]。
3. **`vendor/` 上游 SHA 清单与 `git rebase` + `git rerere` 冲突复用**：借鉴 DSH 自身管理 `vendor/` 源码副本的机制（维护包含上游提交 SHA 与本地补丁记录的清单，按固定流程同步并重放或退役本地修改）[1]，定期对上游执行 `git rebase` 并全局启用 `git rerere`（`rerere.enabled`），由 Git 自动记录并复用已解决的冲突块，显著降低重复变基的人工成本 [1][57]。
4. **快照回放与会话兼容性回归吸收**：每次同步上游后，在 Fork 仓内执行无需真实密钥的录制会话回放测试（`pnpm run test:snapshot`），并结合 `SESSION_FORMAT_VERSION`、SQLite 单调递增 `SCHEMA_VERSION` 及会话读取器兼容性审查消化破坏性变更，确认核心链路与投影输出稳定后再对外发布新版 NPM 包 [1][4]。

### 3.4 面向 Coding Agent 的“快速初始化三件套”

为使 Claude Code [41]、Cursor [45]、OpenAI Codex [42]、Google Antigravity [60] 与 DSH [1] 等主流 Coding Agent 能够在分钟级拉起并正确开发垂直 Agent 应用，同时缓解 DSH `pre-stable` API 演进引发的模型幻觉 [1][13][14]，脚手架与 NPM 核心包必须将以下“快速初始化三件套”作为一等交付物：

1. **符合 AAIF 规范的应用级 `AGENTS.md`（软链 `CLAUDE.md`）**
   CLI 在用户业务大仓根目录自动生成精简的应用开发版 `AGENTS.md`（并软链至 `CLAUDE.md` 以兼容不同工具入口），遵循 AAIF 与 `AGENTS.md` 开放规范 [1][31][37][58]。与 DSH 主仓面向内核维护者的长篇门禁文档不同，该文件聚焦应用开发上下文：清晰划分本地插件目录、前端壳与配置层的目录边界，列出定向构建与验证命令，并显式声明不可违背的运行时硬约束——所有受支持的 Node 应用仅通过 `dsh` profiles 启动（禁止包级 `bin` 或公开 SDK 的 `argv` 逃逸），且源码启动依赖 `node --import tsx/esm` 的纯 ESM 契约 [1][31][58]。
2. **随包 `agentskills.io` `SKILL.md` 与本地文档 MCP 服务**
   - **版本对齐的渐进式技能包**：借鉴 Mastra 将版本化 `SKILL.md` 与参考文档随包嵌入 `node_modules/dist/docs` 的做法 [13]，在发布的框架 NPM 包内随附与当前包版本严格一致的 `SKILL.md`（符合 `agentskills.io` 开放标准：YAML frontmatter + Markdown 工作流指令 + 可选 `scripts/`、`references/`、`assets/`），并在用户骨架的 `.agents/skills/` 中预置高频业务流程技能（如新增 Cordis 工具插件、定制前端展示卡片、编写 `cordis.yml` overlay）[1][13][32]。凭借标准的三阶段渐进式披露机制（Discovery → Activation → Execution），Claude Code、Cursor、Codex、Antigravity 与 DSH 可按需加载指令而不膨胀基础上下文 [32][41][42][45][60]。
   - **本地文档与 Schema MCP 服务**：配套提供类似 `@mastra/mcp-docs-server` 的本地文档/Schema MCP Server（并可按需在运行中应用暴露类似 `/api/mcp` 的调试端点），使 Coding Agent 在生成代码前能够实时检索当前安装版本的 API 契约与插件配置 Schema，避免依赖过时预训练记忆 [13][14][15][41][42][45]。
3. **全参数非交互 CLI 与机器可读自检闭环**
   参考 `create-mastra` 的非交互参数设计（如 `--llm`、`--components`、`--no-example`）[11][12]，框架脚手架与插件管理 CLI 必须全量支持无交互向导模式（`--yes` / `--non-interactive` 搭配显式参数）、`--dry-run` 预演、结构化 `--json` 输出与确定性退出码，彻底消除 Coding Agent 在终端 TUI 提示处阻塞的风险 [11][12][31]。在此基础上，配套提供机器可读的自检命令闭环——依次完成 `cordis.yml` 配置与依赖解析校验、基于 `packages/util/plugin-market-index` 的 Format 1 索引校验以及最小 Profile 启动烟雾测试，使 Coding Agent 能够在单轮执行内完成脚手架初始化与可用性验证 [1][48]。

---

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
- **workbuddy 适配边界**：调研阶段未检出 `workbuddy` 的公开官方插件规范文档，其专属清单壳包需待团队补充内部扩展协议后再接入同一构建打包流水线。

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

---

## 5. 关键架构权衡、待拍板事项与演进路线

将 DeepSeek Harness（DSH）改造为面向外部开发者与多端形态的应用级运行底座，本质上是在“复用意图完整的生产级 Harness”与“控制 Fork 长期维护税、交付清晰开发体验”之间持续做架构取舍 [1][2]。综合前述定位、裁剪、分发与多端集成方案，本节汇总最核心的四项架构张力与风险、待团队拍板的关键决策清单，以及分阶段的务实演进路线。

### 5.1 核心架构张力与风险汇总

1. **Pre-stable API 稳定性与企业级采用诉求的张力**
   DSH 当前公开 API 明确处于 pre-stable 阶段，契约变更要求同步更新所有消费方，且底层 Cordis 以固定上游 SHA 的源码副本形式 vendoring 于 `vendor/` 目录 [1]。与此同时，TypeScript 与 Python 两套 SDK 均投影核心循环，涉及 `agent-loop`、会话生命周期或 `SessionEventMap` 的改动均需同步维护双端预期输出 [1][54]。这一现状决定了框架短期最契合追求小时级交付完整产品的独立开发者（OPC）与 2–10 人 AI 原生小团队；而企业内部 AI 应用平台团队虽看重多应用共享能力、安全沙箱与私有插件市场，却普遍要求稳定的公共 API、严格语义化版本与平滑升级路径 [1][2]。在尚未建立版本化 NPM 吸收层与私有 Bundle/Registry 治理机制前，若直接面向重治理企业市场推广，或允许下游业务团队直接 Fork 整仓，将把上游高频契约演进直接传导为业务侧的合并冲突与升级摩擦 [1][4][30]。

2. **前端壳源码所有权与 NPM 协议层边界的权衡**
   在分层所有权分发架构下，面向用户的工作区骨架借鉴 shadcn/ui 的源码所有权模式，将前端壳、本地业务插件与声明式 `cordis.yml` 交由应用方直接持有，既保障了前端界面的自由二开与大仓内多端即时联调，也使 Coding Agent 可直接读写本地源码而非穿透 `node_modules` 黑盒 [29][30][31]。但源码复制天然伴随着“上游修复无法自动传播（Propagation Problem）”的维护代价 [29]。鉴于仓库中 `packages/host/` 与 `packages/client/` 在编译面上严格物理隔离（分别由 `tsconfig.host.json` 与 `tsconfig.client.json` 校验），且 Web 卡片要求由原始会话事件与持久化结果元数据派生，前端与底座的耦合边界必须严格收口在 `packages/api/`（Typert RPC Gateway）与协议/类型 NPM 包层面 [1][6]。对于 pre-stable 阶段因协议包演进引发的 Agent 幻觉风险，需通过随包版本化 `SKILL.md` 与本地文档 MCP 服务加以对冲 [13][14][32]。

3. **单体云未来水平扩展时的 IM 长连接会话粘性与幂等风险**
   短期单体云架构将 `vendor/im`、`packages/experimental/im` 与 `webhook` 归并为单一 `im-gateway`，并将入站事件按会话键路由至统一的持久化 `session`（基于 SQLite 且使用单调递增 `SCHEMA_VERSION`）以及 `schedule`/`goal` 后台调度能力 [1][8][9]。其中，飞书 WebSocket 长连接模式对单应用设有 50 个连接上限并由平台集群随机分发事件 [46]，钉钉 Stream 模式同样依赖出站长连接与心跳重连 [47]，而企业微信及公网多租户 SaaS 则依赖 HTTPS Webhook 回调（需独立处理验签与 AES-CBC 加解密）[46][47][59]。当单体云未来向多实例水平扩展演进时，进程内长连接在多副本间的随机事件投递、本地 SQLite 会话存储的多租户与跨节点路由映射，以及 `schedule`/`goal` 在重启恢复与多租户触发下的幂等性均会成为关键瓶颈 [1][46][47]。

4. **多端形态蔓延与未检出公开规范的 `workbuddy` 扩展协议风险**
   五类目标形态在产品性质上存在本质分层：单体云、Standalone Desktop 与 IM 数字同事属于完整宿主应用，外部编码 Agent 插件需遵循各宿主目录与清单规范，而 MCP、A2A 与 ACP 属于开放协议接口层 [1][6][9][33][38][40][41][42][45]。在核心 API 尚未稳定时追求“五端形态平权”并行推进，不仅会导致产品缺乏聚焦的默认主入口，还会成倍放大跨端回归与维护成本 [1]。此外，尽管主流编码 Agent 生态已围绕 `agentskills.io`（`SKILL.md`）、MCP、`AGENTS.md` 与声明式 `plugin.json` 收敛（覆盖 DSH、Claude Code、Cursor、OpenAI Codex 与 Antigravity）[7][32][33][41][42][45][58][60]，但针对目标清单中的 `workbuddy`，公开渠道未检出官方插件或扩展协议规范文档，存在适配契约未知的交付不确定性。

### 5.2 待团队拍板的关键决策清单

在启动大规模代码改造与物理裁剪前，需由核心团队就以下四项关键决策形成明确结论：

| 序号 | 决策议题 | 可选路径与核心权衡 | 下游架构影响 |
| :--- | :--- | :--- | :--- |
| **D1** | **首选 1–2 个旗舰里程碑形态** | 在“单体云 Web + IM 数字同事”与“Standalone Desktop 本地应用”中选定首批旗舰宿主形态，其余形态降级为共享内核之上的薄导出面 [1][2][6][9]。 | 决定多租户 Gateway 改造、小程序分块流适配器与 `im-gateway` 的投入排期，并为 Wave 2 裁剪提供明确的业务牵引 [1][8][43][63]。 |
| **D2** | **Wave 0 / Wave 1 裁剪与双 SDK 取舍节奏** | 确认在修改业务代码前先沉淀“仓库全景分层地图 + `--dump-config` 运行期插件树基线 + Wave 0/1/2 检查清单” [2][3][8][63]；明确是否物理移除 `python/sdk-runtime` 及是否保留 `packages/sdk/` [1][4][54]。 | 决定首月是否避开 `dsh-base` 依赖链与 `native/system` 测试断裂风险 [4][53][62]，以及后续是否背负 `SessionEventMap` 双语 SDK 同步回归成本 [1][54]。 |
| **D3** | **`packages/client/`（80 包）的前端复用深度** | 路径 A：深度复用现有 `packages/client/` 视图组件并随业务渐进瘦身；路径 B：仅将 `packages/api/` + `packages/typert/` 作为稳定协议底座，面向下游用户提供基于 shadcn 源码所有权模式的轻量独立前端壳 [1][6][29][61]。 | 决定 419 个工作区包中体量最大分组（80 包）的维护边界、前端二开自由度以及跨编译面门禁的改造成本 [1][61]。 |
| **D4** | **`workbuddy` 规范来源与底层待核查项收口** | 明确 `workbuddy` 适配优先级与内部规范提供方，并安排代码核查确认 `host`/`api`/`client` 现有传输协议、`session`/`workspace` 多租户映射、`packages/acp` 与 Zed ACP 对齐度以及 `schedule`/`goal` 持久化调度机制 [1][40]。 | 消除单体云多租户改造、IDE 协议复用与多平台插件壳打包中的黑盒假设 [1][40]。 |

### 5.3 分阶段务实演进路线图

结合团队当前对 419 包大型 Fork 仓库的认知现状，演进应遵循“先逻辑隔离、再孤岛清理、后业务牵引剥离与生态外溢”的三阶段节奏 [1][4][61]：

- **阶段一：Wave 0 摸底、逻辑隔离与认知降噪（零删源码）**
  对照 `packages/README.md`、`pnpm-workspace.yaml` 与 `scripts/product-package-policy.ts` 梳理依赖拓扑全景，区分“仓内存在”与 `optional` 默认不加载模块 [3][61][63]。新建自有 Profile 与 `cordis.patch.yml`，以 `disabled: true` 逻辑屏蔽 DeepSeek 专属与非必需插件，跑通最小自有链路，并执行 `dsh --profile <name> --dump-config` 固化运行期真实插件树基线 [2][5][8][63]。同步落地面向日常开发的缩容手段：以 `pnpm --filter` 按变更子图执行构建与单测，并在自有目录维护精简版业务 `AGENTS.md` 划分“常改区 / 只读上游区 / 禁碰区”，在零删源码的前提下压低认知负担并保留上游对照能力 [1][3][4][58][61]。

- **阶段二：Wave 1 零耦合孤岛清理与旗舰形态端到端闭环**
  仅物理清理与核心运行链路零耦合的外围目录（`apps/desktop-publisher`、`website`、`benchmarks` 以及拍板弃用的 `python/sdk-runtime`），同步更新 `scripts/product-package-policy.ts` 与相关 `verify-*` 门禁，严格禁删 `dsh-base` 直接依赖链及承载 Landlock 启动器与默认测试构建的 `native/system` [1][4][51][53][61][62][63]。围绕已拍板的 1–2 个旗舰形态落地首版闭环：若聚焦单体云与 IM，在 `packages/api` 与 `packages/host/webserver` 边界补齐统一鉴权与租户上下文注入、租户隔离存储路由以及受限沙箱/纯 API 工具替代本机 `shell`/`fs` 三项硬约束 [1][6]，接入微信小程序 `wx.request({ enableChunked: true })` + `onChunkReceived` 分块流适配 [43][44]，并将 `vendor/im`、`experimental/im` 与 `webhook` 收口为统一 `im-gateway`（与纯出站 `packages/connector/` 彻底解耦）[8][9][10][46][47][59]；若聚焦桌面端，则复用同一内核与 Web 资源封装 Electron Node-mode Host 与独立 `$DSH_HOME/profiles/desktop` [2]。

- **阶段三：Wave 2 自建底座剥离、分层分发与多协议生态外溢**
  待自有基础 Bundle 稳定替代 `dsh-base` 并彻底解除直接依赖后，分批物理剥离 DeepSeek 账号/认证/日志扩展、OTel 遥测、未启用的 `optional` 分组，并对 `packages/experimental/`（79 包）完成“转正（`im`/`webhook`/`plugin-market-bundle`补齐接缝与测试）— 外移（`cua-mcp`/`hooks-*` 迁至插件市场）— 清理（无消费方包移出工作区）”三档治理 [1][5][8][9][49][50][52][62][63]。对外建立分层所有权分发链路：平台侧发布版本化核心 NPM 包、`dsh.bundle.patch` 与单文件 `index.json` 插件市场 [1][5][7][48][49]；用户侧交付全参数非交互 CLI 生成轻量 pnpm Monorepo 骨架，内置 AAIF `AGENTS.md`、随包 `agentskills.io` `SKILL.md`、本地文档 MCP 服务与机器可读自检闭环 [11][12][13][14][31][32][37][48][58]。最后，围绕“领域 Service + `SKILL.md`”单一业务资产扩展薄导出面：按需暴露 MCP（`stdio` 与无状态 `Streamable HTTP`）、A2A（`/.well-known/agent-card.json` + Task 状态机 + Artifacts）及 ACP 协议 [1][33][34][35][38][39][40]，自动生成多平台编码 Agent 插件清单 [7][41][42][45][48][49][60]，并基于“插件优先、不改 `agent-loop`”、`git rebase` + `git rerere` 与 `test:snapshot` 建立常态化上游 DSH 同步机制 [1][2][4][57]。

---

## References

- [1] liem-opc-harness AGENTS.md — file:///Users/liemchen/CODE/liem-opc-harness/AGENTS.md
- [2] DeepSeek Harness Architecture (docs/architecture.md) — file:///Users/liemchen/CODE/liem-opc-harness/docs/architecture.md
- [3] Packages Workspace Map (packages/README.md) — file:///Users/liemchen/CODE/liem-opc-harness/packages/README.md
- [4] Root package.json Workspaces and Gates — file:///Users/liemchen/CODE/liem-opc-harness/package.json
- [5] dsh-base Bundle Patch (packages/bundle/base/cordis.patch.yml) — file:///Users/liemchen/CODE/liem-opc-harness/packages/bundle/base/cordis.patch.yml
- [6] Remote API Layers (packages/api/README.md) — file:///Users/liemchen/CODE/liem-opc-harness/packages/api/README.md
- [7] Plugin Market Index Generator (apps/plugin-market-generator/README.md) — file:///Users/liemchen/CODE/liem-opc-harness/apps/plugin-market-generator/README.md
- [8] Experimental Packages Map (packages/experimental/README.md) — file:///Users/liemchen/CODE/liem-opc-harness/packages/experimental/README.md
- [9] Vendored IM Adapters (vendor/im/README.md) — file:///Users/liemchen/CODE/liem-opc-harness/vendor/im/README.md
- [10] Connector Plugins Catalog (packages/connector/) — file:///Users/liemchen/CODE/liem-opc-harness/packages/connector
- [11] Mastra Documentation - Getting Started and create-mastra CLI — https://mastra.ai/docs/getting-started/installation
- [12] Mastra Documentation - CLI Non-Interactive Flags — https://mastra.ai/docs/getting-started/project-structure
- [13] Mastra Documentation - Embedded Package Docs and SKILL.md — https://mastra.ai/docs/getting-started/mcp-docs-server
- [14] Mastra Documentation - @mastra/mcp-docs-server — https://www.npmjs.com/package/@mastra/mcp-docs-server
- [15] Mastra Documentation - Built-in MCP Server Endpoint — https://mastra.ai/docs/tools-mcp/mcp-overview
- [16] LangChain Documentation - LangGraph Overview — https://docs.langchain.com/oss/python/langgraph/overview
- [17] LangChain Documentation - LangGraph CLI and Deployment — https://docs.langchain.com/langsmith/cli
- [18] LangChain Documentation - LangGraph CLI Commands — https://docs.langchain.com/langsmith/application-structure
- [19] LangChain Documentation - LangGraph Templates Code Ownership — https://docs.langchain.com/langsmith/templates
- [20] Vercel Documentation - AI SDK Overview and Ecosystem — https://ai-sdk.dev/docs/introduction
- [21] Vercel AI SDK Documentation - Templates and Starters — https://vercel.com/templates/ai
- [22] Vercel AI SDK Documentation - AI Gateway and Deployment — https://vercel.com/docs/ai-gateway
- [23] OpenAI Agents SDK Official Docs - Design Philosophy — https://openai.github.io/openai-agents-python/
- [24] OpenAI Agents SDK GitHub Repository — https://github.com/openai/openai-agents-python
- [25] OpenAI Official Documentation - Agents SDK Multi-Language Support — https://openai.github.io/openai-agents-js/
- [26] Koishi Official Documentation - Ecosystem and Plugin Market — https://koishi.chat/en/
- [27] Koishi Official Documentation - Boilerplate, koishi.yml and Local Plugin Setup — https://koishi.chat/en/manual/starter/boilerplate.html
- [28] Koishi Boilerplate GitHub Repository — https://github.com/koishijs/boilerplate
- [29] shadcn/ui Official Documentation - Monorepo and Code Distribution — https://ui.shadcn.com/docs/monorepo
- [30] OpenStatus Engineering - Monorepo Shared Workspace Trade-offs — https://www.openstatus.dev/blog
- [31] Red Hat - AGENTS.md Standard for Coding Agents — https://developers.redhat.com
- [32] Agent Skills Open Standard Specification (agentskills.io) — https://agentskills.io/specification
- [33] Model Context Protocol Specification - Transports — https://modelcontextprotocol.io/specification
- [34] Model Context Protocol Streamable HTTP Specification — https://modelcontextprotocol.io/specification/2025-03-26/basic/transports
- [35] Model Context Protocol stdio Transport Rules — https://modelcontextprotocol.io/docs/concepts/transports
- [36] Linux Foundation - Agent2Agent (A2A) Protocol Announcement — https://www.linuxfoundation.org
- [37] Agentic AI Foundation (AAIF) - A2A and Open Agent Standards — https://aaif.io
- [38] A2A Protocol Specification - Architecture and Layering — https://a2a-protocol.org
- [39] A2A Protocol Specification - Security, Agent Card and Task Lifecycle — https://a2a-protocol.org/latest/specification/
- [40] Agent Client Protocol (ACP) Specification — https://agentclientprotocol.com
- [41] Claude Code Plugins and Marketplace Documentation — https://code.claude.com
- [42] OpenAI Codex CLI, Skills, MCP and Plugins Documentation — https://developers.openai.com
- [43] 微信小程序官方文档 - wx.request enableChunked 与 RequestTask.onChunkReceived — https://developers.weixin.qq.com/miniprogram/dev/api/network/request/RequestTask.onChunkReceived.html
- [44] 微信小程序官方文档 - RequestTask.offChunkReceived — https://developers.weixin.qq.com/miniprogram/dev/api/network/request/RequestTask.offChunkReceived.html
- [45] Cursor Plugins, Rules and Marketplace Documentation — https://cursor.com
- [46] 飞书开放平台官方文档 - 使用长连接接收事件与回调 — https://open.feishu.cn/document/server-docs/event-subscription-guide/receive-event-via-websocket
- [47] 钉钉开放平台官方文档 - Stream 模式协议接入说明 — https://open.dingtalk.com/document/org/stream-mode-protocol-access-description
- [48] DSH Plugin Market Index Validator (packages/util/plugin-market-index) — file:///Users/liemchen/CODE/liem-opc-harness/packages/util/plugin-market-index/README.md
- [49] DSH Plugin Manager (packages/boot/plugin-manager) — file:///Users/liemchen/CODE/liem-opc-harness/packages/boot/plugin-manager/README.md
- [50] DSH Account Package (packages/account) — file:///Users/liemchen/CODE/liem-opc-harness/packages/account
- [51] DSH Desktop Publisher (apps/desktop-publisher) — file:///Users/liemchen/CODE/liem-opc-harness/apps/desktop-publisher
- [52] DSH Telemetry Package (packages/telemetry) — file:///Users/liemchen/CODE/liem-opc-harness/packages/telemetry
- [53] DSH Native System Addon (native/README.md) — file:///Users/liemchen/CODE/liem-opc-harness/native/README.md
- [54] PyPI deepseek-harness-sdk — https://pypi.org/project/deepseek-harness-sdk/
- [55] Anthropic Engineering - Effective harnesses for long-running agents — https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents
- [56] LangChain Documentation - Deep Agents and Agent Harness Taxonomy — https://docs.langchain.com
- [57] Git SCM Official Documentation - git-rerere — https://git-scm.com/docs/git-rerere
- [58] AGENTS.md Official Specification — https://agents.md/
- [59] 企业微信开发者中心 - 接收消息与事件回调及加解密方案 — https://developer.work.weixin.qq.com/
- [60] Google Antigravity - Plugins, Skills and MCP — https://antigravity.google
- [61] pnpm-workspace.yaml and packages/*/* inventory — file:///Users/liemchen/CODE/liem-opc-harness/pnpm-workspace.yaml
- [62] dsh-base Package Dependencies — file:///Users/liemchen/CODE/liem-opc-harness/packages/bundle/base/package.json
- [63] Product Package Policy (optional package registry) — file:///Users/liemchen/CODE/liem-opc-harness/scripts/product-package-policy.ts
