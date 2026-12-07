# Report Outline: 基于 DeepSeek Harness Fork 改造可拓展多端 Agent 应用开发框架

## 01. 产品市场定位、差异化护城河与目标用户分层
- Slug: `01-positioning-and-users`
- Scope: 阐明业界“Framework — Runtime — Harness”三层栈分化，确立本框架“可插拔多端 Agent Harness（应用级运行底座）”的精准定位；对比 Mastra、LangGraph、Vercel AI SDK、OpenAI Agents SDK 与 Koishi/Cordis 生态，提炼不可替代的差异化交集；明确目标用户分层（首选独立开发者/OPC 与 2–10 人 AI 原生小团队，次选企业内部 AI 平台团队及 pre-stable API 约束）；揭示“五端形态平权”带来的平台蔓延与心智稀释风险，提出区分“旗舰宿主应用”与“薄协议/插件导出面”的策略。

## 02. 仓库全景结构盘点与低风险渐进式裁剪方案
- Slug: `02-repo-inventory-and-progressive-pruning`
- Scope: 【用户重点关切章节——深度展开】完整盘点本仓库（Fork 自 DeepSeek Harness）的真实规模与模块拓扑（`packages/*/*` 419 个工作区包分布、`vendor/*` & `vendor/im/*`、`native/system`、`apps/*`、`benchmarks`、`website`、`python/sdk-runtime`，以及 `scripts/product-package-policy.ts` 对 `optional` 非默认运行时包的显式分类）；界定不可动摇的核心底座（Cordis 微内核、`core`/`llm`/`session`/`api`/`typert`/`host`/`client`/`boot`/`bundle`/`skill`/`mcp` 与插件市场工具链）；系统阐述低风险、可回退的三波渐进裁剪方案（Wave 0 摸底与逻辑隔离零删源码 → Wave 1 零耦合孤岛物理清理 → Wave 2 随业务演进审慎物理剥离，含 `packages/experimental/` 79 包的转正/外移/清理三档治理）；单列“首轮禁删踩坑预警”（`dsh-base` 直接依赖链、`native/system` 与 `pnpm run test`/`dsh-sandbox-local` 耦合、`experimental`/`optional` 跨包风险）及团队明天即可落地的日常缩容与认知降噪手段（`--dump-config`、`pnpm --filter`、业务版 `AGENTS.md`）。

## 03. 分层所有权分发架构、上游 DSH 同步与 Agent 快速初始化
- Slug: `03-distribution-and-agent-dx`
- Scope: 论证为何不应让下游开发者直接 Fork 精简大仓，系统设计“平台拥有（NPM 核心包 + `dsh.bundle.patch` + 单文件 `index.json` 插件市场）vs 用户拥有（非交互 CLI 生成的轻量全栈 pnpm Monorepo 骨架，含本地插件目录、声明式 `cordis.yml`/overlay、shadcn 源码所有权模式前端壳与受控 NPM 协议边界）”的双轨分层所有权架构；详述维护方压低 DSH pre-stable 上游同步成本的工程机制（插件优先不改 `agent-loop`、`vendor/` SHA 清单、`git rebase` + `git rerere`、`test:snapshot` 回归吸收）；给出面向 Claude Code / Cursor / Codex / Antigravity / DSH 等 Coding Agent 的“快速初始化三件套”（AAIF `AGENTS.md` + `agentskills.io` `SKILL.md` 及本地文档 MCP 服务 + 全参数非交互 CLI 与自检闭环）。

## 04. 单体底座向五大应用形态与开放协议（MCP / A2A / ACP）的集成方案
- Slug: `04-multi-surface-and-protocol-integration`
- Scope: 确立“一套无宿主依赖的单体 Harness 内核 + Cordis Capability Seam 领域插件 + Profile 组合宿主/传输壳”的统一分层架构，逐一给出五大产品形态的落地集成设计：① 单体云应用（Web UI / 小程序 / Native App）：基于 `packages/api`（Typert Gateway）与 `packages/host/webserver`、微信小程序 `wx.request({ enableChunked: true })` + `onChunkReceived` ArrayBuffer UTF-8 分块流适配，以及单机转多租户云端的三项硬约束（鉴权与租户上下文注入、租户隔离存储路由、受限沙箱/纯 API 工具替代本机 shell/fs）；② Standalone Desktop App：复用同一内核与打包 Web 资源（Electron Node-mode Host + 独立 `$DSH_HOME/profiles/desktop`）；③ IM Chat Bot / 数字同事 Agent：按 Inbound vs Outbound 彻底收口 `packages/connector/` 与 `im-gateway`（合并 `vendor/im`、`experimental/im`、`webhook`），兼容飞书 WebSocket / 钉钉 Stream 免公网长连接与企业微信 HTTPS Webhook（SHA1 验签 + AES-CBC 加解密），联动 `schedule`/`goal`；④ 编码 Agent 插件生态（DSH / workbuddy / Claude Code / Codex / Antigravity / Cursor）：能力沉淀为“领域 Service + `agentskills.io` `SKILL.md`”并自动壳打包各平台 `plugin.json` 清单；⑤ 开放协议对外暴露：MCP（`stdio` + 无状态 `Streamable HTTP`）、A2A（`/.well-known/agent-card.json` + 异步 Task 状态机 + Artifacts）与 ACP（`stdio` JSON-RPC 2.0）。

## 05. 关键架构权衡、待拍板事项与演进路线
- Slug: `05-architecture-risks-and-next-steps`
- Scope: 汇总本次圆桌暴露的核心架构张力与风险（pre-stable API 稳定性与企业级采用的张力、前端壳源码所有权与 NPM 协议层边界、单体云未来水平扩展时 IM 长连接会话粘性与幂等、未检出公开规范的 `workbuddy` 扩展协议）；整理需要团队拍板的 3–4 项关键决策清单（首选 1–2 个旗舰里程碑形态、Wave 0/1 执行节奏、`client` 前端复用深度）；给出分阶段的务实演进路线图。
