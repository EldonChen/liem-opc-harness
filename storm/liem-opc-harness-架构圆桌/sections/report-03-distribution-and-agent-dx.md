## 3. 分层所有权分发架构、上游 DSH 同步与 Agent 快速初始化

在确立“可插拔多端 Agent Harness”的产品定位并制定面向底座仓库的三波渐进式裁剪路线之后，框架对外分发形态决定了下游业务演进成本、上游 DeepSeek Harness（DSH）同步税以及 Coding Agent 的冷启动效率。综合仓库现有工程约束与外部主流生态实践，框架对外分发应明确否定“下游直接 Fork 精简大仓”的模式，转而采用“平台拥有 vs 用户拥有”的双轨分层所有权架构，并在维护方一侧建立低冲突的上游同步机制，在用户侧交付面向 Coding Agent 的快速初始化三件套 [1][11][27][29]。

### 3.1 否定下游直接 Fork：分发形态的结构性权衡

直接让独立开发者（OPC）或 AI 原生小团队 Fork 精简后的 DSH 仓库，在工程治理、上游升级与 AI 辅助开发三个维度均存在结构性缺陷：

- **Pre-stable API 契约演进与高频合并冲突**：DSH 当前公开 API 处于 `pre-stable` 阶段，契约变更要求同步更新全部消费方 [1]。若业务代码与 Harness 核心源码同处一个 Fork 仓库，上游核心的持续迭代将直接穿透至业务分支，引发高频 Git 合并与变基冲突 [1][29][30]。
- **重型内核门禁向业务开发泄漏**：DSH 主仓绑定了面向底层框架维护者的多包工作区门禁（包括逐文件 100% 覆盖率门槛 `test:coverage`、`doc-sync`、`hygiene` 及多项 `verify-*` 结构校验脚本）[1][4]。将其整体暴露给下游应用开发者，不仅增加本地构建与提交负担，还会通过内核版 `AGENTS.md` 中的海量维护规则干扰聚焦于业务开发的 Coding Agent [1]。
- **纯模板复制的传播问题（Propagation Problem）**：若采用包含内核源码的 Monorepo Template（直接拷贝整仓源码），上游安全补丁与核心缺陷修复将无法通过依赖升级自动传播至已创建的业务项目 [29]。

结合本仓库特征（`@deepseek-ai/dsh-<name>` 多包发布、强制 `dsh` profile 启动、`node --import tsx/esm` 纯 ESM 契约）[1] 以及社区对源码分发与包管理分发的实证权衡 [29][30]，四种候选分发形态的对比如下：

| 分发形态 | 上游 DSH 同步能力 | 二次开发自由度 | Coding Agent 辅助初始化体验 | 适用定位判断 |
| :--- | :--- | :--- | :--- | :--- |
| **1. Git Fork（直接 Fork 精简大仓）** | 极差；`pre-stable` API 演进导致高频 merge/rebase 冲突 [1][29] | 最高；可直接修改 `packages/core/` 与 `vendor/` 底层代码 [1] | 中等偏重；仓库体量与内核门禁规则易干扰业务开发 Agent [1][4] | 仅适合深度改造内核的框架维护方，不宜作为对外应用开发主入口 [1][29] |
| **2. Monorepo Template（含内核源码 vs 仅应用骨架）** | 含内核源码时较差（存在修复无法传播问题）；仅含应用骨架加 NPM 依赖时良好 [29] | 高；业务端掌握完整应用层源码，支持多端即时联调 [29][30] | 极佳；源码直接暴露于工作区，Agent 读写本地文件远高效于穿透 `node_modules` 黑盒 [29][31] | 适合作为用户业务大仓载体，但必须剥离 DSH 内核源码 [29][30] |
| **3. NPM SDK & Bundle（发布 `@deepseek-ai/dsh-*` 与 `bundle`）** | 最佳；通过版本号升级即可批量吸收上游补丁与更新 [29] | 中低；核心逻辑黑盒化，定制能力受限于已暴露的 Cordis 扩展点与配置项 [1][29] | 中等；若缺少版本化本地文档或 `SKILL.md`，Agent 易因 `pre-stable` API 变动产生幻觉 [1][13][14] | 极适合作为 Harness 核心运行时与官方插件市场的分发载体 [1][26] |
| **4. 非交互 CLI Scaffolding + 插件注册表** | 较好；CLI 生成轻量骨架并锁定核心 NPM 依赖版本，核心升级走包管理链路 [11][27][29] | 中高；业务插件、前端壳与 `cordis.yml` 归用户所有，底层由 DSH 包承载 [27][28][29] | 极佳；支持无提示词参数与机器可读输出，并自动注入 `AGENTS.md` 与技能包 [12][31][32] | **综合最优主入口**，融合 Mastra 与 Koishi 已验证的生态范式 [11][27] |

### 3.2 双轨分层所有权架构：平台拥有 vs 用户拥有

为兼顾“上游可同步”与“业务可深度二开”，框架对外分发应吸收 Koishi（`create-koishi` + `external/` 本地插件 + `koishi.yml` + 插件市场）[26][27][28]、Mastra（`create-mastra` + NPM 核心包）[11][12]、LangGraph（模板“克隆即拥有”代码所有权理念）[19] 与 shadcn/ui（源码所有权分发模式）[29] 的各自优势，建立清晰的**双轨分层所有权边界**：

#### 平台拥有层（Platform-Owned：NPM 核心包 + 插件市场链路）

平台维护方拥有裁剪并稳定化后的 Harness 运行底座与官方插件生态，全部以版本化 NPM 包形式对外交付，作为受控升级的单一通道 [1][29]：

- **核心运行时与能力包**：将裁剪后的 `@deepseek-ai/cordis`、`core`、`llm`、`session`、`api`、`typert`、`host`、`client`、`boot` 与基础 `bundle` 发布为版本化 NPM 包，下游项目通过常规依赖升级获取上游能力演进与缺陷修复 [1][29]。
- **声明式装配补丁（`dsh.bundle.patch`）**：官方与第三方插件通过包清单中的 `dsh.bundle.patch` 及配套 `cordis.patch.yml` 向 Profile 插件树注入或修补服务配置 [1][5]。配置加载遵循既定安全与解析约束：`cordis.yml` 仅允许在插件 `config` 与 `disabled` 字段中使用 `!!js`（禁止 `!js`），且裸插件名必须显式声明于解析清单的 `dependencies` 中 [1]。
- **单文件 `index.json` 插件市场链路**：复用仓库既有的三段式插件市场工具链——由 `apps/plugin-market-generator` 读取包含 npm 包名或 Git URL 的清单并生成标准化单文件 `index.json`（Format 1）[7]；由零运行时依赖的 `packages/util/plugin-market-index` 承担 Schema 校验、相对图标路径解析、SemVer 版本排序，并通过 `marketInstallTarget` 将索引条目映射为精确安装目标（npm 包映射为 `name@version`，Git 源映射为锁定提交哈希的 `git+https://...#<commit>` 并支持 `&path:/...` 子目录参数）[48]；最终由位于 `boot/` 层的 `packages/boot/plugin-manager` 负责运行时启用、禁用、`installBundle` 安装与卸载 [48][49]。

#### 用户拥有层（User-Owned：非交互 CLI 生成的轻量全栈 pnpm Monorepo 骨架）

下游开发者通过非交互 `create-*` CLI 脚手架生成一个轻量级 pnpm Monorepo 业务大仓，享有全部业务代码与产品界面的源码所有权，并在单一工作区内实现前后端与本地插件的即时联调 [11][12][27][30]：

- **本地业务插件目录**：对标 Koishi `koishijs/boilerplate` 中的 `external/` 目录与 `npm run setup <plugin>` 脚手架机制，在用户工作区内开辟独立本地插件区，用于编写领域业务 Service 与工具插件，同时允许直接从插件市场安装社区或官方 NPM 插件并挂载至同一插件树 [26][27][28]。
- **声明式 `cordis.yml` 与 Overlay 组合层**：用户仓库通过 `cordis.yml` 主配置与多环境/多形态 overlay 组合所需 Profile，决定启停哪些平台插件与本地业务插件，避免侵入底层启动逻辑 [1][5][27]。
- **shadcn 源码所有权模式前端壳与受控 NPM 协议边界**：前端界面壳（视图布局、业务卡片、主题与交互组件）采用类似 shadcn/ui 的源码所有权模式直接生成在用户工作区内，赋予业务团队与 Coding Agent 完全的局部改写自由度 [29][31]；但底层通信协议与类型图边界（`packages/api`、`packages/typert` 及 SDK 入口）严格锁定在平台拥有的版本化 NPM 包中，既避免前端定制被黑盒组件库卡死，又防止前后端 RPC 协议随本地魔改发生静默漂移 [1][6][29]。

### 3.3 维护方压低 DSH Pre-Stable 上游同步成本的工程机制

在双轨架构下，上游 DSH 的 `pre-stable` 演进波动由框架维护方在内部 Fork 仓库中先行消化，再以受控的 NPM 版本发布给下游用户 [1][4]。为避免 Fork 仓库自身陷入高昂的同步维护税，维护方需落地四项协同工程机制：

1. **严格遵守“插件优先、不改 `agent-loop`”原则**：DSH 明确规定新行为必须挂载在既定扩展点上（通过 `ctx.effect()` / `ctx.on()` 注册副作用并遵循 Service Definition / Service Provider / Consumer 能力接缝），非必要不修改 `packages/core/agent-loop` [1][2]。将框架自有定制能力外置为独立插件、overlay 与 `dsh.bundle.patch`，可将对上游核心包的源码 diff 压缩至最小 [1][2][5]。
2. **以 Wave 0 逻辑软屏蔽替代过早物理删包**：在业务边界尚未完全定型前，优先通过新建自有 Profile 与 `cordis.patch.yml` 的 `disabled: true` 逻辑关闭非必需插件，而非过早对上游包执行物理删除，从而避免在后续上游同步时触发大面积 `delete/modify` 冲突 [1][5][57]。
3. **`vendor/` 上游 SHA 清单与 `git rebase` + `git rerere` 冲突复用**：借鉴 DSH 自身管理 `vendor/` 源码副本的机制（维护包含上游提交 SHA 与本地补丁记录的清单，按固定流程同步并重放或退役本地修改）[1]，定期对上游执行 `git rebase` 并全局启用 `git rerere`（`rerere.enabled`），由 Git 自动记录并复用已解决的冲突块，显著降低重复变基的人工成本 [1][57]。
4. **快照回放与会话兼容性回归吸收**：每次同步上游后，在 Fork 仓内执行无需真实密钥的录制会话回放测试（`pnpm run test:snapshot`），并结合 `SESSION_FORMAT_VERSION`、SQLite 单调递增 `SCHEMA_VERSION` 及会话读取器兼容性审查消化破坏性变更，确认核心链路与投影输出稳定后再对外发布新版 NPM 包 [1][4]。

### 3.4 面向 Coding Agent 的“快速初始化三件套”

为使 Claude Code [41]、Cursor [45]、OpenAI Codex [42]、Google Antigravity [60] 与 DSH [1] 等主流 Coding Agent 能够在分钟级拉起并正确开发垂直 Agent 应用，同时缓解 DSH `pre-stable` API 演进引发的模型幻觉 [1][13][14]，脚手架与 NPM 核心包必须将以下“快速初始化三件套”作为一等交付物：

1. **符合 AAIF 规范的应用级 `AGENTS.md`（软链 `CLAUDE.md`）**
   CLI 在用户业务大仓根目录自动生成精简的应用开发版 `AGENTS.md`（并软链至 `CLAUDE.md` 以兼容不同工具入口），遵循 AAIF 与 `AGENTS.md` 开放规范 [1][31][37][58]。与 DSH 主仓面向内核维护者的长篇门禁文档不同，该文件聚焦应用开发上下文：清晰划分本地插件目录、前端壳与配置层的目录边界，列出定向构建与验证命令，并显式声明不可违背的运行时硬约束——所有受支持的 Node 应用仅通过 `dsh` profiles 启动（禁止包级 `bin` 或公开 SDK 的 `argv` 逃逸），且源码启动依赖 `node --import tsx/esm` 的纯 ESM 契约 [1][31][58]。
2. **随包 `agentskills.io` `SKILL.md` 与本地文档 MCP 服务**
   - **版本对齐的渐进式技能包**：借鉴 Mastra 将版本化 `SKILL.md` 与参考文档随包嵌入 `node_modules/dist/docs` 的做法 [13]，在发布的框架 NPM 包内随附与当前包版本严格一致的 `SKILL.md`（符合 `agentskills.io` 开放标准：YAML frontmatter + Markdown 工作流指令 + 可选 `scripts/`、`references/`、`assets/`），并在用户骨架的 `.agents/skills/` 中预置高频业务流程技能（如新增 Cordis 工具插件、定制前端展示卡片、编写 `cordis.yml` overlay）[1][13][32]。凭借标准的三阶段渐进式披露机制（Discovery → Activation → Execution），Claude Code、Cursor、Codex、Antigravity 与 DSH 可按需加载指令而不膨胀基础上下文 [32][41][42][45][60]。
   - **本地文档与 Schema MCP 服务**：配套提供类似 `@mastra/mcp-docs-server` 的本地文档/Schema MCP Server（并可按需在运行中应用暴露类似 `/api/mcp` 的调试端点），使 Coding Agent 在生成代码前能够实时检索当前安装版本的 API 契约与插件配置 Schema，避免依赖过时预训练记忆 [13][14][15][41][42][45]。
3. **全参数非交互 CLI 与机器可读自检闭环**
   参考 `create-mastra` 的非交互参数设计（如 `--llm`、`--components`、`--no-example`）[11][12]，框架脚手架与插件管理 CLI 必须全量支持无交互向导模式（`--yes` / `--non-interactive` 搭配显式参数）、`--dry-run` 预演、结构化 `--json` 输出与确定性退出码，彻底消除 Coding Agent 在终端 TUI 提示处阻塞的风险 [11][12][31]。在此基础上，配套提供机器可读的自检命令闭环——依次完成 `cordis.yml` 配置与依赖解析校验、基于 `packages/util/plugin-market-index` 的 Format 1 索引校验以及最小 Profile 启动烟雾测试，使 Coding Agent 能够在单轮执行内完成脚手架初始化与可用性验证 [1][48]。
