## 4. Agent Runtime 切面深潜：DSH Seam 替换与非 TS 跨语言集成

### 4.1 同构内核与四组 Capability Seams 替换

在 Standalone 与端+云分离两种物理部署形态下，DSH 的 Agent Runtime 切面共享一套完全同构的逻辑内核[78]。两种形态统一通过 `dsh --profile <name>` 与有序 `--patch` 组装 Cordis 插件树，禁止旁路启动入口[78]；核心执行循环与状态投影机制——包括 `ctx.agents`、`ctx.agentLoop`、`ctx.systemPrompt`、`ctx.tools`、`ctx.llm`，以及基于追加式事件日志与纯投影重建上下文的 `ctx.sessionData` 与 `ctx.sessionProjections`——在单机与云端保持一致，自动上下文压缩、`dsh-mcp-manager`/`mcp-resources` 与 `dsh plugin` 社区插件体系亦全量复用[78][79][82]。

部署形态切换带来的底层差异收敛于四组 Capability Seams 的实现替换[78]：

- **持久化（`SessionPersistence`）**：Standalone 模式采用本地 JSONL 文件存储会话日志[78][79]；云端替换为外置多租户 PostgreSQL，使无状态运行副本具备按租户路由存储与崩溃后检查点恢复能力[54][64][72][78]。
- **执行域（`ctx.fs`/`ctx.subprocess`/`ctx.sandbox`）**：Standalone 模式直接映射本机文件系统与 PTY（`dsh-sdk-minimal` 默认的 `danger-full-access` 本地 Shell 仅限隔离目录使用）[78][79]；云端将其统一指向远程按需沙箱、无状态“牲畜（Cattle）”池或 Kubernetes Native Sidecar，使 Bash、PTY 与 LSP 能力自动迁移至隔离执行环境[54][71][78]。
- **凭据与 Vault Proxy**：Standalone 模式读取本地 DSH Home 凭据并依赖 Desktop OAuth[78][82]；云端遵循 MCP OAuth 2.1 授权规范严禁令牌透传（Token Passthrough），以规避受众校验失效与困惑代理人（Confused Deputy）攻击[55][56]，改由独立于 Harness 与沙箱的安全金库代理（Vault Proxy）按会话或调用方标识换取受众隔离令牌，确保执行环境始终无法接触真实凭据[54][61][82]。
- **调度与传输**：Standalone 模式采用进程内 `ctx.schedule` 配合 Electron IPC 或 stdio JSON-RPC[78][82]；云端因进程态调度不可靠且禁用 HMR，需将定时与长周期编排外置至持久工作流引擎（如 Temporal），经 `ctx.webhookRuntime` 触发执行，并通过 Streamable HTTP/SSE 或 A2A 异步推送结果[38][67][69][78][82]。

### 4.2 零到一必须新建的四个薄适配器

基于上述内核复用边界，Standalone 形态以 `dsh-base` 叠加 `dsh-web-app` 或 `dsh-sdk-app` 起步，云端形态以去 `dsh-base` 的 `dsh-sdk-minimal` 为基础装配[78][79][82]。从零到一落地 Runtime 切面仅需新写四个薄 Cordis 适配器，避免将业务 CRUD 塞入 Agent 进程：

1. **`PostgresSessionPersistence`**：实现 `SessionPersistence` 契约，将追加式会话事件与检查点写入外置多租户 PostgreSQL，并依据调用上下文实施租户级存储隔离[64][72][78]。
2. **`RemoteSandboxProvider`**：接管 `ctx.fs`、`ctx.subprocess` 与 `ctx.sandbox`，将文件与子进程调用路由至远程容器或沙箱池[54][78]。
3. **`ControlPlaneBridge`**：作为 Runtime 与业务控制面的双向桥接层，实现 `approval/request` 与 `user-questions/request` 交互提供者，并将 `session/event` 映射为 AG-UI 双向事件流或 A2A 任务状态更新[6][8][78][82]。
4. **`TenantGuardPlugin`**：注册于 `agent/pre-step` 与 `tools/pre-execute` 拦截钩子，透传租户与链路追踪元数据，并叠加输入输出护栏与 fail-closed 审批策略[63][78]。依据“能力可见性过滤不等同于资源授权”原则，该插件不替代下游鉴权，真实资源所有权校验与 HTTP 403 拦截仍由业务侧及 MCP 服务端独立执行[58][62]。

### 4.3 非 TS 主后端集成 Node/TS 内核的跨语言工程模式

当主业务后端采用 Python、Go 或 Java 时，与 Node/TS `dsh-app-kernel` 的跨语言协作遵循“MCP 桥接工具与数据、A2A 承载不透明 Agent 间委托”的协议分工[8][68]，并按部署拓扑组合以下工程模式：

- **stdio JSON-RPC（本地与短命子进程）**：父子进程通过换行分隔的 JSON-RPC 在 `stdin`/`stdout` 通信，诊断日志定向至 `stderr`；任何插件不得向 `stdout` 输出非协议内容，以免破坏帧解析[65][79]。宿主必须实施三段式回收——先关闭 `stdin`（EOF）触发跨平台优雅退出，超时后在 POSIX 依次升级 `SIGTERM` 至 `SIGKILL`（Windows 采用 `TerminateProcess` 或 Job Objects）——以防孤儿进程泄漏[65]。
- **Kubernetes Native Sidecar（同 Pod 低延迟托管）**：Kubernetes 自 v1.33 起稳定支持原生 Sidecar（在 `initContainers` 中配置 `restartPolicy: Always`）[71]。kubelet 依赖 `startupProbe` 保障 Sidecar 先于主应用容器就绪，并在 Pod 终止时待主容器退出后逆序优雅关停，同时支持独立重启与探针[71]。部署时须为 Node/TS Runtime 显式设定独立 CPU 与内存配额，防止上下文处理引发 OOM 波及主业务[71]；本地环回 HTTP 端点必须仅绑定 `127.0.0.1` 并强制校验 `Origin` 头（非法返回 HTTP 403），以防御 DNS 重绑定攻击[66][67]。
- **无状态 Streamable HTTP MCP 与 OAuth 2.1 防透传**：跨服务业务能力桥接采用 Streamable HTTP 单一 `POST` 端点，按请求返回单个 JSON 或请求级 SSE 流[66][67]。需区分规范版本差异：2025-11-25 规范支持有状态 `MCP-Session-Id`、独立 `GET` SSE 流、`HTTP DELETE` 显式终止及基于 `Last-Event-ID` 的断线续传[66]；2026-07-28 修订版转向无状态设计，移除协议级会话与独立 `GET` 流，改为单请求 `POST`、关闭 SSE 流即作为取消信号，通过多轮往返请求（MRTR / SEP-2322）处理服务端反向请求，并以 `subscriptions/listen` 承载长连接变更通知，显著降低跨语言负载均衡与水平扩容复杂度[67]。受保护 MCP 端点须作为 OAuth 2.1 资源服务器落实 RFC 9728 元数据发现与 RFC 8707 受众校验，禁止接收或转发非本受众令牌[55][56]。
- **A2A 异步委托与外置检查点恢复**：长耗时或跨框架科研子任务经 A2A（基于 Protobuf 规范模型，支持 JSON-RPC 2.0、gRPC 与 HTTP/REST 绑定）协作，通过 `Agent Card` 发现能力、`contextId` 关联多轮任务，并经 SSE、gRPC 或异步 Webhook Push Notifications 回传增量产出；鉴权凭证严格留在 HTTP 传输层头部，不混入 JSON-RPC 业务载荷[8][69][70]。结合外置 PostgreSQL 会话日志与检查点机制，当任意 Node/TS 副本崩溃或滚动缩容时，调度层可在步骤边界将运行重新入队，由健康实例读取外部日志从最后事件恢复执行（如 `wake(sessionId)`），将进程故障转化为对上层透明的短暂重试[54][72]。
