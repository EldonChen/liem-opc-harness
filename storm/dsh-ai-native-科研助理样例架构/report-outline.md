# Report Outline: 基于 DSH 基建开发 AI Native 科研助理的样例架构设计模式

## 1. AI Native 垂直应用范式与跨行业复用边界 (`sections/report-01-paradigm-and-cross-domain.md`)
- 2025-2026 垂直 AI Native 应用从纯对话转向“定时/事件主动 + 后台结构化工作流 + HITL 收件箱 + 多入口伴随”的分层演进趋势 [12][13][14][15][16]
- 开放协议栈的正交分层与渐进引入策略：MCP（含 MCP Apps）、A2A、AG-UI、A2UI 1.0 的职责与边界 [1][2][3][4][5][6][7][8][9][10][11]
- 科研助理骨架向**量化金融分析**与**考试培训**迁移的通用抽象层与领域硬边界：点时隔离防前视偏差（>15pp alpha 衰减）、确定性 CPU 评估+哈希链账本、FINRA Rule 3110 监管留痕 [73][74][75]；苏格拉底脚手架启发、导师监督与跨轮次知识追踪（KT）[76][77]

## 2. DSH 底座精简、封装与 Agent-First 分发模式 (`sections/report-02-dsh-pruning-and-agent-first-distribution.md`)
- 业务系统与 Agent Runtime 的工程边界共识：独立业务系统/资源面 + 协议桥接（MCP/A2A）优于业务全量 Cordis 插件化；Anthropic Session/Harness/Sandbox 三层解耦与 OpenAI SDK 可见性≠授权原则 [54][57][58][62]
- DSH 底座精简封装策略：参照 `dsh-sdk-minimal` 构造不继承 `dsh-base` 的独立无头 Bundle，保留 `core/*`、`llm`、`sdk-app`、压缩与 `mcp-*`，裁掉 Web/Desktop/本地 settings/HMR/无保护本地 shell，保留 `dsh --profile`+`--patch` 与 `dsh plugin` 复用生态 [78][79][82]
- 借鉴 Vercel `ui-sdk.dev`（行为原语 + 框架薄适配器 + 随包 Skill + `createAgent`/WebMCP）与 `shadcn/cli v4` 的双轨分发边界：受控依赖包（内核/原语/OAuth/fail-closed 护栏）vs Coding Agent 借聚焦 Skill 生成（领域工作流/A2UI 视图/IM 卡片适配），附社区成熟度审慎评估与 SkillsBench/Snyk ToxicSkills 安全门禁 [17][18][19][22][23][24][25][26][27][29][63]

## 3. 统一分层架构模型与部署变体：Standalone vs 端+云分离 (`sections/report-03-layered-architecture-and-deployment-variants.md`)
- 统一六层逻辑架构模型（多端触点与投影层 → 协议网关与语义层 → 业务控制面与编排层 → DSH 无头内核层 → 契约工具与沙箱层 → 契约与多租户真源层）的职责边界与数据/控制流 [1][4][6][8][30][54][78]
- 两大物理部署变体全景对比：**变体 A（Standalone 单机/本地优先）** vs **变体 B（端+云分离多租户/多端）**，分切面（Agent Runtime 切面 + 业务 5 大子模块切面）明确哪些 100% 同构、哪些通过 Seam/实现替换演进 [37][38][43][54][71][72][78][79][82][83][84]
- 单机到云端的平滑演进路径与避免双写逻辑分叉的架构原则 [30][35][37][72][84]

## 4. Agent Runtime 切面深潜：DSH Seam 替换与非 TS 跨语言集成 (`sections/report-04-agent-runtime-slice-and-cross-lang.md`)
- DSH 同构内核与 4 组 Capability Seams 替换细节：`SessionPersistence`（本地 JSONL → 多租户 Postgres）、执行域 `ctx.fs`/`ctx.subprocess`/`ctx.sandbox`（本地隔离目录 → 远程沙箱/Cattle 池）、凭据（本地 DSH Home → Vault Proxy 禁 Token Passthrough）、调度与传输（`ctx.schedule`+stdio → Temporal+`ctx.webhookRuntime`+Streamable HTTP/A2A）[38][54][55][56][61][67][69][71][72][78][79][82]
- 从 0 到 1 必须新写的 4 个薄适配器：`PostgresSessionPersistence`、`RemoteSandboxProvider`、`ControlPlaneBridge`、`TenantGuardPlugin` [6][8][54][63][72][78][82]
- 非 TS 主后端（Python/Go/Java）集成 Node/TS `dsh-app-kernel` 的工程模式：stdio JSON-RPC（stdout 纯度与 stdin-EOF 优雅退出）、Kubernetes Native Sidecar（v1.33 稳定、逆序关停与资源配额）、无状态 Streamable HTTP MCP（2026-07-28 修订版、Origin/OAuth 2.1 受众校验）与 A2A 异步委托，以及副本崩溃后的外置检查点恢复 [8][54][55][58][62][63][64][65][66][67][69][70][71][72][79]

## 5. 业务子模块切面深潜：契约中心化数据平面、在线 DAG 与多端投影 (`sections/report-05-business-slice-contract-dag-and-multisurface.md`)
- 业务 5 大子模块（IAM、契约与存储、在线 DAG 摄取与调度、领域核心、多端投影与入口网关）的职责边界与单机/云端实现差异 [10][30][37][38][43][55][58][60][72][83][84]
- 四层契约化数据与摄取平面：ODCS v3 / dbt 契约与版本迁移窗口 → Temporal 混合 DSL 解释器 / Windmill / n8n 在线 DAG → 固定 MCP 写入工具 + dlt `freeze`/`discard_row` 预检 + Write-Audit-Publish（WAP）隔离发布 → 多租户业务真源（含 PostgreSQL RLS）[30][31][32][33][34][35][36][37][38][39][40][41][42][43][83]
- 统一语义视图与多端渲染投影：A2UI 1.0（JSON Pointer 确定性数据注入、`supportedCatalogIds` 白名单协商、双向 RPC）在 Web/Flutter/RN、微信小程序（静态 WXML 模板限制、双线程 `setData` 节流与 `glass-easel` 批处理）与 IM 机器人（Slack 50-block、Teams 40 KB、飞书 JSON 2.0 降级深链）的适配策略，以及传统 PDF/HTML 阅读与批注页面的混合交互挂载 [1][2][3][11][18][19][44][45][46][47][48][49][50][51][52][53][80][81]

## 6. 从 0 到 1 模块构建蓝图、核心交互链路与增量研发 SOP (`sections/report-06-zero-to-one-build-map-and-sop.md`)
- 从 0 到 1 的分阶段模块构建顺序（底座复用清单 vs 新建模块清单）[4][30][37][39][58][78][79][80][82]
- 4 条核心端到端模块交互链路详述：① 用户自定义在线 DAG 数据导入、② 定时主动推荐与 Agent Inbox 推送、③ 阅读器划词提问 + A2UI 批量精读与批注回写、④ 外部 Code Agent 经 A2A 委托复现方案 [1][2][6][8][12][13][14][35][37][41][54][63][68][69][70][80][82]
- 新增业务功能模块的标准四步研发 SOP（契约 → 幂等租户隔离 MCP → 聚焦 Skill + JSON Pointer A2UI 视图 → CI 四重门禁）与跨垂直域（量化/考培）复用检查清单 [29][31][32][33][34][35][45][55][58][67][74][75][76][77]
