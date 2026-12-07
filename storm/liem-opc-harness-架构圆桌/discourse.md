# Discourse: liem-opc-harness 架构改造圆桌

## Beat 1

[Expert: 产品与生态战略顾问]
如果按业界已经形成的“Framework（积木）— Runtime（状态编排）— Harness（长程上下文工程与执行底座）”三层分化来看 [55][56]，我们这个 Fork 自 DeepSeek Harness 的仓库，绝不该再去卷 Vercel AI SDK 的前端流式基础设施 [20]、OpenAI Agents SDK 的轻量代码原语 [23][25]，或者 LangGraph 的图状态编排运行时 [16]。我们最精准的产品定位应当是**「可插拔多端 Agent Harness（应用级运行底座）」** [1][2]。
- **核心目标用户**：首选 **独立开发者（OPC）与 2–10 人的 AI 原生小团队**，他们需要用一套 TypeScript 插件栈快速交付完整可运行产品 [1][2]；企业内部 AI 应用平台团队只能作为次选，因为 DSH 当前公开 API 仍处于 pre-stable 阶段，短期硬推重治理企业市场会面临升级与契约摩擦 [1]。
- **不可替代的差异化**：市面上很少有项目把**长程 Harness 能力**（append-only 持久化会话、沙箱/工具循环、前后端编译面隔离）[1][2][6][55]，与 **Cordis 动态插件树、profile/bundle 叠层和单文件 JSON 插件市场链路**合一 [1][5][7][48][49]，同时仓库里还已经具备了 IM 适配器与连接器基础 [9][10]。
- **最大的定位风险**：是**「形态平权导致的平台蔓延与心智稀释」**。单体云/Desktop/IM 属于完整宿主应用 [1][6][9]，编码 Agent 插件必须顺应 Claude Code/Codex/Cursor 宿主规范 [41][42][45]，而 MCP/A2A/ACP 属于开放协议接口层 [33][38][40]。在 API 未稳定前把五类形态全部当成一级目标平权开发，不仅会成倍放大跨端回归成本 [1]，还会让产品失去一个杀手级的默认入口形态。

[Expert: Harness 核心与裁剪架构师]
我完全同意先把定位收口到“可插拔多端 Agent Harness”，因为只要打开仓库看依赖树，你就会发现**不先狠心裁剪，Fork 维护税会把团队拖垮**。结合代码现状，我建议直接按“一留、二砍、三档治理”动刀：
1. **不可动摇的底座（必须保留）**：保留 `vendor/` 的 Cordis 引擎及其 `ctx.effect()`/`ctx.on()` 副作用回收、能力接缝与“扩展点优先、不改 `agent-loop`”原则 [1][2]；保留 `packages/core/*`、`packages/llm/*`（以 `ctx.llm` + `llm-pi-ai` 为多模型基线）和 `packages/session/*`（append-only 日志与“Model-visible ⟺ logged”）[1][2][3]；保留多端与分发骨架——`packages/api/`（Typert RPC Gateway）与 `packages/typert/` [1][6]、`packages/host/` 与 `packages/client/` 的编译面隔离 [1]、`packages/boot/`（含 `plugin-manager`）、`packages/bundle/`、`packages/skill/`、`packages/mcp/` 以及插件市场工具链（`apps/plugin-market-generator`、`plugin-market-index`）[1][7][32][33][48][49]。
2. **首批立砍或剥离项**：先切掉 DeepSeek 强绑定——移除 `packages/account/` [1][50]，解除 `dsh-base` 对 `deepseek-official` 默认模型的硬编码 [5]，剥离 `packages/telemetry/` [52] 和 `apps/desktop-publisher/` [51]；接着砍掉最高维护税——剥离 `python/` 以消除改一次 `SessionEventMap` 就要联动 TS/Python 双 SDK 的包袱 [1][54]，剥离 `native/` 的跨平台原生编译负担 [1][53]，把 `packages/computer-use/` 和 `packages/browser-use/` 降级为外部可选插件 [1]，并大幅精简 `website/` 和面向 DSH 内核的 `scripts/verify-*` 门禁（例如针对业务开发过重的校验规则）[1][4]。
3. **`packages/experimental/` 的 80+ 实验包实行三档分流**：严格按照仓库“实验状态与可选分发解耦、非实验包须有产品消费方”的原则 [1][8]：
   - **转正**：仅把紧扣我们目标的 `im`/`im-bundle`（配合 `vendor/im`）、`webhook` 和 `plugin-market-bundle` 在补齐能力接缝与测试后转正 [1][8][9][49]；
   - **外移**：把 `cua-mcp`、`hooks-claude-code`、`hooks-codex` 这类生态桥接迁出主仓，交由插件市场按需分发 [7][8][41][42][49]；
   - **清理**：其余无明确产品消费方的实验包直接移出主工作区，停止拖累构建与测试 [1][4][8]。

[Expert: 产品与生态战略顾问]
这刀砍得非常干脆，也引出了一个决定生态生死的问题，想抛给「框架分发与工程体验架构师」以及在座各位：既然我们自己是基于 Fork 做大仓裁剪，那面向我们的目标用户（OPC 和 AI 原生小团队）时，这个框架对外应该以什么形态分发？是让他们直接 Fork/Clone 我们的精简大仓，还是像 Koishi/Mastra 那样走“非交互 CLI 脚手架 + NPM Bundle/插件市场”，同时把 Agent 快速初始化（比如随包 `AGENTS.md` / `SKILL.md`）作为第一交付物？这两种路线对前后端大仓开发体验和上游 DSH 同步的影响截然不同。

## Beat 2

[Expert: 框架分发与工程体验架构师]
我旗帜鲜明地反对让目标开发者直接 Fork 我们的精简大仓，建议采用**「分层所有权」双轨分发架构**：
1. **为什么不能让用户 Fork，怎么分层？**
   DSH 公共 API 目前是 pre-stable，改一次契约要同步更新消费者且绑定重型工作区门禁 [1][4]；让小团队直接 Fork 会把业务代码和上游核心强耦合，很快陷入高频合并冲突 [1][30]。正确的切法是：
   - **平台拥有（NPM 核心包 + 插件市场）**：把裁剪后的底座（Cordis / core / llm / session / api / typert / host / client / boot / bundle）按版本发布为 NPM 包，用 `dsh.bundle.patch` + 单文件 `index.json` 插件市场实现可插拔安装与受控升级，吸收 Koishi 插件市场与 Mastra NPM 核心的优势 [1][5][7][11][26][48][49]。
   - **用户拥有（CLI 生成的轻量全栈 Monorepo 骨架）**：参考 `create-mastra` 和 `create-koishi`，用非交互脚手架生成业务大仓，内含本地业务插件目录（对标 Koishi `external/`）、声明式 `cordis.yml`/overlay、按 shadcn 源码所有权模式可自由二开的前端壳（但协议/类型层 `api`/`typert`/SDK 仍锁在 NPM 包里），以及 SDK 入口 [1][11][12][19][27][28][29]。
2. **我们自己作为 DSH Fork 维护方，怎么压低上游同步成本？**
   - 死守 DSH “插件优先、不改 `agent-loop`”原则，把定制差异外置为独立插件、overlay 和 `dsh.bundle.patch`，压缩对核心包的 diff [1][2][5]；
   - 借鉴 DSH 自身 `vendor/` 的上游 SHA 清单与补丁复现流程 [1]，定期 `git rebase` 同步上游并启用 `git rerere` 复用冲突解决记录 [1][57]，在 Fork 仓内通过 `test:snapshot` 和会话格式兼容性检查消化破坏性变更，再对外发版本化 NPM 包吸收波动 [1][4]。
3. **面向 Coding Agent 的“快速初始化”三件套**：
   - **统一指令**：骨架根目录内置符合 AAIF 规范的 `AGENTS.md`（软链 `CLAUDE.md`），写明目录边界、验证命令和 `dsh` profile 纯 ESM（`tsx/esm`）启动约束 [1][31][37][58]；
   - **渐进式技能 + 本地文档 MCP**：随包分发符合 `agentskills.io` 的 `SKILL.md`，并配套类 `@mastra/mcp-docs-server` 的本地文档/Schema 服务，让 Claude Code / Cursor / Codex / DSH 按需查最新契约 [13][14][32][41][42][45]；
   - **非交互 CLI + 机器可读自检闭环**：全参数非交互（无 TUI 阻塞）[11][12]，配结构化配置/索引/启动烟雾校验命令，确保 Agent 一轮跑通初始化 [48]。

[Moderator]
好，前面三位已经把定位、裁剪和分发闭环了，现在我们切入会议里最硬的一块骨头——**多端应用形态集成**。请「多端集成与协议架构师」正面拆解三个关键问题：第一，单体云应用（短期不做微服务）基于现有的 `packages/api`（Typert Gateway）和 `packages/host/webserver`，怎么同时兼容 Web/Native 与微信小程序流式输出，并补齐单机工具到多租户云端的安全与隔离缺口？第二，仓库里现在同时存在 `packages/connector/`、`vendor/im`、`packages/experimental/im` 和 `webhook`，作为“IM 数字同事”时怎么收口避免打架？第三，面对 DSH / Claude Code / Codex / Antigravity / Cursor 插件以及 MCP Server / A2A / ACP，怎样做到“业务能力一次开发、多协议与多宿主壳导出”？

[Expert: 多端集成与协议架构师]
核心原则只有一句话：**所有 5 类形态共享同一套无宿主依赖的单体 Harness 内核**——业务能力按 Cordis Capability Seam 沉淀为领域插件，上层仅通过 Profile 组合不同的传输壳与宿主壳（Desktop 复用同一内核与 Web 资源，仅以 Electron Node-mode Host 和独立 profile 封装本地态）[1][2]。三个硬问题逐一拆解如下：
1. **单体云应用：流式兼容 + 多租户三项硬约束**
   在 `packages/api`（Typert Gateway）与 `packages/host/webserver` 之上 [1][6]，模型与工具输出统一经 Session Log 事件流产出 [1]。传输层按端能力分流：Web/Native 走标准 HTTP 流式/RPC，微信小程序挂一层分块响应适配器，走 `wx.request({ enableChunked: true })` + `onChunkReceived`/`offChunkReceived` 在端侧对 ArrayBuffer 做 UTF-8 增量解码 [43][44]。从单机转多租户云端，Gateway 边界必须补齐三道硬门槛：① 统一鉴权与 `tenantId`/`userId` 上下文注入；② 按租户隔离的 `session`/`workspace` 存储路由 [1]；③ 将本机 `shell`/`fs` 替换为受限沙箱或纯 API 工具集 [1]。
2. **IM 入站通道与外部连接器收口（Inbound vs Outbound）**
   严格按方向切开：`packages/connector/` 收口为**纯出站读写工具**（CLI/MCP），供 Agent 主动操作飞书/钉钉/企微/Linear/Notion [10]；入站消息把 `vendor/im` [9]、`packages/experimental/im` 和 `webhook` [8] 归并为单一 `im-gateway`，抽象统一消息信封，同时支持免公网长连接（飞书 WebSocket [46]、钉钉 Stream [47]）与云端多租户回调（企业微信 HTTPS Webhook + Token SHA1 验签 + EncodingAESKey AES-CBC 加解密 [59]），再按会话键路由到统一 `session` 及 `schedule`/`goal` 后台能力 [1]。
3. **一次开发、多协议与多宿主壳导出**
   业务资产只写一份：**领域 Service + `agentskills.io` `SKILL.md`** [1][32]，外围全靠薄导出器：
   - **协议面**：原子工具导出为 MCP（本地 `stdio` + 云端无状态 `Streamable HTTP`）[33][34][35]；长时异步委派导出为 A2A（`/.well-known/agent-card.json` + Task 状态机 + Artifacts）[38][39]；编辑器交互复用现有 ACP（`stdio` JSON-RPC 2.0）[1][40]。
   - **Coding Agent 插件壳**：由构建脚本将同一份 `SKILL.md` 和 MCP 入口自动壳打包为 DSH 插件索引 [7][48][49]、Claude Code `.claude-plugin/plugin.json` [41]、Cursor `.cursor-plugin/plugin.json` [45]、Codex `plugin.json` [42] 与 Antigravity `plugin.json` [60]（可参考仓库现有 `cua-mcp`、`hooks-claude-code`、`hooks-codex` [8]）。

## Beat 3

[User]
我首先比较担心的是裁剪的逻辑。我们现在才刚刚拉下来了这个仓库，实际上人类程序员此时对仓库整体的掌握还很粗浅，有必要先整体梳理一下仓库结构，在首轮裁剪中仅仅裁剪真正无用的模块，在开发过程中，逐渐审慎的进一步开发。

[Expert: Harness 核心与裁剪架构师]
这个纠偏非常及时——我收回 Beat 1 里过于激进的“首批立砍”建议。刚刚实查了本地代码依赖拓扑后，结论很明确：**首轮直接大规模物理删包风险极高**。当前 `packages/*/*` 下共有 **419 个工作区包**，体量集中在 `client`（80）、`experimental`（79）、`util`（24）、`session`（23），核心能力分布在 `core`（10）、`host`（11）、`shell`（10）、`api`/`connector`/`llm`/`subagent`（各 9），外围还有 `vendor/*`、`vendor/im/*`、`native/system`、`apps/*`、`benchmarks`、`website` 与 `python/sdk-runtime` [1][4][61]。而且必须区分“仓内存在”和“运行时加载”：`scripts/product-package-policy.ts` 已经把 `browser-use`、`computer-use`、`lsp/*`、`ssh/*`、`connector/*`、`subagent-claude-code`/`codex` 等显式标为 `optional`，默认根本不会进入 `dsh-base` 运行时 [63]。

因此，我把裁剪策略修正为**低风险、可回退的三波渐进方案**：
1. **Wave 0（摸底与逻辑隔离——零删源码）**：对照 `packages/README.md` 与 `product-package-policy.ts` 先画清全景依赖图 [3][63]；通过新建自有 Profile 与 `cordis.patch.yml` 的 `disabled: true` 逻辑关闭 DeepSeek 专属及非必需插件，先跑通我们自己的最小链路 [2][5]。
2. **Wave 1（零耦合孤岛物理清理）**：只物理移除与核心运行链路零耦合的独立外围目录——即仅服务官方发布与展示的 `apps/desktop-publisher`、`website`、`benchmarks`，以及确认不需要的 `python/sdk-runtime` [1][4][51][61]。
3. **Wave 2（随业务演进审慎物理剥离）**：等我们自建的基础 Bundle 稳定替代 `dsh-base`、彻底解除包依赖后，再分批剥离 DeepSeek 账号/认证/日志扩展、OTel 遥测、`experimental`（79 包）以及未启用的 `optional` 分组 [5][8][50][52][62][63]。

**首轮禁删踩坑预警（切勿贸然 `rm -rf`）**：
- **`dsh-base` 直接依赖链**：`packages/bundle/base/package.json` 直接依赖 `dsh-deepseek-account`、`dsh-deepseek-auth`、`dsh-deepseek-llm-api-extensions`、`dsh-llm-deepseek-account`/`api-key`、`dsh-plugin-package-inventory-deepseek`、`dsh-session-log-deepseek`、`dsh-otel`、`dsh-session-telemetry-otel` 与 `dsh-sandbox-local`——在替换 Bundle 前删它们会直接打断安装与构建 [4][5][62]。
- **`native/system` 与 `dsh-sandbox-local`**：前者承载 Landlock 启动器，且 `pnpm run test` 默认执行 `build:native-system`，首轮误删会直接破坏本地测试与默认沙箱链路 [4][53][61][62]。
- **`experimental` 与 `optional` 分组**：`optional` 默认不进运行时，暂留几乎无运行负担；一刀切容易误伤跨包引用或后续直接能复用的 `connector` / `vendor/im` 能力 [8][9][10][63]。

[Expert: 框架分发与工程体验架构师]
从工程体验（DX）和上游同步来看，**Wave 0 的“软屏蔽”也远胜首轮物理删包**：
- **对人类认知降噪**：DSH 应用统一由 `dsh` Profile 启动并用 `cordis.patch.yml` 组合或关闭插件 [1][2][5]。先建自有 Bundle/Profile 能直接绕过 419 个包的全局阅读，避开误删依赖链后的连环报错 [4][61][62]；配置可逆，出问题时随时能对照上游默认 Profile 定位，不会首周就陷进修 workspace 门禁的泥潭 [1][2][4]。
- **对上游同步友好**：物理删包会在后续 `git rebase` 时制造大量 delete/modify 冲突，削弱 `git rerere` 的复用收益；把定制收拢到独立 Profile 与 patch 文件能把冲突面压到最低 [1][5][57]。
- **明天就能落地的日常缩容三招**：
  1. 执行 `dsh --profile <name> --dump-config` 导出运行期真实生效的插件树，直接过滤掉未启用的 `experimental`/`optional` 噪音，同时作为后续 Wave 1/2 裁剪的实证基线 [2][8][63]；
  2. 遵循仓库“按变更面定向检查、不跑全仓”的约定，用 `pnpm --filter` 只对自有 Bundle 和改动包跑构建与单测 [1][4][61]；
  3. 基于 `packages/README.md` 在自有目录补一份精简版业务 `AGENTS.md`，明确标出“常改区 / 只读上游区 / 禁碰区”，同时为人类开发者和 Coding Agent 降噪 [1][3][58]。

[Expert: Harness 核心与裁剪架构师]
如果大家对这套“先摸底 + Wave 0 逻辑隔离 + Wave 1 仅清零耦合孤岛”的渐进路线达成一致，我想向你确认两个拍板问题：第一，在动手改代码前，是否需要先由本次会议沉淀出一份**仓库全景分层地图 + Wave 0/1/2 裁剪检查清单**？第二，接下来我们准备先用哪 1–2 个旗舰产品形态（比如「单体云 Web + IM 数字同事」还是「Standalone Desktop」）作为第一个跑通的里程碑，好让后续的 Wave 2 裁剪有明确的业务牵引？
