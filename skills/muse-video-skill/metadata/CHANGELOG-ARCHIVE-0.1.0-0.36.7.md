# Changelog 归档索引 — 0.1.0 至 0.36.7

这是 0.1.0–0.36.7 原始 changelog 条目的归档入口。原文共 1691 行，2026-12-13 从 `CHANGELOG.md` 整理移出，现按版本段逐字存放在同目录 6 个 detail files 里，本文件只做索引。查逐版动机、文件清单与行数、验证记录、案例新增明细、拉片纠正项与迁移说明时，按下面版本段打开对应 detail file，不要通读全部。

**不要在本文件或任何归档 detail file 新增条目**，新条目写回同目录 `CHANGELOG.md`。归档是历史记录：其中的旧文件名、旧字段名、当时计数与「同步更新此文件」之类指令多已失效。当前仍成立的规则、兼容约定与逐版简史在 `CHANGELOG.md`；两者对「现在是什么样」说法不一致时，以 `CHANGELOG.md` 为准。

条目保持原始顺序：0.25.1 排在 0.25.0 之后；无 0.17.0 条目。原文末尾的「模板：未来版本用的格式」也保留在最后一个 detail file 里，但现行条目格式以 `CHANGELOG.md` 的「新增条目格式」为准。

## 按版本段查

- **0.36.7–0.32.0（2026-09-29 至 2026-09-30）** — 仓库门面与展示（双语 README、MIT、CI 质量门、guangdong-slipper 实测画廊/拉片表/成片上架），以及批次 D–F：生图路由解耦与 Seedream/arkcli 实测钉定（0.32.0）、schema 与文档债务清偿（0.32.1、0.36.0、0.36.1）、参考图资产化（0.33.0）、字幕解耦（0.34.0）、音频路线与 MiniMax/火山参数回填（0.35.0、0.35.1）。查某批改了哪些文件、当时如何验证、D0 实测的通道与陷阱细节，读这一段。
- **0.31.0–0.28.0（2026-06-18 至 2026-09-28）** — 批次 C 参考图引用链、免版权图源、编译预览确认与模型选择前置（0.31.0）；schema 还债与旧命名全仓统一（0.30.4）；Phase 7 确认门禁、导出顺序与封面时机（0.30.1–0.30.3）；Phase 7.5 Model Compiler 及其 5 项决策（0.30.0）；`visual_cause` 反主观化、Phase 3.5 风格定样、Director 三级严重度（0.29.0）；参考视频拆解管线与拉片附录层，含 LJZ-COFFEE 6 处、PUDONG-CAT 9 处 vision 纠正项的完整清单（0.28.0）。
- **0.27.1–0.25.1（2026-06-16 至 2026-06-18）** — 角色身份层 `character_bible` 跨角色闭环（0.27.0、0.27.1）；Agent Prompt 只留 WHAT、HOW 下沉技法库（0.26.3，取代 0.26.2 的写法）；`scene_composition` 通用场景搭建（0.26.1）；场景参数下沉、SCENE_TYPES 动态化、删 registry/dependencies 两份手动 YAML（0.26.0）；INDEX 自动化与案例 frontmatter 迁移、180 条技法相似警告的来历（0.25.0）；场景类型硬校验（0.25.1，原文排在 0.25.0 之后）。
- **0.24.0–0.14.0（2026-06-15 至 2026-06-16）** — 案例库从 23 扩到 38 的逐版新增：每案的技法清单、特征、来源与「首个/填补盲区」定位（PUDONG-CAT、IPHONE17PRO、MACBOOK-NEO、IPAD-AIR-M4、IPHONE-AIR、APPLE-FLASH、APPLE-EDUCATION、APPLE-EVENT-HIGHLIGHTS、MACHINE-HALLUCINATION、ACHROMA、NIO-10TH-LOGO、CHANEL-NO5-FILM、COCA-COLA-HAPPINESS-FACTORY、APPLE-EVENT-LOGO、PIXAR-LOGO）。0.19.0 还沉淀了三条仍成立的教训：video_analyze 对 H.264 可用而 av1 会报错、YouTube 下载用 android client 绕 bot 检测、1 分钟内成对短片合并建案。逐案当前内容以 `references/cases/` 各案例文件与 INDEX 为准，这里只查收录当时为何收、技法如何归类。
- **0.13.0–0.8.0（2026-06-12 至 2026-06-15）** — 案例库从 12 扩到 23（BJIFF-SWIFT、VOLCENGINE-FL、LJZ-COFFEE、LOUVRE-MAP、OKGO-TOM、PIPER、KOYAANISQATSI 及 HONDA-COG、GUINNESS-SURFER、APPLE-1984、IKEA-LAMP 四个国际标杆），类型在 0.10.0 达到 8/8 全覆盖；阶段门禁验证系统 `phase_gates.yaml` + `validate_state.py` 的原始设计（0.9.0）；README 场景表与生图/工具矩阵扩充（0.8.1）。各版 INDEX 表格增量与文件计数是当时数字，已被自动生成取代。
- **0.7.0–0.1.0（2026-06-12）** — 奠基段：国际标杆与硬核电影案例首批（OLDSPICE-MAN、JOHNLEWIS-PENGUIN、SONY-BALLS、VOLVO-SPLIT、WKW-ML、WANDERING-E、PACIFIC-RIM、APPLE-WH、NIKE-YCS、APPLE-DB、COSMOS-L）；两个完整示例项目（0.4.0）；模板、脚本与导出（0.3.0）；管线、六角色、四场景与媒体文档的初始内容（0.2.0，当时 default 是 7 阶段）；BR2049 首案与初始版的 6 项设计决策（0.1.0：视觉开发合并、新增声音指导、Creative Package JSON、案例六表索引、HTML+Excel 导出、三层元数据）。文末附原文的旧条目模板。

## 读归档时的三条提醒

- 旧名不要再用：`color_palette`、`mood_references`、`character_design`、`narrative_structure`、声音旧名 `sfx_map` / `silence_strategy` / `reference_tracks`，以及已删除的 `metadata/registry.yaml`、`metadata/dependencies.yaml`、`references/seedance-model-compiler.md`、`pull-sheet-layer-design.md`、`pull-sheet-implementation.md`。现行名与双轨兼容规则在 `CHANGELOG.md`「迁移与兼容」。
- 计数都是当时数字：案例数、文件数、INDEX 表格条目数、SKILL.md 字符数在后续版本多次变化（SKILL.md 字符上限已于 2026-09-28 取消），不要拿归档数字当现状。
- 验证记录只证明当时那一版：如 Seedream 通道是 2026-09-29 在 Windows / arkcli v1.0.1 上的实测，MiniMax 与火山音频参数是按官方文档回填、未实测；引用前先看 `CHANGELOG.md`「当前状态」里是否已有更新结论。

## Detail Files

以下文件都在本文件同目录（`metadata/`），是原文的逐字切片；需要查某一版的具体文件清单、验证步骤、案例技法明细或旧名来历时，用 `muse.read` 打开对应一段即可。

- `metadata/CHANGELOG-ARCHIVE-0.36.7-0.32.0.md` — 0.36.7 至 0.32.0 原文（含原文头）；查这一段任一版的文件清单或验证记录时打开。
- `metadata/CHANGELOG-ARCHIVE-0.31.0-0.28.0.md` — 0.31.0 至 0.28.0 原文；查这一段任一版的决策、文件清单或拉片纠正项时打开。
- `metadata/CHANGELOG-ARCHIVE-0.27.1-0.25.1.md` — 0.27.1 至 0.25.1 原文（0.25.0 在 0.25.1 之前）；查这一段任一版的改动表或迁移说明时打开。
- `metadata/CHANGELOG-ARCHIVE-0.24.0-0.14.0.md` — 0.24.0 至 0.14.0 原文；查这一段新增案例的技法与收录定位时打开。
- `metadata/CHANGELOG-ARCHIVE-0.13.0-0.8.0.md` — 0.13.0 至 0.8.0 原文；查这一段新增案例或门禁系统原始设计时打开。
- `metadata/CHANGELOG-ARCHIVE-0.7.0-0.1.0.md` — 0.7.0 至 0.1.0 原文（含旧条目模板）；查奠基段任一版的初始内容或设计决策时打开。
