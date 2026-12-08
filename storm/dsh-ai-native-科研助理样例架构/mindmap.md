# Mind Map: 基于 DSH 基建开发 AI Native 科研助理的样例架构设计模式

## 1. AI Native 垂直应用范式与跨行业复用
- 2025-2026 垂直 AI Native 应用演进为“定时/事件主动触发 + 后台结构化工作流 + HITL 收件箱 + 多入口伴随”分层架构 [12][13][14][15][16]
- 开放协议栈形成正交分层：MCP（Agent↔工具/数据）+ A2A（Agent↔Agent 不透明协作）+ AG-UI（后端↔前端双向事件流）+ A2UI 1.0（声明式原生 UI 载荷）[1][4][6][8][10]
- **跨行业复用与领域边界**：定时/可恢复工作流、数据契约/WAP、A2UI 确定性数据注入、HITL 收件箱与多端协议跨行业通用 [1][6][8][12][13][30][37][38][45]；量化金融需点时隔离防前视偏差（>15pp alpha 衰减）、确定性 CPU 评估器+哈希链审计与 FINRA Rule 3110 留痕 [73][74][75]；考试培训需苏格拉底脚手架启发与跨轮次知识追踪（KT）[76][77]

## 2. DSH 底座精简、封装与 Agent-First 分发（对比 ui-sdk.dev）
- Vercel ui-sdk.dev 采用“行为原语（@ui-sdk/core）+ 框架薄适配器 + 随包 Agent Skill + 运行时 Agent Bridge（snapshot/query/act & WebMCP）”分发范式 [17][18][19][22]
- SkillsBench 实证显示 2-3 个聚焦型 Skill 提升通过率 +18.6 点，巨型文档反降 -2.9 点；公共 Skill 存在 36% 提示注入风险，底座 Skill 须官方签发并走 CI 门禁 [29]
- **分发双轨边界**：会话/沙箱内核、行为原语、OAuth 防透传鉴权与 fail-closed 护栏保持受控依赖包；领域工作流、A2UI 视图与 IM 卡片适配交 Coding Agent 借 Skill 生成 [17][22][26][29][48][50][51][54][55][56][61][63]

## 3. 整体架构与变体切面（Standalone vs 端+云分离）
- **切面 A：Agent Runtime（DSH 内核侧）**
  - **完全同构内核**：`dsh --profile` 有序 Bundle/Patch 装配、`ctx.agents`/`ctx.agentLoop`、`ctx.systemPrompt`、`ctx.tools`、`ctx.llm`、`ctx.sessionData`/`ctx.sessionProjections`、自动压缩、`dsh-mcp-manager`/`mcp-resources` 与 `dsh plugin` [78][79][82]
  - **Seam 与传输替换（Standalone → 端+云）**：
    - `SessionPersistence`：本地 JSONL [78][79] → 外置多租户 Postgres [54][64][72][78]
    - `ctx.fs`/`ctx.subprocess`/`ctx.sandbox`：本机 FS/PTY（仅限隔离目录）[78][79] → 远程容器/Cattle 池或 K8s Native Sidecar [54][71][78]
    - 凭据：本地 DSH Home + Desktop OAuth [78][82] → 禁 Token Passthrough 的 Vault Proxy [54][55][56][82]
    - 调度与传输：进程内 `ctx.schedule` + Electron IPC/stdio JSON-RPC [78][82] → 外置 Temporal 经 `ctx.webhookRuntime` 触发 + Streamable HTTP/SSE/A2A [38][67][69][78][82]
  - **0→1 需新写 4 个薄适配器**：`PostgresSessionPersistence`、`RemoteSandboxProvider`、`ControlPlaneBridge`（接管 approval/user-question 与 `session/event`→AG-UI/A2A）、`TenantGuardPlugin`（`agent/pre-step`/`tools/pre-execute`）[6][8][54][63][72][78][82]
- **切面 B：业务层面 5 大子模块（Standalone → 端+云）**
  - ① **身份与租户（IAM）**：本地单用户会话 [79] → OAuth 2.1/RBAC + PostgreSQL RLS + 凭据代理 [54][55][60][83]
  - ② **契约与存储**：ODCS v3 + dlt `freeze`/`discard_row` + WAP；SQLite WAL + DuckDB [43][84] → PostgreSQL + Iceberg 分支表 [30][31][35][37][72]
  - ③ **在线 DAG 摄取与调度**：进程内定时器 + 本地 dlt [43][82] → Temporal 混合 DSL 编排 + Windmill/n8n [38][39][41][42][43]
  - ④ **领域核心（文献/PDF-HTML 阅读/批注/画像）**：以 MCP Tools/Resources 暴露阅读锚点、批注与演化画像，单机与云端逻辑同构 [10][58][62][77]
  - ⑤ **多端投影与入口网关**：本地 Web [78] → AG-UI + A2UI 1.0（`supportedCatalogIds`）+ 微信小程序 WXML 批更新 + IM 卡片（40KB/50-block 降级深链）+ A2A [1][4][8][48][50][51][52][53][80][81]

## 4. 0→1 模块构建与 4 条核心端到端交互链路
- **① 自定义 DAG 导入**：网关鉴权 → 调度域执行用户 DSL DAG（dlt 校验 + WAP 落库）→ 领域核心建索引并通知 Runtime [13][35][37][41]
- **② 定时推荐**：调度域触发 → 经 `ControlPlaneBridge` 唤醒 Runtime → 经 `dsh-mcp-manager` 读画像与新文献 → 写 Agent Inbox 并按端能力投影推送 [12][14][80][82]
- **③ 划词提问 + A2UI 精读**：阅读器携锚点与 `supportedCatalogIds` 经 AG-UI 请求 → `TenantGuardPlugin` 校验后 Runtime 调领域 MCP → 流式返回 A2UI 组件并经 `callRendererFunction` 回写批注 [1][2][6][63][80]
- **④ 外部 Code Agent 经 A2A**：发现 Agent Card → 网关传输层鉴权并映射 `contextId` → 委派 Runtime 在沙箱/MCP 执行 → 经 SSE/Webhook 返回结果 [8][54][68][69][70]
- **增量模块四步 SOP**：① ODCS v3 契约与预检策略 → ② 幂等租户隔离 Streamable HTTP MCP 工具 → ③ 聚焦单一职责 Skill + JSON Pointer A2UI 视图 → ④ CI 门禁（契约预检 + 跨租户鉴权测试 + 无密钥回放快照 + Skill 安全评测）[29][31][32][33][35][45][55][58][67]
