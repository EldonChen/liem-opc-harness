# Roundtable Discourse: 基于 DSH 基建开发 AI Native 科研助理的样例架构设计模式

## Beat 1

[User]
基于 DSH 基建开发 AI Native 科研助理（定时收集推荐、批量结构化 A2UI 精读、划词与联网灵活任务、Web/IM/A2A 多入口、多用户 PDF/HTML 阅读与批注、Web/App/小程序多端交付、契约中心化与在线 DAG 数据导入），围绕 5 个核心问题产出样例架构设计模式：1) 范式主流性与跨行业（量化金融/考培）复用性；2) DSH 精简封装与类 Vercel ui-sdk.dev 分发思路；3) 业务系统独立开发+插件桥接 vs 全量 Cordis 插件化；4) 整体架构、多端适配与非 TS 主体集成；5) 底座搭建与新功能模块开发 SOP。

[Expert: 林远（AI Native 产品与协议架构师）]
先从范式复用和分发模式切入。把“定时主动 + 批量 A2UI 结构化输出 + 交互式伴随 + 多入口接入”作为骨架，确实踩在了 2026 年垂直 AI Native 应用的主流演进线上。当你要把这套思路搬去**量化金融**或**考试培训**时，可以清晰地切出两层：
- **跨行业通用的抽象层**：定时/事件触发与可恢复工作流[13][38]、契约驱动的数据隔离发布[30][37]、A2UI 确定性数据注入[1][45]、HITL 人工审批收件箱[12]，以及 Web/IM/A2A 多端协议接入[6][8]，这些几乎可以直接复用。
- **真正会撞上的领域硬边界**：量化金融不能只靠通用问答循环，它受制于严格的点时（point-in-time）数据隔离以防前视偏差（无隔离时标准 LLM 的 alpha 衰减可超过 15 个百分点）[75]、必须把 LLM 限定在声明式假设生成并交由确定性 CPU 代码评估与哈希链账本审计[74]，且受 FINRA Rule 3110 等监管留痕与人工复核约束[73]；而考试培训则要把科研助理的“直接给答案”反转为苏格拉底式脚手架启发与导师监督[76]，并依赖跨轮次的知识追踪（Knowledge Tracing）动态建模学生掌握度，而非无状态问答[77]。

再看**借鉴 Vercel `ui-sdk.dev` 的分发思路**：方向非常对，但必须画一条硬边界。领域工作流、A2UI 视图以及各 IM 卡片的限额适配，非常适合做成聚焦 Skill 交给 Coding Agent 生成[17][26][48][50][51]；但底层的会话/沙箱内核[54]、基础行为原语[17][22]、OAuth 防透传鉴权[55][56][61]，以及 fail-closed 安全护栏与官方 Skill 供应链隔离（公共 Skill 生态存在高达 36% 的提示注入风险），必须保持为版本化的受控依赖包，绝不能拷贝生成进业务仓库[29][63]。

[Expert: 陈默（DSH 内核与插件边界架构师）]
顺着林远划出的“受控内核 vs 领域装配”边界，我从 DSH 自身代码结构落一下**底座精简**和**业务系统边界**两个关键决策：
1. **DSH 底座怎么精简封装**：仓库里其实已经给出了现成的样板——效仿 `@deepseek-ai/dsh-sdk-minimal`，构造一个**不继承 `dsh-base`** 的独立无头 Bundle，继续走 `dsh --profile <name>` 与有序 `--patch` 组合启动，同时保留 `dsh plugin` 以便按需拉取社区生态插件[78][79]。
   - **保留层**：`core/session*`、`system-prompt`、`tools`、`agent`、`agent-loop`、`llm`、`sdk-app`（JSON-RPC）、自动上下文压缩以及 `mcp-resources`/`mcp-client`[78][79]；同时利用 DSH 的 Capability Seams，把默认单机 JSONL `SessionPersistence` 替换为多租户外部持久化（支撑副本无状态重启与检查点续跑），把 `ctx.fs`/`ctx.subprocess` 指向远程沙箱[54][72][78]。
   - **裁剪层**：直接裁掉 `dsh-web-app`、Electron Desktop、本地 settings/凭证、HMR、编码专用工具以及 `sdk-minimal` 默认挂载的无保护本地 shell；同时要严守一条工程约束——任何外挂插件不得污染 `stdout`，否则会破坏 JSON-RPC 帧协议[78][79]。
2. **业务系统绝不该全量 Cordis 化**：多用户管理、PDF/HTML 阅读器与批注等传统业务能力**应该独立开发**，不要做成 Cordis 插件塞进 DSH。否则会破坏 Session / Harness / Sandbox 三层解耦，让租户状态与 Agent 生命周期强耦合、故障域互相拖垮[54][71]。
   - **业务侧守住数据真源与鉴权**：独立承载阅读器前端、租户 RBAC/所有权校验与领域数据库，通过无状态 Streamable HTTP MCP（OAuth 2.1，明确禁止 Token Passthrough）对外暴露受控工具与资源；跨 Agent 的复杂异步委托（比如 Code Agent 调用科研助理）走 A2A[10][55][56][58][67][68]。
   - **DSH 侧只写“介入循环内部”的薄 Cordis 插件**：例如多租户持久化/沙箱 Provider、`agent/*` 与 `tools/*` 拦截钩子（用于工具可见性过滤与当前阅读上下文注入），以及 `SessionEventMap` 扩展——同时牢记工具可见性过滤不能替代下游业务/MCP 层的真实授权[62][71][78]。

[Moderator]
两位专家已经把“上层范式与分发分层”和“DSH 精简与业务边界”立住了：核心是**独立业务系统守住数据真源与鉴权 + 精简无头 DSH 内核负责智能循环 + 薄 Cordis 插件介入循环内部**。接下来我们把焦点推进到落地最容易踩坑的两个深水区：第一，既然业务系统独立，开源用户自定义在线 DAG 数据导入如何既保持灵活、又保证不把脏数据写进契约化的核心业务库？第二，当业务后端不是 TypeScript、前端又要同时覆盖 Web、App、微信小程序和 IM 机器人时，DSH 与业务侧的通信协议、A2UI 渲染降级以及团队开发新模块的标准 SOP 应该怎么设计？请周明和苏晴在下一拍接棒拆解。

## Beat 2

[User]
continue
我现在其实更关注于具体的分层架构设计。作为架构专家，你会如何设计分层架构的模型，以适应上面提到的各种要求？

[Expert: 周明（契约数据与多端业务架构师）]
要同时接住“契约中心化、在线 DAG 自定义导入、多用户传统业务、以及 Web/App/小程序/IM 多端交付”，我建议把数据面与表现面拆成**两套正交的分层模型**：

**一、四层契约化数据与摄取平面（读写严格解耦）**
1. **数据契约层**：用 ODCS v3 YAML 声明业务与物理 Schema、质量规则、SLA 与 AI 语义上下文[30][31]，纳入 CI/CD 门禁并设置版本废弃迁移窗口[32][34]，作为上游 DAG、写入工具与多端读模型的唯一契约真源。
2. **用户自定义在线 DAG 层**：只负责异构数据源摄取与清洗转换，采用“固定核心代码 + 声明式 DSL 解释器”混合编排（如 Temporal 确定性重放 DSL[39][40][41] 或 Windmill/n8n[42][43]），隔离用户自定义逻辑，绝不放行直写业务主库。
3. **固定写入工具与 WAP 审计层**：将所有写库入口收口为平台托管的固定 MCP 工具[10][68]；入库前先跑 Schema 契约策略（`freeze`/`discard_row`）[35][36]，再经 Write-Audit-Publish（WAP）隔离分支完成质量审计与 DDL 约束校验[33][37]，全部通过后才原子发布[37]。
4. **业务数据真源层**：独立承载多租户主数据、批注与审计记录，在工具和业务后端强制用户级鉴权[58][62]；这套数据面也能横向复用到量化金融的防前视偏差账本[74][75]或教培的学习者掌握度状态库[77]。

**二、统一语义视图层 → 多端渲染投影层**
1. **统一语义视图/状态层**：基于 A2UI 1.0 将组件结构与确定性 JSON Pointer 数据模型解耦[1][45]，经 AG-UI 双向事件流驱动交互[4][6]，并由客户端与 Agent 通过 `supportedCatalogIds` 协商白名单组件目录（无原始 HTML/JS 注入风险）[2][80]。
2. **多端投影适配**：
   - **Web / App**：React 与 Flutter 直接接入官方 A2UI 渲染器，React Native 采用社区适配器，视觉交由宿主主题原生渲染[1][3][44]。
   - **微信小程序**：因为 WXML 仅允许向静态模板绑定文本与属性值[81]，必须预编译静态 Catalog 分发器，并配合路径增量更新与 `glass-easel` 批处理规避双线程 `setData` 吞吐瓶颈[52][53]。
   - **IM 机器人**：受 Slack 50-block[48]、Teams 40 KB 负载[50]与聊天宿主 25 行表格上限约束[46]，投影为分页摘要卡或飞书流式共享卡[51]，超限详情深链回跳完整端[50]。
3. **兼容传统固定业务界面**：PDF/HTML 阅读与批注保持为宿主固定页面，通过侧栏/嵌入式 A2UI Surface[1][2] 或沙箱化 MCP Apps[11] 挂载智能体交互，并可用 UI 行为原语（`snapshot`/`act`）暴露可控读写桥[18][19]。

[Expert: 苏晴（跨语言集成与平台工程架构师）]
把林远、陈默和周明的分层拼在一起，再补上**非 TS 主后端（Python/Go/Java）与 DSH Runtime 的跨语言拓扑及研发 SOP**，整套端到端分层架构就完整闭合了：

**一、跨语言端到端分层拓扑（以非 TS 业务控制面为主体）**
- **接入与协议网关层 ↔ 非 TS 业务控制面**：AG-UI 双向流承载 A2UI 1.0（按 `supportedCatalogIds` 协商）[1][6][80]并按端降级至小程序/IM[48][50][51][52]；外部 Agent（如 Code Agent）委托走 A2A（Agent Card 发现 + 异步 Webhook 回调）[8][69]。Python/Go/Java 业务控制面统一收口 JWT/RBAC、Vault 凭据代理（严禁 Token Passthrough）[55][56][58][61]以及 ODCS/Temporal 数据与调度真源[30][39]。
- **非 TS 业务控制面 ↔ `dsh-app-kernel` Runtime 层**：轻量或低延迟场景用 Kubernetes Native Sidecar 托管（kubelet 保障先启后停与独立重启）[71]，本地走 stdio JSON-RPC（严守 stdout 纯度与 stdin-EOF 优雅回收）[65][79]；高并发多租户场景则把 `dsh-app-kernel` 部署为无状态“牲畜（Cattle）”池，经 A2A 解耦[8][54]。
- **Runtime 层 ↔ 业务 MCP / 远程沙箱层**：远程业务能力统一通过无状态 Streamable HTTP MCP 暴露（单 POST JSON/SSE、强制 Origin 校验、OAuth 2.1 受众校验）[55][67]，stdio 仅限短命本地工具[65]；生产环境禁用 `danger-full-access` 本地 Shell[79]，统一路由至远程沙箱与金库凭据代理[54]。
- **故障隔离与多租户恢复**：借 DSH Capability Seams 将 `SessionPersistence` 外置至多租户 Postgres[54][72][78]，任意 Node 副本崩溃后新副本按外部日志/检查点重放恢复[54][72]；控制面透传租户元数据，下游 MCP 服务端独立执行资源所有权校验并返回 HTTP 403[58][62][63][64]。

**二、底座搭建与增量模块标准 SOP**
- **0→1 底座搭建**：建立 ODCS + WAP 与 Temporal 调度底座[30][37][39] → 搭建非 TS 业务控制面与 AG-UI/A2A 网关[4][58] → 打包去 `dsh-base` 的 `dsh-app-kernel` 并替换存储/沙箱 Seam[78][79] → 固化各端 A2UI 静态 Catalog[80]。
- **新增业务模块四步法**（以“论文批注与批量精读”为例）：
  1. **契约**：定义 ODCS v3 Schema、`freeze`/`discard_row` 预检策略与版本废弃窗口[31][34][35]；
  2. **MCP 工具**：在业务侧实现幂等、租户隔离的 Streamable HTTP 工具[58][63][67]；
  3. **Skill + 视图**：编写聚焦单一职责的官方 Skill（避免巨石文档降效与供应链注入）[29]，并通过 JSON Pointer 绑定 A2UI 确定性数据模型[45]；
  4. **CI 门禁**：串联 ODCS/dbt 契约预检、MCP 跨租户鉴权测试、无密钥会话回放快照与 Skill 安全评测[29][32][33][55]。

[Moderator]
经过这两拍，一套完整的**六层样例架构模型**已经成型：
1. **多端触点与投影层**（Web/App 官方 A2UI、小程序静态 Catalog+节流、IM 摘要卡+深链、外部 Code Agent A2A 客户端）
2. **协议网关与语义视图层**（AG-UI 双向流 + A2UI 1.0 `supportedCatalogIds` 协商 + A2A Server）
3. **业务控制面与编排层**（任意语言：多用户 JWT/RBAC、Vault 凭据代理、PDF/批注业务 API、Temporal 混合 DSL 在线 DAG 调度）
4. **DSH 无头内核层**（去 `dsh-base` 的 `dsh-app-kernel` Sidecar/Cattle 池 + 仅介入循环内部的薄 Cordis 插件 + 聚焦官方 Skill）
5. **契约化工具与沙箱执行层**（无状态 Streamable HTTP MCP 固定写入工具 + dlt/WAP 审计发布 + 远程沙箱 + 社区插件生态）
6. **多租户持久化与契约真源层**（ODCS v3 契约库 + 业务主库 + 外置多租户 Postgres `SessionPersistence`）

围绕这套分层模型，还有一个非常值得深挖的细节：在“传统 PDF/HTML 阅读与批注 + A2UI 精读卡片”的混合交互里，如何让 Agent 生成的引用、批注坐标（页码/bbox/DOM range）与传统业务状态保持严格确定性同步，既不出现 LLM 坐标幻觉，也不在业务数据库与 DSH Session 之间产生双写分裂？下一拍可以让林远与陈默从状态真源与双向 RPC 角度拆解，或者如果你觉得分层模型已足够清晰，也可以直接生成完整引用报告。

## Beat 3

[User]
继续
我感觉现在有点绕，需要深入一下。
1. 提一个整体的架构方案
2. 按照 standalone 、端架构 + 云架构分离的方案，对整体架构方案进行变体讨论
3. 云架构 / standalone 架构，需要分切面，包括 agent runtime 部分和业务层面的各个子模块
4. 从0到 1，考虑在这个部分需要构建哪些模块，这些模块如何相互交互。

[Expert: 陈默（DSH 内核与插件边界架构师）]
我们把视角彻底收拢：不要再按零散概念展开，而是直接切出**第一大切面——Agent Runtime（DSH 内核侧）**，看它如何在 **Standalone** 与 **端+云分离** 两种形态下保持“一套逻辑内核、四处 Seam 替换”：

1. **完全同构的内核（两种变体 100% 共享）**
   - **装配与启动**：统一经 `dsh --profile <name>` 按有序 Bundle/Patch 组装 Cordis 插件树，禁止旁路入口[78]。
   - **核心循环与状态**：`ctx.agents`/`ctx.agentLoop`、`ctx.systemPrompt`、`ctx.tools`（含 `tools/*` 拦截）、`ctx.llm`、`ctx.sessionData` 与 `ctx.sessionProjections`（基于追加式日志与纯投影重建上下文）完全复用[78]。
   - **通用能力**：自动压缩、`dsh-mcp-manager`/`mcp-resources` 与 `dsh plugin` 社区插件体系保持一致[78][79][82]。
2. **随部署变体切换的 4 组 Capability Seams（Standalone → 端+云分离）**
   - **持久化（`SessionPersistence`）**：Standalone 用本地 JSONL[78][79]；云端换装外置多租户 Postgres，支撑无状态副本恢复与租户隔离[54][64][72][78]。
   - **执行域（`ctx.fs`/`ctx.subprocess`/`ctx.sandbox`）**：Standalone 用本机 FS/PTY（注意 `sdk-minimal` 默认 `danger-full-access` 仅限隔离目录）[78][79]；云端将其统一指向远程容器/Cattle 池或 K8s Native Sidecar，Bash/PTY/LSP 自动随之迁移[54][71][78]。
   - **凭据**：Standalone 用本地 DSH Home 凭据与 Desktop OAuth[78][82]；云端严禁 Token Passthrough，改由 Vault Proxy 代签发受众隔离令牌[54][55][56][82]。
   - **调度与传输**：Standalone 用进程内 `ctx.schedule` + Electron IPC/本地 Web 或 stdio JSON-RPC[78][82]；云端因进程态调度不可靠且禁用 HMR，必须外置持久工作流（如 Temporal）经 `ctx.webhookRuntime` 触发，对外经 Streamable HTTP/SSE 或 A2A 异步推送[38][67][69][78][82]。
3. **从 0 到 1 落地 Runtime 切面**：云端以去 `dsh-base` 的 `dsh-sdk-minimal` 为起点、Standalone 以 `dsh-base`+`dsh-web-app`/`dsh-sdk-app` 为起点[78][79][82]，真正需要新写的只有 **4 个薄适配器**：`PostgresSessionPersistence`[72][78]、`RemoteSandboxProvider`[54][78]、`ControlPlaneBridge`（接管 `approval/request`、`user-questions/request` 及 `session/event`→AG-UI/A2A 映射）[6][8][78][82]、`TenantGuardPlugin`（借 `agent/pre-step`/`tools/pre-execute` 注入租户校验与 fail-closed 审批）[63][78]。向上通过 `ctx.agents` 与 `session/event` 对接业务控制面，向下通过 `dsh-mcp-manager`（Streamable HTTP + Vault Proxy）对接业务 MCP 与社区插件[54][67][78][82]。

[Expert: 周明（契约数据与多端业务架构师）]
紧接陈默的 Runtime 切面，我来收拢**第二大切面——业务层面 5 大子模块**，以及从 0 到 1 的模块构建与 4 条核心交互链路。业务层围绕固定契约切为 5 个子模块，与 DSH 内核通过上面 4 个 Seam 适配器解耦，Standalone 与端+云分离只替换底层实现[78][79][82]：

1. **身份与租户（IAM）**：统一主体上下文与资源鉴权，禁止令牌透传[55][56][57][58]。Standalone 用本地单用户会话[79]；云端演进为 OAuth 2.1/RBAC、PostgreSQL RLS（行级安全策略）与凭据代理[54][55][60][83]。
2. **契约与存储**：以 ODCS v3 定义实体，经 dlt `freeze`/`discard_row` 与 WAP 保障写入[30][31][35][37]。Standalone 用 SQLite WAL 模式 + DuckDB[43][84]；云端升级为 PostgreSQL + Iceberg 分支表[37][72]。
3. **在线 DAG 摄取与调度**：声明式 DSL 与确定性编排分离[39][41]。Standalone 用进程内定时器与本地 dlt[43][82]；云端用 Temporal 混合编排及 Windmill/n8n[38][41][42][43]。
4. **领域核心（文献 / PDF-HTML 阅读 / 批注 / 画像）**：以 MCP Tools/Resources 暴露阅读锚点、批注与演化画像[10][62][77]，**Standalone 与云端逻辑 100% 同构**[58]（跨行业换赛道时，也主要只替换这一模块与 ODCS 模型）。
5. **多端投影与入口网关**：内部交互走 AG-UI + A2UI 1.0，外部协作走 A2A[1][4][8][80]。Standalone 直连本地 Web[78]；云端扩展微信小程序 WXML 批更新及 IM 卡片（受 40 KB / 50-block 限制降级深链）[48][50][51][52][53][81]。

**从 0 到 1 构建上述 5 个业务模块 + 领域 MCP 服务后，4 条端到端交互链路如下**：
- **① 自定义 DAG 导入**：网关鉴权 → 调度域执行用户 DSL DAG（dlt 校验 + WAP 落库）→ 领域核心建索引并通知 Runtime[13][35][37][41]。
- **② 定时推荐**：调度域触发 → 经 `ControlPlaneBridge` 唤醒 Runtime → 经 `dsh-mcp-manager` 读画像与新文献 → 写 Agent Inbox 并按端能力投影推送[12][14][80][82]。
- **③ 划词提问 + A2UI 精读**：阅读器携锚点与 `supportedCatalogIds` 经 AG-UI 请求 → `TenantGuardPlugin` 校验后 Runtime 调领域 MCP → 流式返回 A2UI 组件并经 `callRendererFunction` 回写批注[1][2][6][63][80]。
- **④ 外部 Code Agent 经 A2A**：发现 Agent Card → 网关传输层鉴权并映射 `contextId` → 委派 Runtime 在沙箱/MCP 执行 → 经 SSE/Webhook 返回结果[8][54][68][69][70]。

[Moderator]
现在整张架构图已经彻底“不绕”了——核心就是**“一套逻辑架构（2 大切面 × 9 个模块），两种物理部署变体（Standalone vs 端+云分离），靠 4 个 DSH Seam 适配器 + 固定契约/MCP 协议无缝切换”**。我把两位专家的拆解收拢为一张可直接照着落地的全景对照表，方便你审视还有没有遗漏或想继续下钻的模块；如果这套全景蓝图已经达到预期，随时可以说 `generate report` 输出带完整 84 篇一手引用的正式架构报告。
