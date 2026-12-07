# Research Notes: positioning-distribution

Persona: 产品架构与开发者生态调研员（聚焦 Agent 应用开发框架的定位、目标用户、分发形态与 AI Coding Agent 初始化体验）
Turns: 2 — Status: complete

## Q1: 主流 Agent 应用开发框架（Mastra、LangGraph、Vercel AI SDK、OpenAI Agents SDK）与插件化生态（Koishi/Cordis）在产品定位、目标用户和分发形态上各自采取了什么模式？

主流框架按“抽象层级”与“全栈耦合度”分化为四个清晰象限，其分发形态与目标用户高度绑定：

1. **Mastra（TypeScript 全栈 Agent 应用框架）**
   - **定位与目标用户**：面向 TypeScript/Node.js（Node 20+）开发者，提供包含 Agents、Tools、Workflows 以及本地可视化调试台（Mastra Studio，`localhost:4111`）的一体化 Agent 应用开发框架 [S1]。
   - **分发形态**：以 **CLI Scaffolding（`npm/pnpm create mastra@latest`）+ NPM 核心包（`@mastra/core`）** 为主；同时提供向已有项目增量接入的 `mastra init` 命令，以及支持跳过交互的 CLI 参数（如 `--llm`、`--components`、`--no-example`），兼顾人类向导与脚本/自动化创建 [S1][S2]。
   - **生态与 Agent 支持**：官方同时提供远程文档 MCP 服务（`@mastra/mcp-docs-server`）、打包进 `node_modules/dist/docs` 的本地版本化 `SKILL.md` 与参考文档，以及运行中应用内置的 `/api/mcp` 端点，使 Cursor、Claude Code 等 Coding Agent 可直接查文档并调用本地运行中的 Agent 与工具 [S3][S4][S5]。

2. **LangGraph（状态图编排与持久化执行引擎）**
   - **定位与目标用户**：聚焦底层、有状态、可循环的多角色 Agent 编排与持久化执行（checkpointing），面向需要精细控制状态图与路由逻辑的 Python/JS AI 工程师 [S6][S7]。
   - **分发形态**：采取 **CLI 拉取开源模板仓库（`langgraph new [PATH] --template`）+ NPM/PyPI 运行时依赖 + 声明式配置（`langgraph.json`）** [S7][S8]。其核心哲学是“代码所有权归用户（clone and own）”——模板直接把状态定义和图路由代码复制到用户仓库中，方便深度改写，再通过 `langgraph dev` / `langgraph up` 本地运行，并面向 LangSmith Agent Server 或自定义 Docker（`langgraph build` / `dockerfile`）部署 [S7][S8][S9]。

3. **Vercel AI SDK（前端/全栈 Web 流式 AI 基础设施）**
   - **定位与目标用户**：面向全栈 Web 与前端工程师（深度优化 Next.js，同时框架无关），核心解决模型推理抽象、结构化输出、工具调用与前后端流式 UI Hooks（如 `useChat`、`streamText`） [S10][S11]。
   - **分发形态**：以 **轻量化 NPM SDK（`ai`、`@ai-sdk/*`）+ 平台级全栈应用模板市场（`vercel.com/templates`、GitHub 模板克隆、一键部署）+ UI 组件脚手架（如 `npx ai-elements`）** 组合分发，强调云原生、Serverless/Edge 部署与 AI Gateway 接入 [S10][S11][S12]。

4. **OpenAI Agents SDK（轻量级代码优先多 Agent 编排库）**
   - **定位与目标用户**：定位为“刚好够用、最小抽象”的代码优先（code-first）SDK，支持 Python（3.10+）与 TypeScript（Node 22+），提供 Agent 循环、多 Agent 交接（handoffs）、护栏（guardrails）、追踪与沙箱集成，运行在开发者自有应用进程内，适合希望完全掌控主循环且不愿引入重型框架的开发者 [S13][S14][S15]。
   - **分发形态**：纯 **包管理器依赖（`pip install openai-agents` / `npm install @openai/agents zod`）+ 可选功能扩展包（如 `[voice,redis,docker]`）**，不强制项目目录结构或全栈模板 [S14][S15]。

5. **Koishi / Cordis（运行时动态可组合插件生态）**
   - **定位与目标用户**：底层引擎 Cordis 是基于 `Context` 依赖注入与分层生命周期管理的 TypeScript 元框架，支持插件在内存中热加载、配置更新与无泄漏卸载；上层 Koishi 借此构建跨平台长连接机器人与全栈控制台生态 [S16][S17]。
   - **分发形态**：采用 **CLI 脚手架（`npm create koishi`）生成本地工作区模板（`koishijs/boilerplate`）+ 声明式插件树配置（`koishi.yml`）+ 在线/控制台内置插件市场（Plugin Market）** [S16][S17][S18]。生成的项目通过 `external/` 目录承载用户自定义本地插件，通过 `npm run setup <plugin>` 快速生成插件骨架，同时允许在 Web 控制台内直接从 npm 安装社区插件并自动挂载进应用图，兼顾了“普通用户零代码拼装”与“开发者本地写插件”两类人群 [S16][S17][S18]。

## Q2: “复用 DSH Harness + 插件市场 + 大仓全栈框架 + 支持 Agent 快速初始化”的差异化定位与目标人群是什么？结合本仓库现有结构，不同分发形式在上游同步、二次开发自由度与 Agent 初始化上各有哪些利弊？

### 1. 差异化定位与最契合的目标人群

根据本仓库 `AGENTS.md`，DeepSeek Harness（DSH）本身已是一个 **all-plugin Cordis agent harness**，内置了完整的 Agent 运行时与全栈拼装底座：包括核心会话与循环（`packages/core/`、`packages/session/`、`packages/compaction/`）、工具与执行环境（`packages/shell/`、`packages/sandbox/`、`packages/fs/`、`packages/mcp/`、`packages/computer-use/`、`packages/browser-use/`）、多 Agent 与编排（`packages/subagent/`、`packages/team/`、`packages/workflow/`、`packages/schedule/`）、配置组合包（`packages/bundle/`）、以及开箱即用的 GUI 宿主/前端与双语 SDK（`packages/host/`、`packages/client/`、`packages/sdk/`、`python/`），并通过 `cordis.yml` 与 overlays 控制插件装配 [S19]。

因此，“复用 DSH Harness + 插件市场 + 大仓全栈框架 + Agent 快速初始化”的**差异化定位**不是再造一个类似 Vercel AI SDK 或 OpenAI Agents SDK 的轻量调用库，也不是纯编排引擎（LangGraph），而是**“面向垂直领域 Agent 产品的全栈插件化应用底座（Agent Application Platform / Meta-Framework）”**——在能力深度上继承 DSH 的生产级 Harness（沙箱、持久化 Session、GUI/Desktop/Web、双语 SDK），在扩展模式上复用 Cordis/Koishi 的声明式插件树与插件市场，在开发体验上以 Coding Agent 为一等公民 [S16][S19]。

对三类潜在目标人群的契合度对比如下：
- **最契合：AI 原生小团队（2–10 人）与垂直领域独立开发者 / OPC（One-Person Company）**。这类人群要交付的不是单点 Demo，而是带 Web/Desktop GUI、持久化会话、工具沙箱、鉴权与业务插件的完整 Agent 产品；若基于 Vercel AI SDK 或 OpenAI Agents SDK 从零搭整套 Session/UI/Sandbox 成本过高，而 DSH 的全栈底座 + 插件市场 + Coding Agent 一键初始化能把“搭架子”压缩到小时级 [S10][S13][S19]。
- **次契合（需额外治理）：企业内部 Agent 应用平台团队**。企业团队看重多应用共享能力、安全沙箱、统一配置（`cordis.yml`）与私有插件市场，但往往要求稳定的公共 API、严格的 SemVer 与平滑升级路径；而 `AGENTS.md` 明确指出 DSH 当前公共 API 处于 **pre-stable** 阶段且 `vendor/` Cordis 为固定 SHA 的源码 vendoring，因此企业级大规模采用更依赖后续建立稳定 API 契约与私有 Registry/Bundle 机制 [S19]。

### 2. 四种分发形式结合本仓库现状的利弊评估

> **工具边界说明**：受本调研通道只读限制（仅开放 `search_web` 与写入笔记，无 `read_file` 权限），以下对本仓库现状的事实严格依据已加载上下文中的 `AGENTS.md`（未直接读取 `packages/bundle/`、`apps/cli/`、`pnpm-workspace.yaml` 的源码细节，后续架构讨论可由可读写仓库的成员补充核验） [S19]。

从 `AGENTS.md` 可知，本仓库具有三个直接影响分发选型的结构特征：① `packages/*` 均以 `@deepseek-ai/dsh-<name>` 发布且当前为 **pre-stable**，公共 API 变动需同步更新消费者；② 强制仅通过 `dsh` profiles 启动受支持的 Node 应用（禁止独立 package bin 或 demo 逃逸），且源码启动依赖 `node --import tsx/esm` 的纯 ESM 契约；③ 仓库已具备成熟的 `AGENTS.md` 与 `.agents/skills/` 体系 [S19]。结合外部社区对 NPM 包、Shadcn Registry 源码分发、Git Fork 与 Monorepo Template 的实证权衡 [S20][S21]，四种分发形态对比如下：

| 分发形式 | 上游 DSH 同步 | 二次开发自由度 | Agent 辅助初始化（Claude Code / Cursor / Antigravity / DSH） | 结合本仓库现状的适配判断 |
| :--- | :--- | :--- | :--- | :--- |
| **1. Git Fork（直接 Fork 整仓）** | **极差**。上游 DSH pre-stable API 高频演进时，Git merge/rebase 冲突极重 [S19][S20]。 | **最高**。可改 `packages/core/`、`vendor/` 等任意底层代码 [S19]。 | **中等偏重**。仓库体积与内部门禁规则（如 `AGENTS.md` 中的覆盖率、snapshot、doc-sync）过重，易干扰业务开发 Agent [S19]。 | 仅适合需要深度魔改 Harness 内核的团队，不适合作为对外应用开发框架的主分发方式 [S20]。 |
| **2. Monorepo Template（GitHub Template / 复制大仓骨架）** | **较差（若含内核源码）** 或 **良好（若仅含应用层骨架 + NPM 依赖）**。纯模板复制存在“修复无法自动传播（Propagation Problem）” [S20]。 | **高**。业务端拥有 `apps/`、`plugins/`、前端与 `cordis.yml` 全部源码所有权，且大仓内多端可即时联调 [S20][S21]。 | **极佳**。源码完全暴露在工作区，Coding Agent 读取和改写本地源码远比穿透 `node_modules` 黑盒高效 [S20][S22]。 | 适合承载用户的“业务全栈大仓”（前端/后端/自定义插件），但不应直接拷贝 DSH 内核源码。 |
| **3. NPM SDK & Bundle（发布 `@deepseek-ai/dsh-*` 与 `bundle` 包）** | **最佳**。通过版本号升级即可批量同步上游安全补丁与核心更新 [S20]。 | **中低**。依赖黑盒化，若未暴露 Cordis 扩展点或 `cordis.yml` 配置项则难以定制 [S19][S20]。 | **中等**。若无配套本地文档/Skill，Agent 难以准确掌握 pre-stable API；需像 Mastra 一样在包内随附 `SKILL.md` / 文档或提供 MCP Docs Server [S3][S4]。 | 极适合作为 **DSH 核心运行时与官方插件市场** 的分发载体，契合 Cordis 动态加载与 `packages/bundle/` 组合包的定位 [S16][S19]。 |
| **4. CLI Scaffolding（`create-*` + 插件/组件注册表）** | **较好**。CLI 生成薄骨架并锁定核心 NPM 依赖版本；模板层可通过 diff/upgrade 命令或独立插件更新 [S1][S17][S20]。 | **中高**。类似 `create-koishi` + `external/`，业务插件、前端定制与 `cordis.yml` 全归用户所有，底层由 DSH 包承载 [S17][S18]。 | **极佳（需非交互设计）**。只要 CLI 支持 `--yes`、`--non-interactive`、`--json`、`--dry-run` 与确定性退出码，并自动生成 `AGENTS.md` + `.agents/skills/`，各类 Coding Agent 可零阻塞一键初始化 [S2][S22][S23]。 | **综合最优的主入口方案**，也是 Mastra 与 Koishi 验证过的成熟范式 [S1][S17]。 |

### 3. 面向 Agent 快速初始化的关键设计启示

要让外部开发者使用 Claude Code、Cursor、Antigravity 或 DSH 自身在几分钟内拉起一个可运行的垂直 Agent 应用，行业最佳实践指向 **“混合分层分发 + Agent-First 初始化协议”**：
1. **分层所有权（参考 Koishi Boilerplate + Shadcn + Mastra）**：DSH 内核与官方标准插件通过 **NPM Bundle / 插件市场** 分发以保证上游可同步；用户项目通过 **非交互 CLI（`create-<framework>`）** 生成轻量 **pnpm Monorepo 工作区**（包含业务插件目录、自定义前端/Client、自定义 `cordis.yml` Profile 与 overlays） [S1][S17][S19][S20]。
2. **非交互与结构化 CLI 契约**：脚手架与插件管理命令必须原生支持无提示词模式（`--yes` / 显式参数）、`--dry-run`、结构化 `--json` 输出和明确错误码，避免 Coding Agent 在终端交互向导处挂起 [S2][S22]。
3. **随包交付的 Agent 认知层（`AGENTS.md` + `agentskills.io` + MCP）**：初始化生成的业务大仓自带精简版（面向应用开发者而非 DSH 内核维护者的）`AGENTS.md` 与 `.agents/skills/`（如新增工具插件、定制前端卡片、编写 `cordis.yml` overlay 的标准流程），并在发布的 NPM 包内嵌入对应版本的 `SKILL.md` 或提供文档 MCP Server，解决 DSH pre-stable 阶段 API 演进导致的模型幻觉问题 [S3][S4][S19][S22][S23]。

## Sources
- [S1] Mastra Documentation - Getting Started & create-mastra CLI — https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEGG8Au4AaaUuEUyIgNOOZ5S_p9mineJWOGKb5GGCysJ_2IRsDOlvL88QykmcGyj4J6QAMFSn_gIvLe0pLweH_QyJkUQ3zxukJXpCzCCKT0Keymvofcp4Bhaw5Y3suFzINogcPyHyzHvRitow== — accessed 2026-12-01 — Supports Mastra Node 20+ prerequisite, `create-mastra@latest`, `mastra init`, Mastra Studio on port 4111, and `--no-example`.
- [S2] Mastra Documentation - CLI Non-Interactive Flags — https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQH4fCdyvE0TAjvgIdzntwR_uqBvQq79C7rrNPsXN07cNgFRrhCgu-bR0g-fZ2NTVuWYqhaTg9et235qWhQg_1AELcMRniVqoLLoPvDOim2nyaYk_Y-3gSnqR1YmMP66g-JHtA== — accessed 2026-12-01 — Supports Mastra non-interactive flags (`--llm`, project name, provider options).
- [S3] Mastra Documentation - Embedded Package Docs & SKILL.md — https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEscnL7IGhD1XBzMjO71Y99KEPQ1kJBA7Ef-neXlcvbtshwa-lZLS_mTj8FfVRf94c6bGWDOH869ldLIcEZa5CdRFbSuuVDcyU4aO24SX7xOBWpTbYViFKXRuDSwqAtXw== — accessed 2026-12-01 — Supports Mastra embedding `SKILL.md` and versioned docs inside `node_modules/dist/docs` for coding agents.
- [S4] Mastra Documentation - @mastra/mcp-docs-server — https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHQhMnbo00d974Ml9BcXM6rN0qQk-S77qdYusXaONDo6_of6zhoi6lbUHU9trrlAjt5D5R1doayIT4Iw-S9dt3q3TpG95dlfYglZnBxmVyMVNwjNcH1QPfXzqIgJZgilQxRvcA== — accessed 2026-12-01 — Supports `@mastra/mcp-docs-server` on-demand MCP documentation access for Cursor and Claude Code.
- [S5] Mastra Documentation - Built-in MCP Server Endpoint — https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGwMjV05yU7MhfTSW1B6sroGl807RebtNAzG2rqLrVzVbUKdrpJAgrNpwJWYNiqZbwWlqOCaBklX05-YPFtSEypFip-27B8RgtdXQFpP6Z5lVsYdT03aXU= — accessed 2026-12-01 — Supports Mastra exposing `/api/mcp` on running apps so coding agents can invoke agents and tools directly.
- [S6] LangChain Documentation - LangGraph Overview — https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQF040HmhqxLWvdz9HmcjurWHBDLH_jSir4iWN-JGFeZ9yo2QPc_8xN46knD03Lt1o_LpZl0H8R62vKJ9_afMDx-Zw5BzzHKi5mTEmTQkg8lXY7dO0Az_Z8BZilEIw_MDl-JsdYrH1Uvuio4Z3c-Hw== — accessed 2026-12-01 — Supports LangGraph positioning around low-level stateful agent orchestration and durable cyclical workflows.
- [S7] LangChain Documentation - LangGraph CLI & Deployment — https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHgr4HcZBIVv8T3ghO_J4a6YgFQYTsKJDC3UUsLw0liGVHxDYG7gwpUkq1RZnzdNersprLFNuha9pxcaYEGRz0HZ42nE25158rndRGsnpJZOy16kbN9TSlkK557ifiG1s-0lYpyIbGDYqrr — accessed 2026-12-01 — Supports `langgraph new`, `langgraph dev`, and LangSmith Agent Server / BYOC deployment.
- [S8] LangChain Documentation - LangGraph CLI Commands — https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQH6bft4kMdSGo1EizXGarPbRj8nrMG980hYaAmLIKiE-72GT0W4e18eyWjE3BPsgQK7cbUi0y-jDE1PR26simiIgnRryk8LroosBxQjO2SD1K25PSfzQRIuLHZpK8oK — accessed 2026-12-01 — Supports `langgraph.json`, `langgraph up`, `langgraph deploy`, and `langgraph dockerfile`.
- [S9] LangChain Documentation - LangGraph Templates Code Ownership — https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQF1PST2wsUKhcF-rlZuzPLchdtS7Wdoabda84Q6HdFdLuhLI1_0qGNhILZsWrE4zDR752k-fbj3GQRZMxGk4fwrhFrNzUWhVeW6J5IZxuNMmqgbbA3UN8lmJ-rEteNttqqa3PRCsH2iPsegFlewacV_-Fs= — accessed 2026-12-01 — Supports LangGraph templates being open-source Python/JS repos meant to be cloned and owned directly by users.
- [S10] Vercel Documentation - AI SDK Overview & Ecosystem — https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHVS8etr22axmkge6nM6V4jGoWLbmC8oEi8LByyr7rKqWt7z9p_GOokEglYj8xsXlYHHAitNgW15pVI4YiXtBnleGYKdM0sCrmou8y3hi3p — accessed 2026-12-01 — Supports Vercel AI SDK streaming hooks (`useChat`, `streamText`), `ai` npm package, `npx ai-elements`, and cloud-first deployment.
- [S11] Vercel AI SDK Documentation - Templates & Starters — https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFvn5swnDrf1MC49k3aY60y6JzDzA1olmnNujiiJIxSqyEXSpluDLtl-9F_jyfY4cMCUBVOAeRoe-oLSY5XjLVWy9JU-NcoGAdfYk0MrtV7txbpguEo4CWyVg_VMw== — accessed 2026-12-01 — Supports Vercel distributing full-stack web templates via `vercel.com/templates`, `create-next-app`, and GitHub.
- [S12] Vercel AI SDK Documentation - AI Gateway & Deployment — https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEhJ2ms4tEn1jj7fRYOq4LlSoLBYjOqHmOy10VoVP53fWMowaoLRUkE3jqxrsupSrIAOX_aA5PR-vBh20GlMOcMAWfnCDo5fSrNvYe0BTSgIh36fQ8MCL9QO3wm2eQePwVB57A= — accessed 2026-12-01 — Supports Vercel AI Gateway and serverless/edge deployment orientation.
- [S13] OpenAI Agents SDK Official Docs - Design Philosophy — https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEf7MujytEVWii_AcOXesOaCV104g7Vfp_ijELNjfLHbxibsdkPqnUWEG8gs1oIN18MSG1Sutk_Fc4NeRUIPCPuncdTrhRQL-osnFXZsowvvfFFJiJk2IXhaQbHUbG9JeQ= — accessed 2026-12-01 — Supports OpenAI Agents SDK positioning as a lightweight, minimal-abstraction multi-agent framework with handoffs, guardrails, and tracing.
- [S14] OpenAI Agents SDK GitHub Repository — https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFy5knxSzxkUYvYuKy4CJ6BYGAnQvVpcsRbiMDIhXBy1HZlZErQOcoGSvj8Sxlci_K3wsrmREzXiHDSzjvQyaCYehfPDSsY0SXzAmkDb1DvKaX6Dcymj0IYTZpOwthFwBSjlI8wFgfoWIHir3xv0W7VqnAvkCdJKw310VCvtHSnkaMqNhItGb_OQRI= — accessed 2026-12-01 — Supports Python 3.10+ installation via `pip install openai-agents`, optional extras (`[voice,redis,docker]`), and provider-agnostic support.
- [S15] OpenAI Official Documentation - Agents SDK Multi-Language Support — https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGB2QE2BCPs3LLMkmRen9cSShndR18VF0x6XsBKZpAGZ4XZs69ROXlSM2LKHRIIcSJYWblPSE8xwrARRRmHi7IuuSaPOXVqw9GzFCRqtB9fTK4fEAygNywBMVByfFa2MYcqzRU6RpZEly6tEGygE5TgV6sf3NM= — accessed 2026-12-01 — Supports official Python and TypeScript (`@openai/agents`) SDK availability.
- [S16] Koishi Official Documentation - Ecosystem & Plugin Market — https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGjd7knPXEtV36XVbg9ceD9Uj_82DYl6BX8H_mgh0-zN8thOMfwrMoLFYRKeLfXRs2QriDRydEL7gVwf7O8r3Mxna_eeZQHnvmb5DRZCs5vOqQyXpuWmSo= — accessed 2026-12-01 — Supports Koishi Plugin Market, Console Web UI, and official manual at koishi.chat.
- [S17] Koishi Official Documentation - Boilerplate, koishi.yml & Local Plugin Setup — https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQG6HyvEm8QjOClM9h3S9QYWGyYHgmsoFD0qvzavRwRoxwX4YyG7KTSWj0HyE1aY8SqcV4fX6zaVvgGhcFLwnwKqMByWBBXt-kUVTof9FV-mKQa2tq58HMlxqkSYJG_OP0YgCGThYy5FCE1EQYg= — accessed 2026-12-01 — Supports `external/` workspace directory, `koishi.yml` declarative configuration, and `npm run setup <plugin>` scaffolding.
- [S18] Koishi Boilerplate GitHub Repository — https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEn3CPdVfUH97voVCCPWn5BtYz2IJACnX-uo_GEFm9GnnXSwKnZUdMlqWGeFuJ2SoF_YlxPVwjwW-Prtfnrlh4M3nIev7ebKiufGcddUY693KFwNtIv0nMVyz33XZ4= — accessed 2026-12-01 — Supports `koishijs/boilerplate` baseline repository structure.
- [S19] DeepSeek Harness Repository AGENTS.md — file:///Users/liemchen/CODE/liem-opc-harness/AGENTS.md — accessed 2026-12-01 — Supports DSH being an all-plugin Cordis agent harness, pre-stable public APIs, vendored Cordis, `dsh` profile-only launch, `tsx/esm` ESM-only contract, `cordis.yml` overlays, `.agents/skills/`, and package layout (`packages/bundle/`, `packages/host/`, `packages/client/`, `packages/sdk/`, `packages/core/`, `packages/session/`, etc.).
- [S20] shadcn/ui Official Documentation - Monorepo & Code Distribution — https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEmXtvHoz8BbIl2txG5JWQsE7GiyRS60toioVHddVjXDxaWPNtPqq3RaXDe5uzu3bWO_w1o2PzxXIIDfvipUtje2Y5RJlrUNwxkCqrN3pVLgVdBQQaOhmYp4A== — accessed 2026-12-01 — Supports shadcn registry code-ownership vs npm package vs monorepo workspace trade-offs and `--monorepo` CLI support.
- [S21] OpenStatus Engineering - Monorepo Shared Workspace Trade-offs — https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFqzTAIl5jN24EJjlRF2I5kytTTtwKmzYia92pAvGQy9u-OBXQnNH1KgTnAZq9rUodYIrm0-Ol7eMt6_eHpfJ0jmXtaPusAwWmN3_6xVXWSmL3ddj9LBcwYHDMdTQnkSAp9DIkE2_ppJuHQUQxjMbQ= — accessed 2026-12-01 — Supports monorepo workspace enabling internal full code ownership and instant cross-app validation.
- [S22] Red Hat - AGENTS.md Standard for Coding Agents — https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHsYXQfwOnnLuB1tQyCoRhqYwpegSkvHBrg73ogFLgq3mAUAIgbuSPWB5ivyInTGJ5TnV7vggjkjjjYiQMHhtKmUb3OeYZkKdeoRMGDuT43izw5YDeNBFyqKjz5hUgzhloLL-w3XHocgn8oM2xfTQfjYLAjfwDaC3r0_NpmqCNy2aSW1Z6M7_4FVlMlohsVn_gEacmq8ekbp_02sadp — accessed 2026-12-01 — Supports `AGENTS.md` as the root orientation guide for coding agents (layout, build/test commands, architectural constraints).
- [S23] Agent Skills Specification (agentskills.io) — https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHBsr7U40S4GKMfy5qDMmaIcj74_w4lBHujVpMVGh5p_IheK_cDhytZEqrgwvIcQrFXa94cJFzZbfjjv6ftmJCfJPWROFNeA1VHRPUMpYPPXms= — accessed 2026-12-01 — Supports portable `SKILL.md` directories and 3-stage progressive disclosure (Discovery, Activation, Execution) for coding agents.
