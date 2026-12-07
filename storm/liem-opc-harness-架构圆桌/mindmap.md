# Mind Map: liem-opc-harness 架构改造圆桌

## 1. 产品市场定位与目标用户群体
- 行业三层栈定位：区分 Framework（积木）、Runtime（状态编排）与 Harness（长程上下文工程与执行底座）[55][56]；本框架精准定位于“可插拔多端 Agent Harness（应用级运行底座）” [1][2][55][56]
- 差异化护城河：将长程 Harness 能力（append-only 持久化会话、沙箱/工具循环、前后端编译面隔离）[1][2][6][55] 与 Cordis 动态插件树、profile/bundle 叠层及单文件 JSON 插件市场链路合一 [1][5][7][48][49]，并原生具备 IM 适配器与连接器基础 [9][10]
- 目标用户分层：首选独立开发者（OPC）与 2–10 人 AI 原生小团队 [1][2]；次选企业内部 AI 应用平台团队（受限于 DSH 当前公开 API 处于 pre-stable，短期不宜主打重治理企业市场）[1]
- 核心定位风险：警惕“五端形态平权”导致的平台蔓延与心智稀释——完整宿主（单体云/Desktop/IM）、外部编码 Agent 插件与开放协议接口（MCP/A2A/ACP）性质不同，需区分旗舰主入口与薄导出面 [1][6][9][33][38][40][41][42][45]

## 2. 框架分发形式与 Agent 快速初始化
- 否定直接让用户 Fork：DSH 公共 API 为 pre-stable 且绑定重型多包门禁，直接 Fork 会将业务代码与上游核心强耦合导致高频冲突 [1][4][30]
- 分层所有权双轨分发：
  - 平台拥有（NPM 核心包 + 插件市场）：裁剪后的底座以版本化 NPM 包发布，配合 `dsh.bundle.patch` 与单文件 `index.json` 市场索引实现受控升级 [1][5][7][11][26][48][49]
  - 用户拥有（CLI 生成的轻量全栈 Monorepo 骨架）：非交互脚手架生成本地业务插件目录（对标 Koishi `external/`）、声明式 `cordis.yml`/overlay、shadcn 源码所有权模式的前端壳（协议/类型层 `api`/`typert`/SDK 保持 NPM 包边界）及 SDK 入口 [1][11][12][19][27][28][29]
- 维护方上游 DSH 同步策略：坚持“插件优先、不改 `agent-loop`”压缩 diff [1][2][5]；借鉴 `vendor/` SHA 清单，定期 `git rebase` + `git rerere` 复用冲突记录 [1][57]，Wave 0 优先通过独立 Profile/patch 软屏蔽以减少 delete/modify 冲突 [1][5][57]
- 日常开发缩容与认知降噪：`dsh --profile <name> --dump-config` 导出真实生效插件树作为实证基线 [2][8][63]；`pnpm --filter` 按子图构建与单测 [1][4][61]；维护精简业务版 `AGENTS.md` 划分“常改区 / 只读上游区 / 禁碰区” [1][3][58]
- Agent-First 快速初始化三件套：AAIF 规范 `AGENTS.md`（软链 `CLAUDE.md`，明确 `dsh` profile 与 `tsx/esm` 约束）[1][31][37][58] + 随包 `agentskills.io` `SKILL.md` 及本地文档 MCP 服务 [13][14][32][41][42][45] + 全参数非交互 CLI 与机器可读自检闭环 [11][12][48]

## 3. Harness 底座复用与渐进式裁剪（修正版）
- 仓库真实规模盘点：`packages/*/*` 共 419 个工作区包，体量集中在 `client`（80）、`experimental`（79）、`util`（24）、`session`（23），核心与能力分布在 `core`（10）、`host`（11）、`shell`（10）、`api`/`connector`/`llm`/`subagent`（各 9）[1][4][61]；`scripts/product-package-policy.ts` 已显式标记 `optional` 非默认运行时包（如 `browser-use`、`computer-use`、`lsp/*`、`ssh/*`、`connector/*`）[63]
- 不可动摇的核心底座：Cordis 引擎（`vendor/`）及 `ctx.effect()`/`ctx.on()` 与能力接缝 [1][2]；`packages/core/*`、`packages/llm/*`（`ctx.llm` + `llm-pi-ai`）、`packages/session/*`（append-only 日志）[1][2][3]；`packages/api/` + `packages/typert/` [1][6]、`packages/host/` 与 `packages/client/` 编译面隔离 [1]；`packages/boot/`（含 `plugin-manager`）、`packages/bundle/`、`packages/skill/`、`packages/mcp/` 及插件市场工具链 [1][7][32][33][48][49]
- 三波渐进裁剪路线（替代首轮激进删包）：
  - Wave 0（摸底与逻辑隔离——零删源码）：先梳理依赖全景，用自定义 Profile + `cordis.patch.yml` 的 `disabled: true` 逻辑关闭 DeepSeek 专属及非必需插件，先跑通最小自有链路 [2][3][5][63]
  - Wave 1（零耦合孤岛物理清理）：仅物理移除无核心依赖的独立外围目录（`apps/desktop-publisher`、`website`、`benchmarks`、确认不需要的 `python/sdk-runtime`）[1][4][51][61]
  - Wave 2（随业务演进审慎物理剥离）：待自建基础 Bundle 替代 `dsh-base` 并解除依赖后，再分批剥离 DeepSeek 账号/认证/日志扩展、OTel、`experimental`（79 包，其中精选转正 `im`/`webhook`/`plugin-market-bundle`、外移 `cua-mcp`/`hooks-*`）及未启用 `optional` 分组 [5][8][9][50][52][62][63]
- 首轮禁删踩坑预警：
  - `dsh-base` 直接依赖链（`packages/bundle/base/package.json` 直接依赖 `dsh-deepseek-account`/`auth`/`llm-api-extensions`、`dsh-otel`、`dsh-sandbox-local` 等，未替换 Bundle 前删包会断安装/构建）[4][5][62]
  - `native/system` 与 `dsh-sandbox-local`（承载 Landlock 启动器，且 `pnpm run test` 默认执行 `build:native-system`）[4][53][61][62]
  - `experimental` 与 `optional` 分组（默认不入运行时，盲目一刀切易误伤跨包引用或 `connector`/`vendor/im`）[8][9][10][63]

## 4. 多端应用形态集成方案
- 统一分层底座：业务能力按 Cordis Capability Seam 沉淀为无宿主依赖的领域插件，上层仅通过 Profile 组合不同宿主壳与传输壳 [1][2]
- 单体云应用（Web UI / 小程序 / Native App）：基于 `packages/api` + `packages/host/webserver` 统一经 Session Log 事件流输出 [1][6]；Web/Native 走标准 HTTP 流式/RPC，微信小程序通过分块适配器对接 `wx.request({ enableChunked: true })` + `onChunkReceived`（ArrayBuffer UTF-8 增量解码）[43][44]；Gateway 边界补齐三项多租户硬约束（统一鉴权与 `tenantId`/`userId` 注入、租户隔离 `session`/`workspace` 路由、本机 `shell`/`fs` 替换为受限沙箱或纯 API 工具集）[1]
- Standalone Desktop App：复用同一内核与打包 Web 资源，仅以 Electron Node-mode Host 与独立 `$DSH_HOME/profiles/desktop` 封装本地态 [2]
- IM Chat Bot / 数字同事 Agent（Inbound vs Outbound 收口）：`packages/connector/` 收口为纯出站读写工具（CLI/MCP）[10]；`vendor/im`、`packages/experimental/im` 与 `webhook` 归并为单一 `im-gateway` [8][9]，统一消息信封并兼容免公网长连接（飞书 WebSocket [46]、钉钉 Stream [47]）与云端多租户回调（企微 HTTPS Webhook + SHA1 验签 + AES-CBC 加解密 [59]），路由至统一 `session` 与 `schedule`/`goal` 后台能力 [1]
- 一次开发、多协议与编码 Agent 壳导出：业务沉淀为“领域 Service + `agentskills.io` `SKILL.md`”[1][32]；协议面分别导出 MCP（`stdio` + 无状态 `Streamable HTTP`）[33][34][35]、A2A（`/.well-known/agent-card.json` + Task 状态机 + Artifacts）[38][39] 与现有 ACP（`stdio` JSON-RPC 2.0）[1][40]；插件壳由构建脚本统一生成 DSH 索引 [7][48][49]、Claude Code `.claude-plugin/plugin.json` [41]、Cursor `.cursor-plugin/plugin.json` [45]、Codex `plugin.json` [42] 与 Antigravity `plugin.json` [60]
