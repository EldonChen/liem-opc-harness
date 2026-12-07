## 2. 仓库全景结构盘点与低风险渐进式裁剪方案

基于 DeepSeek Harness（DSH）Fork 开展二次开发时，首要工程前提是准确掌握仓库的真实规模、依赖拓扑与运行时边界 [1][4][61]。在尚未建立完整的依赖视图前直接大规模物理删包，极易触发工作区安装断裂、本地测试失败以及后续上游同步时的大量冲突 [4][5][57][62]。因此，仓库整理应先完成全景盘点与核心底座定界，再通过“逻辑隔离先行、零耦合孤岛跟进、随业务演进物理剥离”的三波渐进策略稳妥推进 [2][3][5][63]。

### 2.1 仓库真实规模与模块拓扑全景

对本仓库工作区配置与目录结构的实查表明，仅 `packages/*/*` 目录下即包含 **419 个工作区包**，同时外围还分布着 vendored 依赖、原生扩展、独立应用、文档站点、性能基准与 Python 运行时等目录 [1][4][61]。其整体拓扑与体量分布如下表所示：

| 层级 / 目录 | 规模与代表性分组 | 核心定位与现状说明 |
| :--- | :--- | :--- |
| **`packages/*/*`（体量集中区）** | `client`（80）、`experimental`（79）、`util`（24）、`session`（23） [1][4][61] | 前端 UI 组件与状态、实验性能力孵化、零依赖通用工具及持久化会话实现占据了工作区包数量的主要份额 [1][3][8][61]。 |
| **`packages/*/*`（核心与能力骨干）** | `host`（11）、`core`（10）、`shell`（10）、`api`（9）、`connector`（9）、`llm`（9）、`subagent`（9）及 `boot`/`bundle`/`typert`/`skill`/`mcp` 等分组 [1][3][4][61] | 承载 Agent 循环、模型抽象、命令执行、远程网关、外部连接器、子代理编排、启动与组合等运行时骨架 [1][2][3][6][10]。 |
| **`vendor/*` 与 `vendor/im/*`** | vendored Cordis 引擎与 IM 适配器源码 [1][9][61] | 锁定上游源码副本并维护上游 SHA 清单；`vendor/im/*` 提供既有 IM 渠道适配基础 [1][9]。 |
| **`native/system`** | `@deepseek-ai/node-addon-system` 原生扩展 [1][53][61] | 承载 Landlock 沙箱启动器，并与本地默认测试链路绑定 [4][53][61]。 |
| **`apps/*`** | 含 `apps/plugin-market-generator`、`apps/desktop-publisher` 等应用 [7][51][61] | 混合了可复用的插件市场索引生成器与仅服务 DSH 官方发版的桌面发布器 [7][51]。 |
| **外围独立目录** | `benchmarks`、`website`、`python/sdk-runtime` [1][4][54][61] | 分别对应仓库级性能门禁、VitePress 文档站点投影以及 Python SDK 与运行时 [1][4][54]。 |

在评估裁剪范围时，必须严格区分**“仓内存在”**与**“运行时加载”**两个概念 [63]。仓库中的 `scripts/product-package-policy.ts` 已对非默认运行时包建立了显式分类机制：将 `browser-use`、`computer-use`、`lsp/*`、`ssh/*`、`connector/*`、`subagent-claude-code`/`codex` 等能力明确标记为 `optional`，这些包在默认情况下并不会进入 `dsh-base` 运行时 [63]。同样，`packages/experimental/` 遵循“实验状态与可选分发解耦、非实验包须有产品消费方”的治理原则，实验包默认亦不构成核心运行时的必选依赖 [1][8]。这意味着 419 个工作区包并不等同于运行期全部加载的体积与复杂度，暂留未启用的 `optional` 与 `experimental` 包几乎不带来运行期负担 [8][63]。

### 2.2 不可动摇的核心底座边界

无论上层业务形态如何演进，以下四层能力共同构成可插拔多端 Agent Harness 的最小不可动摇底座，在任何裁剪阶段均应完整保留并维持其核心契约 [1][2]：

1. **微内核与扩展法则（`vendor/` Cordis 引擎）**：完整保留 vendored Cordis 引擎及其 `ctx.effect()` / `ctx.on()` 副作用自动回收机制、服务定义/提供方/消费方三元能力接缝（Capability Seam），以及“扩展点优先、不直接修改 `agent-loop`”的插件化架构约束 [1][2]。
2. **核心执行与持久化会话层（`core` / `llm` / `session`）**：保留 `packages/core/*` 的 Agent 与会话核心接口、`packages/llm/*`（以 `ctx.llm` 配合 `llm-pi-ai` 作为多模型接入基线），以及 `packages/session/*` 的 append-only 持久化日志与“Model-visible ⟺ logged”可重放原则 [1][2][3]。
3. **远程网关与前后端编译面隔离层（`api` / `typert` / `host` / `client`）**：保留 `packages/api/`（Typert RPC Gateway）与 `packages/typert/` 的类型图与远程接口层 [1][6]，同时保留 `packages/host/` 与 `packages/client/` 显式分离的 Host/Client 编译面架构，为多端复用与前端壳演进提供清晰边界 [1]。
4. **启动组合、协议与插件生态工具链（`boot` / `bundle` / `skill` / `mcp` 及市场工具链）**：保留 `packages/boot/`（含 `plugin-manager`）、`packages/bundle/` 的声明式 Profile 与 Bundle 叠层能力，保留 `packages/skill/` 与 `packages/mcp/` 的开放技能与工具协议底座，以及 `apps/plugin-market-generator` 与 `packages/util/plugin-market-index` 组成的单文件 JSON 插件市场生成与校验链路 [1][5][7][32][33][48][49]。

### 2.3 低风险、可回退的三波渐进裁剪方案

针对 Fork 初期团队对 419 个包依赖关系掌握尚浅的现实，若在首轮直接采取“立砍深层包”的激进策略，不仅容易因隐藏的直接依赖链导致安装和构建中断，还会在后续向上游 DSH 执行 `git rebase` 时制造大量 delete/modify 冲突，削弱 `git rerere` 对冲突解决记录的复用收益 [1][4][5][57][62]。更稳妥的工程路径是执行**可观测、可回退的三波渐进裁剪方案** [2][5][63]：

| 阶段 | 核心目标 | 源码变更方式 | 关键动作与前置条件 |
| :--- | :--- | :--- | :--- |
| **Wave 0：摸底与逻辑隔离** | 厘清全景依赖，跑通最小自有业务链路 | **零删源码**（纯配置/Profile 软屏蔽） | 对照 `packages/README.md` 与 `scripts/product-package-policy.ts` 绘制依赖全景 [3][63]；新建自有 Profile，在 `cordis.patch.yml` 中通过 `disabled: true` 逻辑关闭 DeepSeek 专属及非必需插件 [2][5]。 |
| **Wave 1：零耦合孤岛物理清理** | 消除明确无用的外围目录与双端维护税 | **仅清理零耦合外围目录** | 物理移除仅服务官方发布与展示的 `apps/desktop-publisher`、`website`、`benchmarks`，以及确认不需要的 `python/sdk-runtime`（同步解除修改 `SessionEventMap` 时联动 TypeScript 与 Python 双 SDK 的维护包袱）[1][4][51][54][61]。 |
| **Wave 2：随业务演进审慎物理剥离** | 解耦上游品牌绑定并精简工作区体量 | **解除依赖后分批物理剥离** | **硬前置条件**：自建基础 Bundle 已稳定替代 `dsh-base` 并彻底解除包依赖 [5][62]。随后分批剥离 DeepSeek 账号/认证/日志扩展、OTel 遥测、未启用 `optional` 分组、`packages/experimental/` 79 包三档治理对象，以及面向 DSH 内核过重的 `scripts/verify-*` 校验规则 [1][4][5][8][50][52][62][63]。 |

#### Wave 0 的工程价值

DSH 应用统一由 `dsh` Profile 启动并通过 `cordis.patch.yml` 组合或关闭插件 [1][2][5]。在 Wave 0 阶段坚持零删源码、以独立 Profile 与 patch 文件实现逻辑隔离，具备三项直接收益：第一，开发者无需在首周通读 419 个包，即可绕开误删依赖链后的连环报错 [4][61][62]；第二，配置完全可逆，排查故障时可随时对照上游默认 Profile 定位问题，避免过早陷入修复工作区门禁的消耗 [1][2][4]；第三，所有定制收拢在独立 Profile 与 patch 文件中，能将上游同步时的冲突面压至最低 [1][5][57]。

#### Wave 2 中的深层解耦与 `packages/experimental/` 79 包三档治理

进入 Wave 2 时，在自建基础 Bundle 替代 `dsh-base` 并解除 `deepseek-official` 默认模型硬编码之后，再有序移除 `packages/account/` 等 DeepSeek 专属绑定与 `packages/telemetry/` 等遥测包，并将 `packages/computer-use/`、`packages/browser-use/` 等重交互能力保持或降级为按需加载的外部可选插件 [1][5][50][52][62][63]。同时，可结合自有研发流程逐步精简原仓库中针对 DSH 内核设计的过重 `scripts/verify-*` 门禁规则 [1][4]。

对于体量庞大的 `packages/experimental/`（79 个工作区包），应依据“非实验包须有明确产品消费方、实验状态与可选分发解耦”的原则，实施**转正、外移、清理**三档分流治理 [1][8][61]：

| 治理档位 | 目标包范围 | 落地标准与去向 |
| :--- | :--- | :--- |
| **转正** | `im` / `im-bundle`（配合 `vendor/im`）、`webhook`、`plugin-market-bundle` [1][8][9][49] | 紧扣多端宿主、IM 通道与插件市场核心目标，在补齐能力接缝与测试覆盖后升级为正式受支持包 [1][8][9][49]。 |
| **外移** | `cua-mcp`、`hooks-claude-code`、`hooks-codex` 等生态桥接包 [7][8][41][42][49] | 迁出主仓库，改由单文件 JSON 插件市场按需分发，降低主仓维护负担 [7][8][41][42][49]。 |
| **清理** | 其余无明确产品消费方的实验包 [1][4][8] | 在确认无跨包引用后移出主工作区，停止拖累工作区构建与测试 [1][4][8]。 |

### 2.4 首轮禁删踩坑预警

在 Wave 0 与 Wave 1 阶段，以下三类目录与包群存在显式或隐式强耦合，**严禁在未满足前置条件前直接 `rm -rf`** [4][5][53][62][63]：

1. **`dsh-base` 直接依赖链**：`packages/bundle/base/package.json` 直接声明了对 `dsh-deepseek-account`、`dsh-deepseek-auth`、`dsh-deepseek-llm-api-extensions`、`dsh-llm-deepseek-account`/`api-key`、`dsh-plugin-package-inventory-deepseek`、`dsh-session-log-deepseek`、`dsh-otel`、`dsh-session-telemetry-otel` 与 `dsh-sandbox-local` 的依赖 [4][5][62]。在自建基础 Bundle 尚未替换 `dsh-base` 前，删除上述任意一环都会直接打断工作区依赖安装与构建流程 [4][5][62]。
2. **`native/system` 与 `dsh-sandbox-local` 耦合链路**：`native/system` 承载 Landlock 沙箱启动器，且根目录 `pnpm run test` 默认执行 `build:native-system`，同时 `dsh-sandbox-local` 位于 `dsh-base` 的直接依赖链中 [4][53][61][62]。首轮若为规避原生编译负担而贸然删除 `native/system`，将直接破坏本地单元测试与默认沙箱链路 [4][53][61][62]。
3. **`experimental` 与 `optional` 分组的跨包与复用风险**：`optional` 分组默认不进入运行时，暂留几乎无运行开销 [63]。在缺乏运行期实证基线的情况下对 `experimental`（79 包）或 `optional` 分组一刀切物理删包，极易误伤隐藏的跨包引用，或提前删除后续在多端与 IM 场景可直接复用的 `packages/connector/` 与 `vendor/im/` 能力 [8][9][10][63]。

### 2.5 立即可落地的日常缩容与认知降噪手段

在尚未开展任何大规模物理删包之前，开发团队即可通过以下三项零风险工程实践，在日常研发中立刻实现“逻辑缩容”与认知降噪：

1. **导出运行期真实插件树作为实证基线**：执行 `dsh --profile <name> --dump-config` 导出当前 Profile 在运行期实际生效的插件树 [2][8][63]。该输出能够直接过滤掉所有未启用的 `experimental` 与 `optional` 噪音，使开发者只需关注真实加载的插件子集，并可作为后续 Wave 1/2 物理裁剪的实证依据 [2][8][63]。
2. **使用 `pnpm --filter` 按变更面定向构建与单测**：遵循仓库“按变更面定向检查、不默认跑全仓”的既有约定，日常开发仅通过 `pnpm --filter` 针对自有 Bundle 与本次改动的包执行构建与单元测试，避免被 419 个包的全量任务拖慢反馈循环 [1][4][61]。
3. **沉淀面向业务开发的精简版 `AGENTS.md`**：基于 `packages/README.md` 的模块地图，在自有工作目录补充一份精简业务版 `AGENTS.md`，显式划分**“常改区 / 只读上游区 / 禁碰区”** [1][3][58]。该分区契约不仅能帮助新加入的人类开发者快速聚焦工作面，也能为接入仓库的 Coding Agent 划定清晰的修改边界与检索范围 [1][3][58]。
