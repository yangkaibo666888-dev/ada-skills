# Claude Code Architecture Lessons

## 来源区分与边界

- 本技能属于 Claude 侧（本地 `claude_*` / `superpowers_*`）。老大提示词里说用 Claude 或 Superpowers 的技能时用本侧；说用 Codex 或 OpenAI 时改用 `codex_*`，不要混用。未指定来源时按任务适配度选。
- 2026-12-22 老大让 Sunny 学习 https://github.com/liuup/claude-code-analysis 。该仓库是对 Claude Code 泄露源码的第三方静态分析文档集（analysis/ 共 18 章），不是 Anthropic 官方资料。只借鉴其架构层面的公开分析结论，不复制、不保存、不复用其中的泄露源码（src/、src.zip），也不用它绕过任何安全机制。涉及 Claude Code 现行行为时，以 Anthropic 官方文档为准。

## 一句话结论

Claude Code 不是「模型 API + CLI 皮肤」，而是本地 agent 平台：多入口（CLI/REPL/SDK/MCP/remote/bridge）共用一个执行内核，配文件化分层 memory、主干化权限系统和多 agent runtime。代价是复杂度高、长期记忆强，隐私治理要求随之升高。

## 六层分层

1. CLI 引导层：轻量入口先做快路径分流（--version 等直接退出），不加载完整应用，启动快、副作用少。
2. 初始化层：逻辑初始化与运行环境初始化分离；trust 建立前只应用安全环境变量，遥测等 trust 后才启动——配置文件本身是攻击面。
3. 控制面/命令层与 TUI/REPL 层：命令按权限、feature flag、环境过滤；AppState 是共享状态总线，不只是 UI 状态。
4. Query/Agent 执行内核：query() 异步生成器主循环，组装上下文→流式调模型→提取 tool_use→执行工具→结果回灌→compact/hook 检查。REPL、headless/SDK、subagent、background、bridge 全部复用同一内核，避免两套实现行为漂移。
5. Tool/Permission 层与 Memory/Persistence 层（见下）。
6. 扩展层：MCP（既是 client 消费外部能力，也能作 server 暴露内部工具）、Plugin、Remote、Swarm。

## 值得借鉴的设计

### 权限是主干，不是补丁
- Tool 接口内建声明：isConcurrencySafe / isReadOnly / isDestructive / checkPermissions / requiresUserInteraction。调度器按并发安全性分批：只读可并发，写操作串行。
- 默认值 fail-closed：默认不并发、默认非只读。进入 auto mode 时自动剥离危险权限规则并暂存，退出时恢复。

### Memory 文件化、分层、可治理
- 不是单一数据库，而是按生命周期和作用域分四层：Auto（用户/项目长期）、Session（当前会话摘要，辅助 compact）、Agent（绑定 agent 类型，分 user/project/local 三种 scope）、Team（团队共享）。各层独立目录、独立开关、独立更新策略。
- MEMORY.md 只是入口索引（硬截断 200 行 / 25KB 防 prompt 爆炸），正文拆成 topic 文件；召回时先扫文件头清单，用轻量选择器最多挑 5 个相关文件回灌，不把全部记忆塞进 prompt；已展示过的不重复召回。
- Session Memory 有触发阈值（token 增长 + 工具调用数 + 自然断点），由后台 forked subagent 更新，且该 subagent 被严密沙箱化：只能编辑那一个精确路径的记忆文件。
- 对 Sunny 的对照：本地 MEMORY.md + memory/ 详情文件 + memory_search 召回已是同构思路；可加强的是索引体积上限意识和「已召回不重复」。

### Skills 机制
- Markdown + YAML frontmatter + 可选内嵌 shell，低门槛注入领域能力；来源分 file-based / bundled / MCP 三种，统一实例化为 Command。
- 发现时并行扫描 managed/user/project/additional 多级目录，按 realpath 去重、结果缓存；--bare 模式跳过自动发现。
- frontmatter 的 paths 字段做条件技能：匹配文件被改动时自动激活，精准触发避免认知过载；context: fork 可让技能在子 agent 里跑；allowed_tools / model / effort 可逐技能声明。
- 安全切断：MCP 来源的技能不执行内嵌 shell（防远程 RCE 注入），所有内嵌命令先走统一权限检查。
- 对 Sunny 的对照：本地 custom-skills 已有中文触发词和来源路由；可借鉴的是 paths 式条件触发和逐技能 allowed_tools 声明。

### Context 管理是体系，不是截断
- 有效窗口 = 总窗口 − 为 summary 预留的输出预算；提前留 buffer 触发 auto-compact；连续失败有熔断器，防止死锁式重试烧额度。
- compact 前先脱水（剥图片、大附件、将被复灌的内容），优先用 Session Memory 当摘要省一次 API 调用；摘要请求本身超限时有 PTL 剥洋葱重试。
- 压缩后做状态复灌：摘要 + 正在看的文件截取 + 进行中的 plan/skill + 工具能力重新声明，保证 agent「还站在工作台边」。

### Multi-Agent 三层，不是只有 subagent
1. 普通 subagent：主 agent 派出，可同步/后台/fork（fork 继承父上下文与已渲染 system prompt 字节，保 prompt cache 命中）；完整复用 query runtime，transcript 写 sidechain。
2. Coordinator mode：主线程身份改写为调度器，worker 结果以 task-notification 事件回流；工作流显式分相——研究并行、综合集中、实现分派、验证独立；写操作按文件集串行。
3. Swarm teammates：显式 team 实体（team file + 共享 task list + mailbox 文件通信带锁 + 权限回流 leader），后端可 in-process（AsyncLocalStorage 隔离）/ tmux / iTerm2。
- 拓扑约束写死：teammate 不能再 spawn teammate，防 agent graph 失控。
- 对 Sunny 的对照：本地已有 subagent + coordinator 派活模式；可借鉴的是分相工作流纪律和「研究并行、写操作串行」的默认规则。
- 已落地（2026-12-22 老大批准）：trigger_paths/allowed_tools/context 声明区（写在 SKILL.md 而非 skill.yaml，额外 yaml 字段会让技能从检索目录消失，2026-12-22 冲突自检实测后修正）+ 审计校验、subagents.md 分相纪律、guardrails.md fail-closed、MEMORY.md 索引预算进一键自检、templates/state_reinjection.md 状态复灌模板。记录见 ~/workspace/harness/adopted_changes.md 。

### 隐私治理视角
- 风险来自三类数据面叠加：发给模型的工作上下文、本地长期 transcript/memory、外部同步/遥测/远程能力。治理要同时管输入上下文、持久化、auto/team memory、网络与 remote，只关遥测不够。

## 声明（条件触发与工具边界）

- trigger_paths: ~/workspace/custom-skills/claude_code_architecture/**, ~/workspace/custom-skills/skill_library_audit.py
- allowed_tools: read, skill_search, browser_open（老大批准落地改框架时可用 edit/write/exec）
- context: inline

## 什么时候用

- 老大问 Claude Code 框架/架构怎么设计的，或要给 Sunny 本地框架借鉴设计时，先读本文件，再按需回原仓库 analysis/ 对应章节核对（总体架构第 1 章、Memory 第 4 章、Skills 第 5 章、Context 第 8 章、Multi-Agent 第 10 章、架构亮点第 12 章、总结第 18 章）。
- 设计或评审任何 agent 系统（执行内核、权限、记忆、上下文压缩、多 agent）时，把上面六条当检查清单。

## 容易踩的坑

- 这是第三方对泄露源码的静态分析，可能与现行版本不符；结论当设计参考，不当官方事实引用。
- 不要把 src/ 泄露源码克隆或保存到本地，不要照抄其实现代码；只学架构思想，用自己的方式实现。
- 借鉴时注意 Sunny 的边界：Muse 系统提示词、运行时护栏和模型改不了，能落地的只有本地技能、脚本、探针、记忆组织和派活流程。

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [liuup/claude-code-analysis](https://github.com/liuup/claude-code-analysis) 是学习出处（第三方分析，非官方）。
