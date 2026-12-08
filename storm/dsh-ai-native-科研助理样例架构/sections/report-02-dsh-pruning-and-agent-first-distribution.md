## 2. DSH 底座精简、封装与 Agent-First 分发模式

### 2.1 业务系统与 Agent Runtime 的工程边界

在多用户 AI Native 应用的工程实践中，传统业务系统（用户管理、关系事务、PDF/HTML 阅读器与批注 CRUD）应保持为独立的业务服务与数据真源，通过 MCP 或 A2A 协议与 Agent Runtime 桥接，而非将全部业务逻辑以 Cordis 插件形式塞入 Agent 框架进程内 [54][57][58]。Anthropic Managed Agents 的生产架构将基础设施解耦为只追加的持久化事件日志（`Session`）、无状态循环（`Harness`）与代码文件执行环境（`Sandbox`）三层 [54]。若将运行循环、执行环境与业务状态耦合于单一容器，会形成故障即丢失状态、难以安全调试的“宠物服务器”模式；解耦为可随时重建的“牲畜”实例后，其 p50 首字延迟（TTFT）降低约 60%，p95 降低超过 90% [54]。LangSmith 亦采用独立 Agent Server 部署形态，将身份提供方与凭证存储保留在运行时之外，并通过 MCP 或 A2A 对接业务系统 [57][58]。

安全模型的职责划分同样排除了“全量业务插件化”方案。OpenAI Agents SDK 明确区分能力可见性与真实授权：运行时上下文回调（如 `is_enabled` 或 MCP `tool_filter`）仅限制向模型暴露的能力集合，无法对模型生成的参数与资源目标完成最终鉴权，受保护操作必须在工具实现内部或下游 MCP 服务端执行独立授权校验 [62]。据此，业务侧应独立承载数据真源、租户 RBAC 与资源所有权校验，DSH 侧仅编写介入循环内部的薄 Cordis 插件，用于挂载外部持久化、远程沙箱、上下文注入钩子及 `SessionEventMap` 扩展 [54][58][62][78]。

### 2.2 DSH 无头底座的精简封装与生态复用

面向垂直应用封装 DSH 运行时底座时，可参照 `@deepseek-ai/dsh-sdk-minimal` 的设计，构造不继承 `dsh-base` 的独立无头 Bundle [78][79]。裁剪与保留遵循最小核心原则：

- **保留清单**：保留会话与循环内核（`core/session*`、`system-prompt`、`tools`、`agent`、`agent-loop`）、模型提供方（`llm`）、JSON-RPC 应用接入层（`sdk-app`）、自动上下文压缩以及 MCP 能力模块（`dsh-mcp-manager`、`mcp-resources`）[78][79][82]。
- **裁剪清单**：移除面向终端桌面与本地开发的 `dsh-web-app`、Electron Desktop、本地 settings 与浏览器 OAuth 凭证、热重载（HMR）及编码专用工具，并禁用 `dsh-sdk-minimal` 默认挂载的无保护本地 Shell（`danger-full-access`）[78][79][82]。在 stdio JSON-RPC 通信模式下，所有外挂插件须严守 `stdout` 纯度约束，避免日志输出破坏帧协议 [79][82]。

在精简内核的同时，底座仍应保留 `dsh --profile <name>` 与有序 `--patch` 的标准组合启动机制（禁止旁路入口），并保留 `dsh plugin` 生态能力，使垂直产品能够按需拉取和组合社区插件 [78][79]。

### 2.3 Agent-First 双轨分发边界与安全门禁

在面向开发者的底座分发上，Vercel 于 2026 年 11 月开源的 `ui-sdk.dev` 与 `shadcn/cli v4` 提供了值得借鉴的 Agent-First 范式 [17][24][26]。`ui-sdk.dev` 将 50 余项无样式交互状态机沉淀为 `@ui-sdk/core` 行为原语（经 `definePrimitive` 声明），上层提供 React、Vue、Svelte 等多框架薄适配器，随包分发版本匹配的 Agent Skill（`SKILL.md`），并通过 `createAgent` 运行时桥接向 Agent 暴露 `snapshot`、`query`、`act` 三个结构化工具（可经 `registerTools` 映射为浏览器 WebMCP）[17][18][19][22]。这与 `shadcn/cli v4` 推出 `shadcn/skills` 及 `shadcn info --json` 项目上下文自省命令的演进路径一致 [26][27]。

不过，社区对 `ui-sdk.dev` 呈现“认可方向、审慎落地”的评价 [23][24][25]。一方面，其官方单页设置任务基准显示接入 Agent Bridge 后工具调用从 17 次降至 2 次、token 消耗下降约 60%—79% [18][23]；另一方面，独立评测指出该库仍处 `0.1.0-beta.1` 阶段，强制依赖 React 19+，实测 Select 组件 gzip 体积（64.2 KB）高于 Base UI（45.5 KB），单任务基准缺乏大规模第三方复现，WebMCP 浏览器支持尚不普及，且未提供 `allow` 回调时默认放行所有受支持动作的宽松策略在生产环境中存在风险 [23][24][25]。

将上述模式迁移至 DSH Agent 底座时，必须划清**双轨分发边界**：

1. **受控依赖包轨道**：会话与沙箱内核、基础行为原语、禁止令牌透传（Token Passthrough）的 OAuth 2.1 与金库凭据代理、以及默认拒绝（fail-closed）护栏必须以版本化依赖包演进，避免拷贝生成进业务仓库导致协议升级与安全补丁难以同步 [17][22][24][25][26][54][55][56][61][63]。
2. **Coding Agent 聚焦 Skill 生成轨道**：垂直领域工作流、A2UI 视图装配与多端 IM 卡片限额适配等业务外壳，适合通过聚焦 Skill 交由 Coding Agent 生成并归业务仓库维护 [17][26][27]。

Skill 分发本身须受量化评测与安全门禁约束。SkillsBench 对 11 个领域、84 项任务的实证表明，策展后的定向 Skill 平均提升任务通过率 16.2 个百分点，其中 2—3 个聚焦型 Skill 可提升 18.6 个百分点，而将全部规则堆砌为单一巨型文档反而使通过率下降 2.9 个百分点 [29]。与此同时，2026 年对 47,150 个公开 Skill 的评估显示平均质量仅 6.2/12，Snyk ToxicSkills 审计在公开生态中检出 36% 存在提示注入风险 [29]。因此，DSH 底座 Skill 必须坚持官方随包签发、按单一职责聚焦拆分，并纳入 CI 评测与安全门禁，而非盲目聚合外部社区 Skill [29][63]。
