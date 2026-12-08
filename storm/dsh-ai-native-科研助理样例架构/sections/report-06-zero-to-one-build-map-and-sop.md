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
3. **聚焦 Skill 与确定性 A2UI 视图**：编写单一职责的官方签发 Skill——SkillsBench 实证表明，2–3 个聚焦型 Skill 可使任务通过率提升 18.6 个百分点，而巨型综合文档反降 2.9 个百分点，且须隔离公共生态中 36% 的提示注入风险 [29]；视图层通过 A2UI 1.0 JSON Pointer 将业务真源数据确定性绑定至静态 Catalog 组件，避免模型直接生成业务数值 [45][80]。
4. **CI 四重门禁**：在持续集成中依次强制执行 ODCS/dbt 契约与 DDL 预检 [32][33]、MCP 跨租户越权与 OAuth 鉴权测试 [55][58]、无密钥会话回放快照验证，以及官方 Skill 提示注入安全评测 [29]。

将该样例架构向其他垂直行业迁移时，定时与可恢复工作流、ODCS/WAP 数据平面、A2UI 确定性注入、Agent Inbox 及多端协议网关可直接复用 [1][6][8][12][13][30][37][38][45]，但须按领域硬边界完成以下核查与替换：

- **量化金融核查项**：替换领域核心与 ODCS 模型，强制实施点时（point-in-time）数据隔离以防前视偏差（缺乏隔离时标准 LLM 的 alpha 衰减可超过 15 个百分点）[75]；将模型限定于声明式假设生成，由确定性 CPU 代码执行回测并写入哈希链审计账本（附非执行戳）[74]；同时满足 FINRA Rule 3110 对提示词、输出、模型版本留痕及人工复核的监管要求 [73]。
- **考试培训核查项**：替换领域核心与教学 Skill，将直接输出答案的交互模式反转为苏格拉底式脚手架启发并保留导师监督闭环 [76]；在业务真源中引入跨轮次知识追踪（Knowledge Tracing）状态库，持续建模学习者掌握度演化而非执行无状态问答 [77]。
