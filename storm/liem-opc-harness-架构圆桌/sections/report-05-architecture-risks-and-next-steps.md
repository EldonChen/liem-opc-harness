## 5. 关键架构权衡、待拍板事项与演进路线

将 DeepSeek Harness（DSH）改造为面向外部开发者与多端形态的应用级运行底座，本质上是在“复用意图完整的生产级 Harness”与“控制 Fork 长期维护税、交付清晰开发体验”之间持续做架构取舍 [1][2]。综合前述定位、裁剪、分发与多端集成方案，本节汇总最核心的四项架构张力与风险、待团队拍板的关键决策清单，以及分阶段的务实演进路线。

### 5.1 核心架构张力与风险汇总

1. **Pre-stable API 稳定性与企业级采用诉求的张力**
   DSH 当前公开 API 明确处于 pre-stable 阶段，契约变更要求同步更新所有消费方，且底层 Cordis 以固定上游 SHA 的源码副本形式 vendoring 于 `vendor/` 目录 [1]。与此同时，TypeScript 与 Python 两套 SDK 均投影核心循环，涉及 `agent-loop`、会话生命周期或 `SessionEventMap` 的改动均需同步维护双端预期输出 [1][54]。这一现状决定了框架短期最契合追求小时级交付完整产品的独立开发者（OPC）与 2–10 人 AI 原生小团队；而企业内部 AI 应用平台团队虽看重多应用共享能力、安全沙箱与私有插件市场，却普遍要求稳定的公共 API、严格语义化版本与平滑升级路径 [1][2]。在尚未建立版本化 NPM 吸收层与私有 Bundle/Registry 治理机制前，若直接面向重治理企业市场推广，或允许下游业务团队直接 Fork 整仓，将把上游高频契约演进直接传导为业务侧的合并冲突与升级摩擦 [1][4][30]。

2. **前端壳源码所有权与 NPM 协议层边界的权衡**
   在分层所有权分发架构下，面向用户的工作区骨架借鉴 shadcn/ui 的源码所有权模式，将前端壳、本地业务插件与声明式 `cordis.yml` 交由应用方直接持有，既保障了前端界面的自由二开与大仓内多端即时联调，也使 Coding Agent 可直接读写本地源码而非穿透 `node_modules` 黑盒 [29][30][31]。但源码复制天然伴随着“上游修复无法自动传播（Propagation Problem）”的维护代价 [29]。鉴于仓库中 `packages/host/` 与 `packages/client/` 在编译面上严格物理隔离（分别由 `tsconfig.host.json` 与 `tsconfig.client.json` 校验），且 Web 卡片要求由原始会话事件与持久化结果元数据派生，前端与底座的耦合边界必须严格收口在 `packages/api/`（Typert RPC Gateway）与协议/类型 NPM 包层面 [1][6]。对于 pre-stable 阶段因协议包演进引发的 Agent 幻觉风险，需通过随包版本化 `SKILL.md` 与本地文档 MCP 服务加以对冲 [13][14][32]。

3. **单体云未来水平扩展时的 IM 长连接会话粘性与幂等风险**
   短期单体云架构将 `vendor/im`、`packages/experimental/im` 与 `webhook` 归并为单一 `im-gateway`，并将入站事件按会话键路由至统一的持久化 `session`（基于 SQLite 且使用单调递增 `SCHEMA_VERSION`）以及 `schedule`/`goal` 后台调度能力 [1][8][9]。其中，飞书 WebSocket 长连接模式对单应用设有 50 个连接上限并由平台集群随机分发事件 [46]，钉钉 Stream 模式同样依赖出站长连接与心跳重连 [47]，而企业微信及公网多租户 SaaS 则依赖 HTTPS Webhook 回调（需独立处理验签与 AES-CBC 加解密）[46][47][59]。当单体云未来向多实例水平扩展演进时，进程内长连接在多副本间的随机事件投递、本地 SQLite 会话存储的多租户与跨节点路由映射，以及 `schedule`/`goal` 在重启恢复与多租户触发下的幂等性均会成为关键瓶颈 [1][46][47]。<!-- gap: 单体云多实例水平扩展阶段，IM 长连接（飞书/钉钉）与 Webhook 回调的跨节点会话粘性、事件重复投递幂等机制，以及 packages/session SQLite 与 packages/schedule、packages/goal 的多租户隔离与分布式调度实现方案尚待源码核查与专项设计 -->

4. **多端形态蔓延与未检出公开规范的 `workbuddy` 扩展协议风险**
   五类目标形态在产品性质上存在本质分层：单体云、Standalone Desktop 与 IM 数字同事属于完整宿主应用，外部编码 Agent 插件需遵循各宿主目录与清单规范，而 MCP、A2A 与 ACP 属于开放协议接口层 [1][6][9][33][38][40][41][42][45]。在核心 API 尚未稳定时追求“五端形态平权”并行推进，不仅会导致产品缺乏聚焦的默认主入口，还会成倍放大跨端回归与维护成本 [1]。此外，尽管主流编码 Agent 生态已围绕 `agentskills.io`（`SKILL.md`）、MCP、`AGENTS.md` 与声明式 `plugin.json` 收敛（覆盖 DSH、Claude Code、Cursor、OpenAI Codex 与 Antigravity）[7][32][33][41][42][45][58][60]，但针对目标清单中的 `workbuddy`，公开渠道未检出官方插件或扩展协议规范文档，存在适配契约未知的交付不确定性。<!-- gap: workbuddy 的插件清单格式、加载机制与扩展协议规范需由团队内部补充一手文档后方能纳入统一壳打包流水线 -->

### 5.2 待团队拍板的关键决策清单

在启动大规模代码改造与物理裁剪前，需由核心团队就以下四项关键决策形成明确结论：

| 序号 | 决策议题 | 可选路径与核心权衡 | 下游架构影响 |
| :--- | :--- | :--- | :--- |
| **D1** | **首选 1–2 个旗舰里程碑形态** | 在“单体云 Web + IM 数字同事”与“Standalone Desktop 本地应用”中选定首批旗舰宿主形态，其余形态降级为共享内核之上的薄导出面 [1][2][6][9]。 | 决定多租户 Gateway 改造、小程序分块流适配器与 `im-gateway` 的投入排期，并为 Wave 2 裁剪提供明确的业务牵引 [1][8][43][63]。 |
| **D2** | **Wave 0 / Wave 1 裁剪与双 SDK 取舍节奏** | 确认在修改业务代码前先沉淀“仓库全景分层地图 + `--dump-config` 运行期插件树基线 + Wave 0/1/2 检查清单” [2][3][8][63]；明确是否物理移除 `python/sdk-runtime` 及是否保留 `packages/sdk/` [1][4][54]。 | 决定首月是否避开 `dsh-base` 依赖链与 `native/system` 测试断裂风险 [4][53][62]，以及后续是否背负 `SessionEventMap` 双语 SDK 同步回归成本 [1][54]。 |
| **D3** | **`packages/client/`（80 包）的前端复用深度** | 路径 A：深度复用现有 `packages/client/` 视图组件并随业务渐进瘦身；路径 B：仅将 `packages/api/` + `packages/typert/` 作为稳定协议底座，面向下游用户提供基于 shadcn 源码所有权模式的轻量独立前端壳 [1][6][29][61]。 | 决定 419 个工作区包中体量最大分组（80 包）的维护边界、前端二开自由度以及跨编译面门禁的改造成本 [1][61]。 |
| **D4** | **`workbuddy` 规范来源与底层待核查项收口** | 明确 `workbuddy` 适配优先级与内部规范提供方，并安排代码核查确认 `host`/`api`/`client` 现有传输协议、`session`/`workspace` 多租户映射、`packages/acp` 与 Zed ACP 对齐度以及 `schedule`/`goal` 持久化调度机制 [1][40]。 | 消除单体云多租户改造、IDE 协议复用与多平台插件壳打包中的黑盒假设 [1][40]。 |

### 5.3 分阶段务实演进路线图

结合团队当前对 419 包大型 Fork 仓库的认知现状，演进应遵循“先逻辑隔离、再孤岛清理、后业务牵引剥离与生态外溢”的三阶段节奏 [1][4][61]：

- **阶段一：Wave 0 摸底、逻辑隔离与认知降噪（零删源码）**
  对照 `packages/README.md`、`pnpm-workspace.yaml` 与 `scripts/product-package-policy.ts` 梳理依赖拓扑全景，区分“仓内存在”与 `optional` 默认不加载模块 [3][61][63]。新建自有 Profile 与 `cordis.patch.yml`，以 `disabled: true` 逻辑屏蔽 DeepSeek 专属与非必需插件，跑通最小自有链路，并执行 `dsh --profile <name> --dump-config` 固化运行期真实插件树基线 [2][5][8][63]。同步落地面向日常开发的缩容手段：以 `pnpm --filter` 按变更子图执行构建与单测，并在自有目录维护精简版业务 `AGENTS.md` 划分“常改区 / 只读上游区 / 禁碰区”，在零删源码的前提下压低认知负担并保留上游对照能力 [1][3][4][58][61]。

- **阶段二：Wave 1 零耦合孤岛清理与旗舰形态端到端闭环**
  仅物理清理与核心运行链路零耦合的外围目录（`apps/desktop-publisher`、`website`、`benchmarks` 以及拍板弃用的 `python/sdk-runtime`），同步更新 `scripts/product-package-policy.ts` 与相关 `verify-*` 门禁，严格禁删 `dsh-base` 直接依赖链及承载 Landlock 启动器与默认测试构建的 `native/system` [1][4][51][53][61][62][63]。围绕已拍板的 1–2 个旗舰形态落地首版闭环：若聚焦单体云与 IM，在 `packages/api` 与 `packages/host/webserver` 边界补齐统一鉴权与租户上下文注入、租户隔离存储路由以及受限沙箱/纯 API 工具替代本机 `shell`/`fs` 三项硬约束 [1][6]，接入微信小程序 `wx.request({ enableChunked: true })` + `onChunkReceived` 分块流适配 [43][44]，并将 `vendor/im`、`experimental/im` 与 `webhook` 收口为统一 `im-gateway`（与纯出站 `packages/connector/` 彻底解耦）[8][9][10][46][47][59]；若聚焦桌面端，则复用同一内核与 Web 资源封装 Electron Node-mode Host 与独立 `$DSH_HOME/profiles/desktop` [2]。

- **阶段三：Wave 2 自建底座剥离、分层分发与多协议生态外溢**
  待自有基础 Bundle 稳定替代 `dsh-base` 并彻底解除直接依赖后，分批物理剥离 DeepSeek 账号/认证/日志扩展、OTel 遥测、未启用的 `optional` 分组，并对 `packages/experimental/`（79 包）完成“转正（`im`/`webhook`/`plugin-market-bundle`补齐接缝与测试）— 外移（`cua-mcp`/`hooks-*` 迁至插件市场）— 清理（无消费方包移出工作区）”三档治理 [1][5][8][9][49][50][52][62][63]。对外建立分层所有权分发链路：平台侧发布版本化核心 NPM 包、`dsh.bundle.patch` 与单文件 `index.json` 插件市场 [1][5][7][48][49]；用户侧交付全参数非交互 CLI 生成轻量 pnpm Monorepo 骨架，内置 AAIF `AGENTS.md`、随包 `agentskills.io` `SKILL.md`、本地文档 MCP 服务与机器可读自检闭环 [11][12][13][14][31][32][37][48][58]。最后，围绕“领域 Service + `SKILL.md`”单一业务资产扩展薄导出面：按需暴露 MCP（`stdio` 与无状态 `Streamable HTTP`）、A2A（`/.well-known/agent-card.json` + Task 状态机 + Artifacts）及 ACP 协议 [1][33][34][35][38][39][40]，自动生成多平台编码 Agent 插件清单 [7][41][42][45][48][49][60]，并基于“插件优先、不改 `agent-loop`”、`git rebase` + `git rerere` 与 `test:snapshot` 建立常态化上游 DSH 同步机制 [1][2][4][57]。
