# Research Notes: repo-core-pruning

Persona: DeepSeek Harness 架构盘点与裁剪评估专家（暖场调研员）
Turns: 2 — Status: complete（注：受 `storm-researcher` 最小权限工具边界限制，本 Lane 仅具备 `search_web` 与 `write_file` 权限、无法直接调用 `read_file`/`run_command` 读取本地工作区文件；本笔记综合了已注入上下文的本地 `AGENTS.md` [S1] 与公开上游仓库 `deepseek-ai/deepseek-harness` 的检索结果 [S2]–[S22]。若本地 Fork 存在尚未提交或偏离上游的定制差异，需由具备本地读文件权限的 Agent 补充核验。）

## Q1: 核心 Harness 底座（Cordis、`core`、`llm`、`session`、`bundle`、`boot`、`skill`、`mcp`）的真实边界是什么？插件市场索引与插件格式（`apps/plugin-market-generator`、`packages/boot/plugin-manager`、`package.json` 的 `dsh` 字段）如何运作？

### 1. 核心 Harness 底座边界与依赖关系
DeepSeek Harness（`dsh`）采用基于 **Cordis** 微内核的“一切皆插件（everything-is-a-plugin）”架构：插件注册全部通过 `ctx.effect()` / `ctx.on()` 进行副作用管理，服务扩展遵循“Service Definition / Service Provider / Consumer”三维能力接缝（capability seam），新行为挂载在扩展点上而非直接修改 `agent-loop` [S1]。

- **Cordis 引擎（`vendor/`）**：仓库将上游 Cordis 以固定 SHA 的源码副本形式 vendoring 在 `vendor/` 下，并重新作用域化发布为 `@deepseek-ai/cordis`；所有 Harness 包均在 `peerDependencies`/`devDependencies` 中声明 `@deepseek-ai/cordis`，工作区内部对 vendor/native 使用 `workspace:~`，对 DSH 包使用 `workspace:*` [S1]。
- **`packages/core/*`（产品 API 主干与执行循环）**：每次应用组合/启动都必需的基础层 [S3]。包含：`agent-loop/`（拉取队列提示词、发起模型请求、流式处理响应与工具执行循环）、`agent/`（`Agent` 接口、活跃注册表与 `ctx.agents` 事件词表）、`system-prompt/`（系统提示词分段拼装与工具 Schema 组装 `ctx.systemPrompt`）、`tools/`（带作用域的工具注册表与守卫执行管道 `ctx.tools`）以及无外部依赖的 `scope/`（`createScope` / `scopeOf` 作用域注册原语）[S3]。
- **`packages/session/*`（持久化会话与事件溯源）**：基于追加式（append-only）`SessionEvent` 日志实现会话存储与状态重建（`ctx.sessions`），遵循“**对模型可见 ⟺ 必须落盘日志**（Model-visible ⟺ logged）”硬性不变量，支撑确定性回放与快照测试 [S1][S3]。`AGENTS.md` 中将 `packages/session/` 标注为持久化会话层，配套 `packages/session-query/`（浏览/搜索/导出），且已发布会话格式通过 `SESSION_FORMAT_VERSION` 与单调递增的 SQLite `SCHEMA_VERSION` 管理演进 [S1]。
- **`packages/llm/*`（模型能力族）**：通过抽象核心服务 `llm/`（`ctx.llm`）统一消息协议、`ContentBlockMap` 与流式块词表，将上层循环与具体模型厂商解耦 [S4]。具体适配器作为独立包可插拔，包括官方适配器 `llm-deepseek/`（支持推理强度、token 上限等）、替代路由适配器 `llm-pi-ai/`，以及辅助包 `llm-retry/`（步边界自动重试）和 `token-meter/`（上下文与请求 token 压力计量）[S4]。
- **`packages/bundle/*`（Profile 插件组合层）**：提供面向不同运行形态的即用型配置补丁包（`dsh.bundle.patch`），覆盖共享底座（`dsh-base`）、`headless`（一次性 CLI 任务模式）、`web` / `web-app`（浏览器 GUI 表面）、`acp` / `acp-app`（仅限自动化的 Agent Client Protocol stdio 表面）以及 `sdk` / `sdk-app`（JSON-RPC stdio 应用表面）[S5][S21]。
- **`packages/boot/*`（应用启动与生命周期治理）**：负责启动编排、包清单解析（`@deepseek-ai/dsh-package-manifest`）、Profile 加载与叠层组合、JSON 校验及运行时数据解析，并执行严格的启动失败即退出策略 [S6]。应用启动规则明确规定仅 `dsh` profile 可启动受支持的 Node 应用，禁止散落的 package bin 或 public SDK argv 逃生口 [S1]。
- **`packages/skill/*` 与 `packages/mcp/*`**：`packages/skill/` 负责技能（Skill）发现与加载，将领域指令与工作流封装为可复用能力 [S1][S2]；`packages/mcp/` 负责外部 Model Context Protocol（MCP）工具接入 [S1]。关于两者的具体包内子目录与依赖图细节，上游公开索引信息有限，建议后续由具备本地读取权限的 Agent 核查本地 `packages/skill/` 与 `packages/mcp/` 下的 `package.json`。

### 2. 插件市场索引与插件格式
DSH 的插件分发与市场体系由三部分解耦构成：

1. **包清单中的 `dsh` 字段与 `dsh.bundle.patch`**：可安装的 DSH Bundle 或第三方插件在其 `package.json` 中声明集成元数据，其中 `dsh.bundle.patch`（或指向配套的 `cordis.patch.yml`）定义该插件挂载到 Profile 层时如何向 Cordis 依赖与插件树注入或修补服务行 [S10]。`cordis.yml` 仅允许在插件 `config` 与 `disabled` 字段中使用 `!!js`（禁止 `!js`），且原生/Web 的裸插件名必须出现在解析清单的 `dependencies` 中 [S1]。
2. **索引格式与校验器（`packages/util/plugin-market-index`）**：`@deepseek-ai/dsh-plugin-market-index` 是一个无运行时依赖的校验库，定义并验证单文件 JSON 插件市场索引（Format 1），负责 Schema 校验、相对图标路径解析、按 SemVer 优先级排序版本 [S8]。其导出的 `marketInstallTarget` 辅助函数将索引中的包名与版本转换为 `pluginManager.installBundle` 所需的精确安装目标字符串：npm 包映射为 `name@version`，Git 源映射为锁定提交哈希的 `git+https://...#<commit>`（支持 `&path:/...` 子目录参数）[S8]。
3. **市场索引生成器（`apps/plugin-market-generator`）**：`@deepseek-ai/dsh-plugin-market-generator` 是一个参考 CLI 工具，读取包含 npm 包名或 Git 仓库 URL 的纯文本列表（如 `--input plugins.txt`），生成标准化的单文件 `index.json`（如 `--output site/index.json --title "Team plugins"`）供团队或自建插件市场托管 [S7]。
4. **运行时插件管理器（`packages/boot/plugin-manager`）**：`@deepseek-ai/dsh-plugin-manager` 位于 `boot/` 层，提供对 Profile 插件的运行时管理控制，包括启用、禁用、Bundle 安装（`installBundle`）与卸载 [S8][S9]。

---

## Q2: 哪些目录/包强绑定 DeepSeek 自身或属于“可裁剪项”？现有 `packages/host`、`packages/client`、`packages/api`、`packages/sdk`、`packages/connector` 的定位与耦合度如何？

### 1. 强绑定 DeepSeek 自身与典型“可裁剪项”盘点
结合本地 `AGENTS.md` 目录清单 [S1] 与上游包定义 [S11]–[S16]，可按绑定程度划分为三类：

- **强绑定 DeepSeek 商业/账号体系（Fork 独立化首裁项）**：
  - `packages/account/`：直接标注为“DeepSeek”账号模块 [S1]，包含 `@deepseek-ai/dsh-deepseek-auth`、客户端元数据推导、认证会话管理、账号模型门控与计费/凭据校验 [S11]。
  - `packages/llm/llm-deepseek/`（可选保留为多模型 Provider 之一，但底层 `ctx.llm` 本身不强绑定 DeepSeek，已有 `llm-pi-ai` 等替代适配器 [S4]）。
  - `apps/desktop-publisher/`：面向 DeepSeek Harness Desktop 官方打包、签名（如 Windows 签名流程 `apps/desktop/windows-signing/`）、Runner 路由与发布前预检的流水线应用 [S1][S13]。
- **高维护成本或重度平台耦合的可选能力（按场景裁剪）**：
  - `packages/experimental/`：官方明确标注为“无产品支持承诺的评估性能力（evaluated capabilities without a product-support commitment）”，默认多处于禁用或隐藏状态（如实验性终端、webworker-runtime 预览夹具、实时共享等）[S1][S12]。
  - `python/` 与 `native/`：`python/` 为 Python SDK/运行时，`native/` 为 `@deepseek-ai/node-addon-system` 源码及按 OS/架构分发的原生二进制辅助工具（如 macOS/Swift 窗口与进程包装器）[S1][S15]。若目标产品仅需纯 Node.js/Web 底座，二者均可整体剥离。
  - `packages/computer-use/` 与 `packages/browser-use/`：分别负责桌面 GUI 交互（依赖本地无障碍树、应用启动及 macOS 签名密钥等）[S1][S22] 与浏览器交互 [S1]，属于重型终端自动化插件，可按产品形态裁剪。
  - `packages/telemetry/`（如 `@deepseek-ai/dsh-otel`）：提供基于 OpenTelemetry 的调用方自控上报通道（`createEventReporter`、`createSessionLogReporter`），本身不强制自动采集或绑定默认身份 [S14]，若不需要 OTLP 遥测可直接裁剪。
- **重型工程治理与文档站设施（按团队规模瘦身）**：
  - `website/`：VitePress 文档站点投影（兼作死链检查）[S1]。
  - `scripts/verify-*` 与 `scripts/product-package-policy.ts`：包含大量严格仓库不变量门禁（如 `verify-md-links.ts`、`verify-package-readme-limitations.ts`、`verify-config-source-ownership.ts`、`verify-no-unknown-casts.ts`、`verify-agent-note-format.ts`、`verify-client-ui-i18n`、`verify-cordis-config`、`verify-empty-catch.ts`、`verify-export-jsdoc`、`verify-doc-budgets` 等）[S1][S16]。裁剪包或重构目录时，必须同步调整 `product-package-policy.ts` 及相关门禁脚本，否则 CI/本地校验会大面积失败 [S1][S16]。

### 2. `host`、`client`、`api`、`sdk`、`connector` 的定位与耦合度
- **`packages/host/`（Node.js 宿主侧）与 `packages/client/`（浏览器前端侧）**：
  - **定位**：`host/` 仅承载服务端/Node 侧能力提供者与 GUI 宿主基础设施（Web 服务、鉴权 Token、本地文件/目录选择器、本地执行运行时等）；`client/` 仅承载浏览器端 Web GUI 模块、UI 组件、视图插件与状态管理 [S1][S17]。
  - **耦合度**：二者在编译面（compiler faces）上**严格物理隔离**，分别由 `tsconfig.host.json` 与 `tsconfig.client.json` 独立聚合检查，不允许单边包混入对端运行时依赖；同时要求 Host 侧 presenter 保持纯函数，Web 卡片直接从原始事件和持久化结果元数据派生 [S1][S17]。
- **`packages/api/`（远程 BFF 与类型图网关）**：
  - **定位**：位于 `host/` 与 `client/` 之间，承载远程 Backend-for-Frontend（BFF）装配、基于 `packages/typert/` 的类型图生成、产物加载以及连接前后端通信的 RPC 网关层 [S1][S18]。
  - **耦合度**：是连接 `host` 与 `client` 的关键协议桥接层；若仅保留 Headless/CLI 或自建前端，可替换或裁剪 `client/`，但保留 Web GUI 时需保留 `api/` + `typert/`。
- **`packages/sdk/`（程序化 JSON-RPC SDK）**：
  - **定位**：提供基于 stdio 的 JSON-RPC SDK 协议层（与 `packages/bundle/sdk` 及 `python/` 下的 `deepseek-harness-sdk` 配合），供外部进程/脚本以编程方式驱动会话 [S1][S20][S21]。
  - **耦合度**：`AGENTS.md` 指出 TypeScript 与 Python 两个 SDK 均“投影”核心循环（`Both SDKs project the loop`），任何对 `agent-loop`、会话生命周期或 `SessionEventMap` 的变更都需同步更新双端 SDK 预期输出 [S1]；因此若不对外提供双语 SDK，剥离 `python/` 或 `packages/sdk/` 可显著降低核心演进的联动成本。
- **`packages/connector/`（第三方平台连接器）**：
  - **定位**：上游仓库中用于归集面向第三方外部平台与协作服务（如 Notion、Linear、飞书 Feishu、企业微信 WeCom、钉钉 DingTalk 等）的应用接入插件 [S19]。（注：本地 `AGENTS.md` 的顶层 `packages/` 布局摘要中未单列 `connector/` 目录 [S1]，本地仓库是否存在该目录或位于其他分组下，需后续由具备本地读取权限的 Agent 实查确认。）
  - **耦合度**：属于典型的外围插件族，通过 Cordis 扩展点接入，与核心 `core/`/`session/`/`boot/` 解耦，适合作为可选插件包按需启用或迁出至独立插件市场分发 [S1][S19]。

---

## Sources
- [S1] liem-opc-harness AGENTS.md — file:///Users/liemchen/CODE/liem-opc-harness/AGENTS.md — accessed 2026-12-01 — 仓库整体布局、Cordis/插件约定、Host/Client 编译面隔离、SDK 联动规则、实验包政策与 verify-* 门禁清单
- [S2] GitHub deepseek-ai/deepseek-harness packages/README.md — https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGyDCvi0KpmdWjHlIQleB-WaJ_2O5tMKi1KYTOqw9N4jIBNECV8BYEygL8rH2ZGYnTbx_KRRzWZ5Yd4l_L6XEpSVNLF1-DF5L6EyaH--u_zFeTmYbQr8Qi68f0pG814qEVD86Q-hDCueu-KOmr9VCLxsqKqvs9aYfxJw8z4RbzsruXBShA= — accessed 2026-12-01 — packages/ 顶层能力族分组映射
- [S3] GitHub deepseek-ai/deepseek-harness packages/core — https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQF2q81_xBSaolq2my-wRHpky1dqh3kXbUGpDS_yxqtWyIFnsL4Yt1EHdx7Poxe6iBP1k0VG34e35OEsY9jyHlctuI5kb861BlA7vyGzDBs9PJvuNFh1rxNTC0LUUCxeQkn7uc02gGENorvWdNG1RHLZ-j18GrHIc9q_ilBE9NJzHwSLb7z0zQG3 — accessed 2026-12-01 — packages/core 下 agent-loop/agent/system-prompt/tools/scope 及 append-only SessionEvent 日志职责
- [S4] GitHub deepseek-ai/deepseek-harness packages/llm — https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEJlIfmKE9DgVlUtPQT0TPGB81lVAHQki4B1B90BG_rSGpY320Q4GpjtcEEl5ZQjT6piDudV38paTMYrtoMDumkQC5FBevylbWWSJFaIJD2LWLJNV2hZANAf_TzEue4r34_Q9d0XOU5LAxH8mzu3-tFvkpDHXjzqxPI4zKIxXX86fE7YyIqVCE= — accessed 2026-12-01 — packages/llm 下 ctx.llm、llm-deepseek、llm-pi-ai、llm-retry 与 token-meter 分工
- [S5] GitHub deepseek-ai/deepseek-harness packages/bundle — https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQH_PUgQvSq71gBjvFM4imb4g5JXjod8vNGcisaz-FsTudAP_Oh1aPJGhOXP4JLoHwetMJXUKEI-Hfd-wUp_9dKpIUitd1XNCB8Vi6Zuh5UidhUE97UnFGOi9DPpWsK3xhrFq6_dQv9KYz4N68jH4QkCrGYbTng1Tm3d4hqGL0G9pIrDba6yYGVoqN9e — accessed 2026-12-01 — packages/bundle 的 dsh.bundle.patch 组合与多形态 profile 装配
- [S6] GitHub deepseek-ai/deepseek-harness packages/boot — https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHWojA5OzF2NIpsgh9lkhfzWasnBqXE8MdB6StzM0l9a72nmIM2jKzSq9jxlwr_XBIDSFgzPPxK8-RRcWB4XgzbGcoujaqF9wEJ3D10Z3MBidvW341ucEmvgF7oMw1s5kTH5gzihf5YOGH-HxE2z7AhQsOnrnzFzgQSRNEgsEuzmeHu12GQ9B7IjDl9q88c-SKQ1w== — accessed 2026-12-01 — packages/boot 启动序列、dsh-package-manifest 与多模式初始化
- [S7] GitHub deepseek-ai/deepseek-harness apps/plugin-market-generator — https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHIwOSSFXqbJ-xsZLRiwEJ_hUd2xAOl7WdteQqU562_3YxaFfgzRWB2c0v8aRz7HlBzJPPguI5kLq-E7spoWDERqOmTka2kSve4rqxMTjwcp2uIfjtfFVjhEvW9OXpzUX-2Fz5nLX0KAA0JLfFy6AJbvoksnHmeor78dTKwE4psTapdgrEA6iUwLHcEXu9U75p6QQ== — accessed 2026-12-01 — plugin-market-generator CLI 用法与 index.json 生成机制
- [S8] GitHub deepseek-ai/deepseek-harness packages/util/plugin-market-index — https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHXy30AvsH0RS3HxxE1GGqR9fO4NVxGh9aJC3Xb-OXgJ0W5WD7cZdJfTiGnNEfsLAR5IymLy7yt_O_SS2jMX55HVXUuudhga0X7G8dpo2W2pGKZkHO5x91nBPEWmUgvFhPRvIcNkuQu0qgoVueeKuTTs9sbooZTClwn512kxuHeSvCUzEC9G2RH9h4SK4EG345To5JWuvlX-eVeFeE= — accessed 2026-12-01 — Format 1 单文件市场索引校验器及 marketInstallTarget 转换规则
- [S9] GitHub deepseek-ai/deepseek-harness packages/boot/plugin-manager — https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQECklxqSveFSAMz-JPT6oGB9MbH69uSqWpu1IYguVW3JX82hNbrG81kk_XDWXNEg3XP-xqN5RY9l2s4Fs2LmlgW79QHbS0sBia0HleJH2Hjf-j7sn7BAMn3mwaVOaNEd9EME-9HQNEcKJfki9XGb80kYTrYDrW_iYNp_zrgjLSfZZg4oww6VPaaaSJWjhNDfZANq8VWNabfUQ== — accessed 2026-12-01 — plugin-manager 运行时启用、禁用与 Bundle 安装卸载职责
- [S10] GitHub deepseek-ai/deepseek-harness dsh.bundle.patch manifest — https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHPgb7Mnipxzsetk0jWXbR4DBvR7L3ZIb_mrgtiQ3YJh6WBtEKMcVa4EVMK1Oc7q99JmCXgkEOXq9w-C5MfOLeRbpzwHccace5E7L1SMIiMRxvojdd0Mm_NgRLvGvvzx7vUDNFYmUa6UNPYvqqyfw5c-Ahsl1g= — accessed 2026-12-01 — package.json 中 dsh.bundle.patch 与 cordis.patch.yml 声明格式
- [S11] GitHub deepseek-ai/deepseek-harness packages/account — https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQF9BYT5Wcc8Oqg37Pf4x7eTZb03xxxcqurh5Sj_-yZDI1i_LuuWu9bmgDxrEhwMHHPE0ZS1TD4vHQGetRd6-2OHrBGqfx8QygSjQlM7ynAHVIYkIb7fYQL4oKk2HRCXKwCAtH8E8SrvFB-FEEiqsaALUtwSqZs0daPfRhI8jGh0WTKLo8TXAPUyebotpaNHRKIPI6crowl1SY3WYd_1 — accessed 2026-12-01 — packages/account 下 DeepSeek 认证、模型门控与计费凭据校验
- [S12] GitHub deepseek-ai/deepseek-harness packages/experimental — https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEAWlCT4iIqRZHnkr6kYsvPfU3Ixhx3ZaHsS4U_Pe9PgGFuOhBzlEZ_DpT2LEcrdrTbLlpJc3J60konqfVtvia9s3qQj3ukSr8bxIeuFF3q6K2o3hoin3XPPJ4L05IAsr4KMt3ztasfgC0_W6thfjjbRRUJChy79Tt1qTqdVe9Sakgpzf6rsEjLM7GxYcnWpuuyqy59FUdmi1hxEwU0XpT2-A== — accessed 2026-12-01 — packages/experimental 默认禁用的实验性插件特性
- [S13] GitHub deepseek-ai/deepseek-harness apps/desktop-publisher — https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGbdPlVYiUM4xHkRUkRKZqN2L1MEnna1zanj865B33FrWOwUmBKjjlSmuBFFWgtPB3Ulhp-tOa6YAx7W2TeQvULi3E2mPA2WBq7qVMg32E041tRicTExmMgxBdbnEtEezaPlkWGyqxO3JxvLRMrfpE4NhhQunUCulXV-4JynZQbMHqSLec5E0bRD5LvLRA9Aki0Rg== — accessed 2026-12-01 — apps/desktop-publisher 桌面端打包与发布流水线定位
- [S14] GitHub deepseek-ai/deepseek-harness packages/telemetry — https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGZTexbp11oJwnIAQn6zv5u0lMQzeq0BLLp6nbh_FRqtIfA8fmIahptVdG9huxJjvm0s6FPdgQf0jDskl5tlDNliCFuR85U_2BGtmCyNEv7u4cV5rcx_0Zdu4hAVndxZKjHONjfsDN37hb78aBz3kFqzyp9RKPIuQDGnMJ4l0U-OxbJtM5TGWACAapRW2-mckDf — accessed 2026-12-01 — packages/telemetry（@deepseek-ai/dsh-otel）OpenTelemetry 可选上报通道
- [S15] GitHub deepseek-ai/deepseek-harness native/README.md — https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGBU2eS8gPYjk_o8VheQ7mXqFgcwHYkPtO8ZcG3V_GirnTX1GLfXY7h3fkqqyTlBxDGSSh031AlQ8w6f6xu2IaQzgXYW6Qb2E7vJ0CGAqaxBZWJpSQrniHZwBoMpt76RyIpCAF-DrCWXnF8vCDaGH-88Twa28nkUFKZ3BIgV3xQSYN2oEw= — accessed 2026-12-01 — native/ 平台原生二进制与 Node Addon System 定位
- [S16] GitHub deepseek-ai/deepseek-harness scripts/verify-* gates — https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQExTANvJpVvPr0zzh-pigd4HRgrSnvOrsC_6w4hmipjIeGDkYM2o30FQasL7PUayrBRmFU88zSbjMHwgQTXc88g_Oz3pylz4CHEOEEbFdXSSXs2WWu8SznCbNrCEjTRFvmTuh35fOzSGDtiN5WS4UPQm8G3KrFZ5eDcbJRwFC9T4wDJcSW-tyc4kA9qS593dmNEGbCrcGDbdJwz8r4N — accessed 2026-12-01 — scripts/verify-* 自动化仓库质量与结构门禁说明
- [S17] GitHub deepseek-ai/deepseek-harness packages/host & packages/client — https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEqPBJSRBkH1EoEeeddJsnR8msX9sJAfTeWhk01J7hr6VfUP-78IiTLrXUJWVYMasZBeGNEKDK1tgV6PD5VVk0jUGSX2ayE5puU29b7gJhVvGq0mKzHQLEX-gdmBj-k2gUQMwBB3dv5s8I93S7hKaeUpcRD6HToRQFheUqyu5z72pz2Z9qZo-haP-WK1a5Y4k6LJZn2HRtiQgrAXbmsbY8ks1F0siilYKS2n4bhlzoNgtsoqjXpM0vEJ1jknKA6m-FD — accessed 2026-12-01 — host/ 与 client/ 严格单边职责与编译面隔离
- [S18] GitHub deepseek-ai/deepseek-harness packages/api — https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFlZr0l1W-YYR5v-13eMwB_Xr-GlXPpl-tDKEuNpMvalbTqFtiU6bKrTjpCZM7bAjf4Hi5Zel7I73w4maaeDSoIEjyXy4L-sOdiOV-ym78OdDQYkS3ofJ5l2HBJowV1CKfVQkaNKV2GqFhNsGeIEpENFhbGGD22csPllnTBXQcaTaxQrdY= — accessed 2026-12-01 — packages/api 远程 BFF、typert 类型图与 RPC 网关定位
- [S19] GitHub deepseek-ai/deepseek-harness packages/connector — https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHeB1lSgyrPsgvJt1tJP6ScbUH6dOHky7oSxNMyv-_N3R-p9Aa-CNg_KN9GqZCGe9vebOzWUCkDlLy_79mxh1tJ40mufHbcQd3rYKGWx0OwQRfLncEzVMqdm-dAWT9PAndaWgp94b_UMFrbaDusdkrtyvuJiY2nGrLGtI64vGzEPFItJSte8SwCkOLPvoqBfjg= — accessed 2026-12-01 — packages/connector 第三方平台（Notion/Linear/飞书/企微/钉钉）集成插件族
- [S20] PyPI deepseek-harness-sdk — https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQF9Wbnz6IXsT4oHRKAwv1zJIFlKKKc45iX3E6WGvnNIOCwOglEGQ7_RCYb7gtPHw9clQKVfDTJyNu5Ul1jgh66M-B95EjkU54HYjgP-iL-LDesb5FAO1VAkemnF2YQswg2QYvTf — accessed 2026-12-01 — Python SDK 基于 JSON-RPC stdio 驱动 Harness 的方式
- [S21] GitHub deepseek-ai/deepseek-harness packages/bundle profiles — https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEPDjimSv6p_l003_5GM3GKtAu6ETP_kmD6LnH3NOt4MlfYqwX40IKsLh_PrC9HySqU1bPEVRNwj9TzGXbkLN7JgI7co3CFmlnrnAdQ6tRtn5JhQQr2sG2vhGmjJFQucI13uPz1RWqxb5YUC6RkrYwNX3PD8hPYWfNrBiN9jE5oe_bU895dmG6Jk66r — accessed 2026-12-01 — headless/web/acp/sdk 四大应用 Profile 的职责边界
- [S22] GitHub deepseek-ai/deepseek-harness computer-use — https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEurzrvtUGGHEaiqgVUesFocndoYFGgG2vYqxX7rB4ULwVniI8t7f236wzLBnBGIFeDtogBBP09cbTeR9fEjws2Abg4EW5vlyNX2ZPJw_0AfvIgsmlP6sRdDHywIvchY757SQ6GEo111q-yGYWiV812Y70lG3mqSyoRtcwEA5si88lD82SWxOCLAJaVsq-jhg7-ZNIQA4pnWZENBEKWwQ== — accessed 2026-12-01 — computer-use 桌面无障碍树与本地应用自动化插件定位
