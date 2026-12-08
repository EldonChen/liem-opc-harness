# Research Notes: Agent 底座边界与跨语言多租户集成

Persona: 专注多租户 Agent Runtime 架构、插件化微内核与传统业务系统边界划分，以及非 TypeScript 后端集成 TypeScript Agent Runtime 工程模式的系统架构师。
Turns: 2 — Status: complete

## Q1: 在多用户 SaaS 业务系统中，Agent Runtime 与传统业务系统（鉴权/RBAC/关系事务/CRUD）应采用“独立服务 + MCP/API 桥接”还是“业务全量插件化进 Agent 框架”？主流多租户 Agent 平台如何设计权限透传与租户隔离？

### 1. 架构边界共识：解耦“大脑（Harness）、状态（Session）与手（业务 API/MCP/Sandbox）”，而非将业务全量塞入 Agent 框架
业界生产级多租户 Agent 平台普遍倾向于**“独立业务系统/资源面 + 协议桥接（MCP / A2A）”**，而不是将传统业务系统的 CRUD、关系事务与主鉴权逻辑全量插件化进 Agent Runtime 进程内：
- **三层虚拟化与故障解耦**：Anthropic 在 Managed Agents 架构实践中，将 Agent 基础设施拆分为三个独立抽象——`Session`（只追加的持久化事件日志）、`Harness`（无状态循环，负责调用模型并将工具调用路由到外部基础设施）与 `Sandbox`（执行代码与文件操作环境）[S1]。早期将 Harness、执行环境与业务凭证耦合在单一容器内会产生“宠物服务器（pet）”问题：容器故障即丢失会话状态、无法安全调试（容器含用户数据）、且难以接入客户 VPC 内私有系统[S1]。解耦后，Harness 与 Sandbox 均成为可随时重建的“牲畜（cattle）”，并仅在需要时按需启动执行环境，使其 p50 TTFT 降低约 60%、p95 降低超过 90%[S1]。
- **职责分离与不可信模型前提**：OpenAI Agents SDK 明确指出，SDK 层的上下文回调（如 `FunctionTool.is_enabled`、`Handoff.is_enabled` 和 MCP `tool_filter`）仅控制当前运行中向模型**暴露哪些能力**，无法对模型生成的参数或资源选择完成最终授权；真正受保护的操作必须在函数工具实现内部或下游 MCP Server 自身完成鉴权[S9]。这一原则直接决定了业务系统的核心数据一致性与访问控制必须保留在业务服务边界内，而不能寄希望于 Agent 插件层的提示词或可见性过滤[S9]。
- **独立 Agent Server 模式**：LangSmith / LangGraph Platform 将 Agent Runtime 作为独立的 Agent Server 部署，内置线程（threads）、运行（runs）、存储（store）与检查点（checkpointer），同时通过 MCP 或 A2A 协议对外暴露或对接外部业务系统，而业务系统的身份提供方（IdP）与凭证存储与 Agent 运行时保持分离[S4][S5]。

### 2. 多租户权限透传与凭证隔离方案（OAuth 2.1 / JWT / Vault Proxy）
在“独立业务服务 + MCP/API 桥接”架构下，多租户鉴权与隔离分为**入口身份确立、运行时上下文隔离、下游工具/业务鉴权**三道防线：
- **入口认证与资源级授权（RBAC + 行级过滤）**：LangGraph / LangSmith 在每个请求入口通过 `@auth.authenticate` 中间件校验令牌（如 JWT/OAuth2），将校验后的最终用户身份注入 `config["configurable"]["langgraph_auth_user"]`，避免运行时仅看到开发者级 API Key 而丢失终端用户隔离[S4][S6]。认证通过后，资源授权处理器（authorization handlers）负责给 thread/assistant/store 命名空间打上所有权元数据（如 `owner: user_id`）、返回查询过滤条件使租户仅可见自身资源，并在越权时返回 HTTP 403[S5]。平台治理层同时通过组织角色与工作空间角色（RBAC）及 SCIM/SSO 组同步管理细粒度资源共享权限[S7][S20]。
- **应用上下文驱动租户路由**：OpenAI Agents SDK 通过将 `RunContextWrapper` 传入自定义 `ContextAwareSession` 的全部四个历史方法（`get_items`、`add_items`、`pop_item`、`clear_session`）实现按租户路由和存储隔离[S11]，并可通过 `tool_meta_resolver` 在每次 MCP 工具调用时将租户 ID 或链路追踪上下文写入 `_meta` 元数据[S10]。
- **禁止“令牌直通（Token Passthrough）”，采用受众校验或金库代理（Vault Proxy）**：
  - MCP 授权规范将受保护的 MCP Server 定义为 OAuth 2.1 资源服务器（Resource Server），要求实现 RFC 9728 受保护资源元数据发现，并强制依据 RFC 8707 校验访问令牌的 `audience` 是否签发给本服务[S2]。规范明确**禁止 MCP Server 接收或转发（transit）非本受众签发的上游令牌**[S2]。
  - MCP 安全最佳实践指出，**Token Passthrough（令牌直通）是明确禁止的反模式**：未校验受众即将客户端令牌原样转发给下游业务 API，不仅会绕过限流与审计边界，还会引发“困惑代理人（Confused Deputy）”漏洞[S3]。此外，作为第三方 API 代理的 MCP Server 若使用静态客户端 ID 并支持动态客户端注册（DCR，在 2026-07-28 协议版中已弃用），必须为每个注册客户端单独获取用户授权同意以防止授权码窃取[S2][S3]。
  - **凭证不出金库（Vault Proxy）**：Anthropic Managed Agents 为防止提示词注入导致模型读取沙箱环境变量窃取凭证，采取结构性隔离——将 MCP OAuth 令牌存放在沙箱与 Harness 之外的安全金库（vault）中；Agent 通过携带会话关联令牌调用专用 MCP 代理，由代理从金库换取外部凭证并代为发起调用，使 Harness 与 Sandbox 始终无法接触真实凭据[S1]。LangChain 的 Agent Auth 也采用类似的托管 OAuth 代理模式，按调用方 Agent（Assistant ID）或工作空间隔离并签发/刷新外部服务令牌[S8][S20]。

---

## Q2: 当主业务后端采用 Python/Go/Java 等非 TS 技术栈时，集成外部 Node/TS Agent Runtime（通过 stdio JSON-RPC、HTTP/SSE Sidecar、Streamable HTTP MCP 与 A2A）的工程模式、生命周期与故障隔离最佳实践是什么？

### 1. 四种跨语言集成通道的定位与适用边界
在非 TS 主后端与 Node/TS Agent Runtime 协作时，业界正形成清晰的分层协议分工：**MCP 连接 Agent 与工具/业务 API/数据，A2A 连接跨框架、跨语言的独立 Agent 系统**[S15][S16]：
- **stdio JSON-RPC（子进程直连模式）**：通过换行分隔的 JSON-RPC 消息在父子进程的 `stdin`/`stdout` 上通信，日志走 `stderr`[S12]。该模式适合单机 CLI、本地开发或强隔离的一次性工具子进程；但在多租户 SaaS 后端中，子进程生命周期与业务进程强绑定，且协议本身无状态，进程异常退出时所有在途请求都会丢失并需由客户端重启重试与重建订阅[S12]。
- **Kubernetes 原生 Sidecar（HTTP/SSE 本地环回集成）**：当 Python/Go/Java 业务服务需要低延迟调用同 Pod 内的 Node/TS Runtime 时，Kubernetes（自 v1.33 起稳定）提供原生 Sidecar 容器（在 `initContainers` 中配置 `restartPolicy: Always`）[S19]。Sidecar 与主容器共享网络命名空间（可通过 `127.0.0.1` 通信）和可选共享卷，但具备**独立重启能力与探针（startup/liveness/readiness probe）**，镜像升级或单容器崩溃重启不会拖垮主应用容器[S19]。需注意安全边界：本地 HTTP MCP 服务必须仅绑定 `127.0.0.1`（不得绑定 `0.0.0.0`）并强制校验 `Origin` 头（非法则返回 HTTP 403）以防御 DNS 重绑定攻击[S13][S14]。
- **Streamable HTTP MCP（跨服务工具/能力桥接）**：适用于主业务后端（Python/Go/Java）将业务能力封装为独立 MCP Server 供 TS Agent Runtime 调用，或反之[S13][S14]。Streamable HTTP 取代了早期 2024-11-05 的 HTTP+SSE 传输，通过单一 HTTP 端点接受 `POST` 请求，并允许服务端按单次请求选择返回单个 JSON 响应或请求级 SSE 流[S13][S14]。需特别关注协议演进差异：
  - 在 2025-03-26 至 2025-11-25 规范中，Streamable HTTP 支持有状态的 `MCP-Session-Id`、独立 `GET` SSE 流、`HTTP DELETE` 显式终止会话以及基于 `Last-Event-ID` 的断线重连与事件重放[S13]。
  - 在 2026-07-28 修订版中，规范转向**无状态化设计**：移除了协议级会话（`Mcp-Session-Id`）与独立 `GET` 流，改为每次请求独立 `POST`、关闭 SSE 响应流即作为取消信号、通过多轮往返请求（MRTR / SEP-2322）处理服务端反向请求（sampling/elicitation/roots），并通过 `subscriptions/listen` 承载长连接变更通知[S14]。这一无状态演进显著降低了跨语言负载均衡与水平扩容的复杂度[S14]。
- **A2A（Agent2Agent）协议（跨语言 Agent 编排与长任务委托）**：当非 TS 业务后端或编排器需要把完整科研子任务委托给独立部署的 TS Agent Runtime（而不暴露其内部记忆、工具与提示词实现）时，A2A 是标准服务间协议[S15][S16]。A2A 以规范化 Protobuf 数据模型为核心，提供 **JSON-RPC 2.0、gRPC 与 HTTP+JSON/REST** 三种标准传输绑定，支持通过 `Agent Card` 发现能力与鉴权要求、通过 `contextId` 关联多轮任务、通过 SSE 或 gRPC 流式推送增量 `Artifact` 更新，并在长耗时或断连场景下通过服务端发起的 Webhook `Push Notifications` 异步回调业务后端[S15][S17][S18]。A2A 的鉴权信息（OAuth 令牌、API Key）严格留在 HTTP 传输层头部，不混入 JSON-RPC 业务载荷[S18]。

### 2. 生命周期治理与故障隔离最佳实践
跨语言集成 TS Agent Runtime 时，可靠性取决于**进程生命周期有序化、状态外置与可恢复执行**：
- **优雅启动与逆序关停**：
  - 若采用 **stdio 子进程**，宿主（Python/Go/Java）必须按 MCP 规范依次执行关闭子进程 `stdin`（唯一跨平台优雅退出信号）→ 等待退出 → 超时后 POSIX 升级 `SIGTERM` 至 `SIGKILL`（Windows 使用 `TerminateProcess` 或 Job Objects）的三段式回收，防止孤儿 Node 进程泄漏[S12]。
  - 若采用 **Kubernetes 原生 Sidecar**，kubelet 保证 Sidecar 先于主应用容器启动就绪（依赖 `startupProbe`），并在 Pod 终止时推迟关闭 Sidecar，待主应用容器完全退出后再按声明逆序终止 Sidecar，从而避免业务收尾阶段丢失 Agent 调用；同时应注意当主容器耗尽优雅终止宽限期时，Sidecar 可能收到 `SIGTERM`/`SIGKILL` 并返回非 0 退出码，外部监控不应将其误报为异常[S19]。
- **无状态 Runtime + 外置持久化检查点（故障域隔离）**：
  - 不要将会话状态仅保存在 Node/TS 进程内存中。参照 Anthropic Managed Agents 与 LangSmith Agent Server 的实践，应将 `Session` 事件日志或图检查点持久化到外部数据库（如 PostgreSQL）[S1][S20]。
  - 当某个 Node/TS Runtime 副本崩溃或滚动缩容（replica shutdown）时，系统可在步骤边界将进行中的运行重新交回队列，由另一健康实例读取外部 Session 日志或检查点并从最后事件恢复执行（`wake(sessionId)` / `getSession(id)`），将进程崩溃转化为对用户透明的短暂重试[S1][S20]。
- **资源配额与调用面防护**：
  - 在 Kubernetes Sidecar 模式下，调度器会将 Sidecar 与主应用容器的资源请求（requests）叠加计算，需为 Node/TS Runtime 显式设置独立内存/CPU 限额，避免大模型上下文处理或沙箱操作引发 OOM 波及主业务进程[S19]。
  - 跨进程工具调用应叠加客户端输入/输出护栏（guardrails）与敏感操作人工审批（human-in-the-loop）机制，并采用 fail-closed 默认策略，确保工具侧异常或越权参数不会破坏上游业务状态[S10]。

## Sources
- [S1] Scaling Managed Agents with stable interfaces - Anthropic — https://www.anthropic.com/research/managed-agents — accessed 2026-12-07 — Decoupled session/harness/sandbox architecture, cattle recovery model, TTFT gains, and vault-backed MCP credential proxy.
- [S2] Authorization - What is the Model Context Protocol MCP? — https://modelcontextprotocol.io/specification/draft/basic/authorization — accessed 2026-12-07 — MCP OAuth 2.1 resource server specification, RFC 9728/8707 requirements, and prohibition on accepting or transiting non-audience tokens.
- [S3] Security Best Practices - What is the Model Context Protocol MCP? — https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices — accessed 2026-12-07 — Formal threat analysis of Token Passthrough anti-pattern, audience validation failures, and Confused Deputy attacks in MCP proxies.
- [S4] Authentication & access control - Docs by LangChain — https://docs.langchain.com/langsmith/auth — accessed 2026-12-07 — Request-level `@auth.authenticate` middleware, delegated user context propagation, and separation from credential storage.
- [S5] Going to production - Docs by LangChain — https://docs.langchain.com/oss/python/deepagents/going-to-production — accessed 2026-12-07 — Agent Server resource authorization handlers ownership tagging, user-scoped filters, HTTP 403 enforcement, and MCP/A2A exposure.
- [S6] Add custom authentication - Docs by LangChain — https://docs.langchain.com/langsmith/custom-auth — accessed 2026-12-07 — Populating `config["configurable"]["langgraph_auth_user"]` for end-user scoping and JWT-authenticated multi-language client access.
- [S7] Role-based access control - Docs by LangChain — https://docs.langchain.com/langsmith/rbac — accessed 2026-12-07 — Organization and workspace RBAC roles, SCIM/SSO group sync, and custom enterprise permissions.
- [S8] Set up Agent Auth - Docs by LangChain — https://docs.langchain.com/langsmith/agent-auth — accessed 2026-12-07 — Managed OAuth 2.0 credential brokering scoped to calling agent Assistant ID for external service access.
- [S9] Context management - OpenAI Agents SDK — https://openai.github.io/openai-agents-python/context/ — accessed 2026-12-07 — Distinguishing SDK capability visibility callbacks from true resource authorization enforced inside tools and MCP servers.
- [S10] Model context protocol MCP - OpenAI Agents SDK - GitHub Pages — https://openai.github.io/openai-agents-python/mcp/ — accessed 2026-12-07 — Multi-transport MCP integration, `tool_meta_resolver` tenant/trace metadata propagation, tool guardrails, and fail-closed approval policies.
- [S11] Overview - OpenAI Agents SDK — https://openai.github.io/openai-agents-python/sessions/ — accessed 2026-12-07 — Passing `RunContextWrapper` into `ContextAwareSession` methods for tenant routing and storage isolation.
- [S12] stdio - Model Context Protocol — https://modelcontextprotocol.io/specification/draft/basic/transports/stdio — accessed 2026-12-07 — MCP stdio JSON-RPC framing, stdin-EOF graceful shutdown escalating to SIGTERM/SIGKILL or Windows Job Objects, and stateless restart recovery.
- [S13] Transports - What is the Model Context Protocol MCP? — https://modelcontextprotocol.io/specification/2025-11-25/basic/transports — accessed 2026-12-07 — MCP 2025-11-25 Streamable HTTP transport with `MCP-Session-Id`, `Last-Event-ID` SSE resumability, HTTP DELETE termination, and DNS rebinding defenses.
- [S14] Streamable HTTP - What is the Model Context Protocol MCP? — https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http — accessed 2026-12-07 — MCP 2026-07-28 stateless Streamable HTTP revision removing protocol-level sessions/GET streams in favor of per-POST JSON/SSE, MRTR, Origin checks, and localhost binding.
- [S15] Agent2Agent A2A Protocol Specification — https://a2a-protocol.org/latest/specification/ — accessed 2026-12-07 — A2A canonical Protobuf data model, Agent Card discovery, stateful Task lifecycle, opaque interoperability, and JSON-RPC/gRPC/REST bindings.
- [S16] A2A Protocol — https://a2a-protocol.org/latest/ — accessed 2026-12-07 — Complementary division of labor between MCP for tools/APIs/data and A2A for opaque inter-agent delegation.
- [S17] Specification - A2A Protocol — https://a2a-protocol.org/v0.3.0/specification/ — accessed 2026-12-07 — A2A v0.3.0 transport bindings, SSE/gRPC streaming, and asynchronous webhook Push Notifications for long-running tasks.
- [S18] Core Concepts - A2A Protocol — https://a2a-protocol.org/latest/topics/key-concepts/ — accessed 2026-12-07 — HTTP transport-layer authentication separated from A2A JSON-RPC payloads and `contextId` task grouping.
- [S19] Sidecar Containers - Kubernetes — https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/ — accessed 2026-12-07 — Stable Kubernetes native sidecar lifecycle, startup ordering, independent restarts, resource accounting, and reverse-order graceful termination.
- [S20] LangSmith Cloud changelog - Docs by LangChain — https://docs.langchain.com/langsmith/changelog — accessed 2026-12-07 — Postgres-backed checkpointed run resumption across replica shutdowns and workspace-level OAuth/RBAC controls.
