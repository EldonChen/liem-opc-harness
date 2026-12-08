# AI Native 科研助理样例架构定稿蓝图（四层架构 · Core/Service 切分 · Monorepo）

本文档承接圆桌主报告 [`report.md`](report.md)，沉淀圆桌后续深度收敛与架构审查的全部工程定稿结论，涵盖：**极简四层技术架构与 6 项审查修正**、**Core（务实 5 件套）与 Service（科研领域层）的深度切分**，以及 **Monorepo 目录结构、配置开关与 CI 依赖红线**。

交互式可视化画布归档于 [`diagrams/`](diagrams/)：
- 全局四层架构画布（正交规整版）：[`diagrams/dsh-architecture-canvas.html`](diagrams/dsh-architecture-canvas.html)
- Core（务实 5 件套）vs Service 深度画布：[`diagrams/core-service-architecture-canvas.html`](diagrams/core-service-architecture-canvas.html)

---

## 1. 极简四层技术架构（审查修正定稿）

在“**端 + 云端业务单体（Modular Monolith）+ 云端独立无头 DSH Agent Runtime**”的默认部署假设下，系统收敛为四层正交结构：

```text
4. 应用层            │ Web UI · Mobile App · 微信小程序 · IM Bot · 外部 Code Agent / Claw 插件
                     │                           ▼ (HTTPS / SSE-WS / Webhook / A2A)
3. 接入网关与触发层   │ BFF 网关 · AG-UI/A2UI 网关 · IM 网关 · A2A/对外 MCP 入口 · 定时/DAG 触发器 (Temporal)
                     │                           ▼ (单向进入业务 Service，统一鉴权与路由)
2. 核心并行层        │ ┌─────────────────────────────┐  ① 下行执行 (Core agent-task-coord -> Runtime) ┌────────────────────────────┐
                     │ │          业务系统           │ ─────────────────────────────────────────────▶ │       Agent Runtime        │
                     │ │ • Service (科研领域 + 薄MCP) │ ◀───────────────────────────────────────────── │ (裁剪自 DSH，无头同构内核)  │
                     │ │ • Core (务实 5 件套底座)    │  ② 上行事件回流 (Core) & ③ 受控 MCP (Service)   │ • 对内: 执行/注册/回流接口  │
                     │ │ • 业务底层 (DAL 连接抽象)   │                                                │ • 内部: Loop/Tools/MCP Cli │
                     │ └─────────────────────────────┘                                                │ • Seam: Session/Sandbox    │
                     │              ▼                                                                 └────────────────────────────┘
1. 运行态外部系统    │ [业务依赖] EventBus(Redis/MQ) · DB(PG RLS) · S3/OSS · 外部源    [Runtime 依赖] Session Store(独立Role) · Sandbox · LLM GW · Vault->第三方MCP
                     │                                                                 [构建态 CI/CD] DSH 插件市场 -> CI 门禁 -> 不可变镜像（运行时断网禁 HMR）
```

### 架构审查锁定的 6 项硬修正

1. **砍掉 `Runtime → AG-UI 网关` 直连**：Runtime 产生的所有上行事件（流式 token、A2UI 载荷、审批请求、A2A 进度）统一先回流业务侧，完成 A2UI 确定性数据注入（JSON Pointer）、HITL Inbox 落库与脱敏后，再写入 **EventBus（Redis Streams / MQ）**，由多副本网关（AG-UI / IM / A2A）统一订阅扇出，避免绕过业务层及多副本断联。
2. **定时 / DAG 触发器升至第 3 层**：Temporal 持久调度器与 DAG 完成事件触发器与外部网关平级，**自上而下**进入业务 Service 层，彻底消除“Core 反向回调 Service”的层级倒置。
3. **第三方 MCP 强制经 Vault Proxy 外发**：Agent Runtime 调用外部第三方 MCP Servers 必须经过 Vault Egress Proxy 代换凭据，严禁向 Runtime 进程注入明文第三方 OAuth Token（禁止 Token Passthrough）。
4. **DSH 插件市场隔离至构建态 CI/CD 轨道**：生产云端禁用运行态 HMR 与动态插件安装；`dsh plugin` 仅在 CI/CD 构建阶段拉取、锁版本并通过安全门禁后打入不可变镜像，与运行态第三方 MCP 彻底分离。
5. **Session Store 最小权限 DB Role 隔离**：即使物理上复用同一套 PostgreSQL 实例，Runtime 的 `PostgresSessionPersistence` 必须使用独立的最小权限 DB 账号，仅授权读写 `dsh_sessions` Schema，对业务主表零权限，防止 Runtime 或插件漏洞旁路业务 RBAC。
6. **补齐多端常规入口**：Mobile App 与微信小程序的非 AI 常规业务（登录、书架、批注 CRUD）同样经由 **BFF 网关**，不与 AG-UI 流混杂。

---

## 2. Core（务实 5 件套）与 Service（科研领域层）深度切分

### 2.1 黄金切分原则

- **Core 层**：完全**业务无关**，不感知“论文”“批注”“量化标的”或“题库”等任何行业概念，只提供通用平台机制，跨行业（科研助理 → 量化金融 / 考试培训）**100% 零改动复用**。
- **Service 层**：按业务模块水平拆分，把行业概念装配到 Core 引擎上；对外承接网关与定时触发，对内经薄声明式 **`Business2DSHPlugin`** 暴露受控 MCP 工具，**单向向下**调用 Core。

### 2.2 针对项目边界对 Core 的务实收敛（2 处减重 + 2 处补齐）

| 修正后的 Core 模块 | 核心职责（100% 业务无关） | 关键接口契约示意 | 收敛理由 |
| :--- | :--- | :--- | :--- |
| **1. `authz-audit`** | RBAC 策略求值、PG RLS 会话注入、OAuth 2.1/Vault 令牌校验与操作审计留痕 | `evaluatePolicy(subject, action, owner)`<br>`withTenantTx(tenantId, fn)`<br>`recordAudit(actor, verb, diffHash)` | 横切安全基石，避免各 Service 重复写鉴权漏洞。 |
| **2. `contract-io`** | ODCS v3 Schema 注册表、`freeze / discard_row` 预检、单事务幂等写入（大批量预览可选 `draft → published` 批次位） | `validateAndWrite(tx, { contractId, mode, idempotencyKey, rows, draft? })` | **减重 1**：合并 `contract-engine` 与重型 Iceberg WAP，OLTP 单体库用单事务即可保证原子回滚。 |
| **3. `pipeline-facade`** | 受控算子注册表（Fetch/Parse/Transform/ContractSink）、DSL 静态校验、薄执行门面（单机本地拓扑 / 云端委派 Temporal 或 Windmill） | `registerOperator(kind, fn)`<br>`validateDsl(dslAst)`<br>`submitPipeline(dslAst, runCtx)` | **减重 2**：不自研分布式工作流引擎，避免造重轮子。 |
| **4. `a2ui-projection`** | A2UI 1.0 JSON Pointer 确定性数据注入、按 `supportedCatalogIds` 与端限额（小程序 `setData` / IM 40KB）降级投影、EventBus 发布 | `projectSurface(a2uiSpec, dataModel, channel)`<br>`publishEvent(tenantId, sessionId, frame)` | 防止 LLM 编造业务数值，统一 Web / App / 小程序 / IM 投影逻辑。 |
| **5. `agent-task-coord`** | 统一 DSH Runtime 下行客户端与上行事件消费、`tenantId ↔ sessionId` 映射、通用长任务状态机（`pending → running → waiting_approval → done`）与 HITL 唤醒 | `startAgentTask(ctx, req)`<br>`resumeAfterApproval(taskId, decision)`<br>`cancelTask(taskId)` | **补齐 1 & 2**：把 Runtime 协调与长任务状态机沉入 Core，避免各领域 Service 重复写流式胶水与多套任务表。 |

### 2.3 Service 层（科研助手 5 大领域模块 + 薄 `Business2DSHPlugin`）

1. **`iam`（IAM & 租户服务）**：多用户角色定义、租户配额与 Vault 短期令牌签发入口。
2. **`paper-reader`（文献与阅读服务）**：论文元数据、PDF bbox / HTML DOM 锚点校验、批注 CRUD 与混合检索（换赛道时替换为量化“标的与研报服务”或教培“题库与知识点服务”）。
3. **`profile-inbox`（画像与收件箱服务）**：用户研究目标、演化画像与 HITL 收件箱（Notify / Question / Review）；用户点 Accept/Edit 后调用 Core `agent-task-coord` 唤醒挂起会话。
4. **`research-task`（科研任务与 A2A 服务）**：凌晨 24h 论文收集计划、批量精读模板（绑定 A2UI Schema）与外部 Code Agent A2A 复现路由。
5. **`ingestion-dag`（数据源 DAG 配置服务）**：在线 DAG 配置 CRUD 与试运行（arXiv / Semantic Scholar / 离线包），执行委托 Core `pipeline-facade`，写入收口 Core `contract-io`。
6. **`biz-to-dsh-plugin`（薄声明式 MCP 出口）**：Runtime 调度下沉 Core 后，本模块变得极薄，仅将上述 5 个 Service 的受控能力声明式注册为幂等 Streamable HTTP MCP 工具（如 `paper.search`、`annotation.create`），强制经过同一套 IAM 与 403 所有权校验。

---

## 3. Monorepo 目录结构、配置开关与 CI 红线

### 3.1 目录布局（1 个业务单体 + 1 个独立 DSH Runtime）

```text
research-assistant/
├── contracts/                         # 【唯一契约真源】ODCS v3 实体 + A2UI Catalog + DAG DSL + 自动生成强类型
│   ├── entities/                      # paper.odcs.yaml, annotation.odcs.yaml, profile.odcs.yaml
│   ├── a2ui/                          # catalog.v1.json, paper-digest-card.schema.json
│   ├── dag/                           # pipeline-dsl.v1.schema.json
│   └── generated/                     # CI 自动生成的 Zod / TS / Python / Go 类型
├── packages/                          # 严格单向依赖: dal <- core <- services <- gateway
│   ├── config/                        # YAML + ENV (APP_*) 强类型配置与 Feature Flags 校验器
│   ├── dal/                           # db (postgres-rls / sqlite-wal) · eventbus (redis / memory) · storage · fetcher
│   ├── core/                          # 【务实 5 件套，100% 跨行业复用】
│   │   ├── authz-audit/
│   │   ├── contract-io/
│   │   ├── pipeline-facade/
│   │   ├── a2ui-projection/
│   │   └── agent-task-coord/
│   ├── services/                      # 【科研领域层，换赛道主要替换此目录】
│   │   ├── iam/
│   │   ├── paper-reader/
│   │   ├── profile-inbox/
│   │   ├── research-task/
│   │   ├── ingestion-dag/
│   │   └── biz-to-dsh-plugin/         # 薄声明式 Streamable HTTP MCP 出口
│   ├── gateway/                       # bff-rest · agui-sse · im-adapters · a2a-server · scheduler-trigger
│   └── runtime-dsh/                   # 独立无头 DSH 内核包 (bundle + 4 个薄 Seam 适配器 + 聚焦 Skill)
├── apps/
│   ├── server/                        # ★ 统一业务单体入口（按配置开关动态装配 dal + core + services + gateway）
│   ├── runtime/                       # ★ 独立 DSH Agent Runtime 入口（dsh --profile app-kernel，Sidecar 或 Cattle 池）
│   ├── web/                           # Web 工作台（React + PDF/HTML 阅读器 + 官方 A2UI 渲染器）
│   ├── mobile/                        # Mobile App（Flutter / RN，按需）
│   └── miniapp/                       # 微信小程序（预编译静态 WXML Catalog + setData 批处理）
├── config/
│   ├── default.yml                    # 全量默认配置与 Feature Flags
│   ├── profiles/                      # standalone.yml (SQLite/内存总线/本地JSONL) · cloud.yml (PG RLS/Redis/Temporal)
│   └── dsh/plugins.lock.json          # 构建态 DSH 插件锁文件（生产禁运行态拉取/HMR）
├── deploy/                            # docker-compose.yml · k8s/ (apps/server + apps/runtime Native Sidecar)
└── scripts/                           # gen-contracts.ts · verify-arch-boundaries.ts · eval-skills-security.ts
```

### 3.2 配置文件与环境变量特性开关

`apps/server` 按 `config/default.yml` → `config/profiles/${APP_MODE}.yml` → `APP_*` 环境变量的优先级加载配置，未启用的网关或业务模块不初始化、不占连接、不注册路由：

```yaml
app:
  mode: standalone # standalone | cloud (ENV: APP_MODE)

infra:
  db: sqlite        # sqlite | postgres (ENV: APP_INFRA_DB)
  eventbus: memory  # memory | redis (ENV: APP_INFRA_EVENTBUS)
  storage: local    # local | s3 (ENV: APP_INFRA_STORAGE)
  scheduler: local  # local | temporal (ENV: APP_INFRA_SCHEDULER)

runtime:
  transport: stdio-sidecar # stdio-sidecar | http-sse | a2a (ENV: APP_RUNTIME_TRANSPORT)
  vaultProxyEnabled: false # cloud 下强制 true (ENV: APP_RUNTIME_VAULT_PROXY)

features:
  gateways:
    bffRest: true
    aguiA2ui: true
    imFeishu: false        # ENV: APP_FEAT_IM_FEISHU=true
    imSlack: false         # ENV: APP_FEAT_IM_SLACK=true
    a2aServer: false       # ENV: APP_FEAT_A2A_SERVER=true
    externalMcp: false     # ENV: APP_FEAT_EXTERNAL_MCP=true
  modules:
    onlineDag: true        # ENV: APP_FEAT_ONLINE_DAG=true
    scheduledDigest: true  # ENV: APP_FEAT_SCHEDULED_DIGEST=true
    hitlInbox: true        # ENV: APP_FEAT_HITL_INBOX=true
    codeReproSandbox: false # ENV: APP_FEAT_CODE_REPRO=true
```

### 3.3 CI 强制门禁的 4 条依赖红线

1. **`packages/core/**` 严禁 import `packages/services/**` 或 `packages/gateway/**`**：保证 Core 永远业务无关、可跨行业打包复用。
2. **`packages/gateway/**` 严禁 import `packages/runtime-dsh/**` 或 `packages/dal/**`**：保证外部流量统一过 Service 鉴权，不旁路直连 Runtime 或 DB。
3. **`packages/runtime-dsh/**` 严禁 import `packages/services/**` 或业务 `dal/db`**：保证 Runtime 与业务物理/协议解耦，仅经受控 MCP 访问业务、仅持最小权限 Role 访问 `dsh_sessions` Schema。
4. **`packages/services/**` 批量与 DAG 入库必须经 `packages/core/contract-io`**：严禁绕过 ODCS 契约校验与幂等事务直写 DAO。
