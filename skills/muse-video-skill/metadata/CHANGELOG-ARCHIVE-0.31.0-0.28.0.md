# Changelog 归档原文 — 0.31.0–0.28.0

> 本文件是 2026-12-13 移入归档的 `CHANGELOG.md` 原文对应版本的逐字切片，不要在此新增条目，新条目写回 `CHANGELOG.md`。下文是历史记录：旧文件名、旧字段名、当时计数与旧指令多已失效；当前规则以同目录 `CHANGELOG.md` 为准。总索引见同目录 `CHANGELOG-ARCHIVE-0.1.0-0.36.7.md`。

---

## [0.31.0] — 2026-09-28

### 批次 C：参考图引用链 + 免版权图源 + 编译确认 + 模型选择前置

**背景**：猫游广州实测反馈（2026-06-30）与四轮审计（§七-§十一）的三大优化——参考图全链路显式引用、免版权实景图源、Phase 7.5 编译确认 + 模型选择前置。批次 A/B 债务清偿后在干净基线上实施（决策 1-11 全数落地）。

**新增**：
- `assets/schemas/project-state.json`：顶层 `file_registry`（optional）——全管线参考图注册表（file_id / local_path / role / weight / source / credit / origin_url）；`model_compilation.file_registry` 保留为旧路径（双轨读取兼容）
- `assets/templates/export/script-compilation.html`：编译预览确认页模板（独立 HTML，方案 A）
- `references/free-image-sources.md`：免版权图源指南——搜索降级链（Wikimedia Commons 免 key → Unsplash/Pexels/Pixabay 会话级 key → 兜底提示用户补充）+ 来源标注 + 下载本地化纪律
- `references/reference-image-over-text.md`：参考图引用链权威源（registry 迁入 + 新增「全管线执行纪律」节：逐 Phase 规则 + 编译器检测规则）

**修改**：
- `references/pipelines/default.md`：Phase 7.5 步骤 7-8 改造（导出编译预览 HTML → 用户二次确认）；Phase 7 子步骤 6.5（模型选择前置）；Phase 6 步骤 4.5（实景参考图获取，可选）；Phase 1 步骤 4c（参考照片登记）；`--mode` 旗标修正（→ `--storyboard` / `--literary`）；双 "3." 编号修正
- `references/model-compiler.md`：§模型选择（编译前置）章节 + file_registry 双轨解析 + 输入表补行
- `references/roles/{art-director,director,dp}.md`：参考图引用纪律（步骤 0 / Vision「参考照片」字段 / DP 不重述参考图内容）
- `scripts/export_html.py`：`--compilation` 编译预览导出（v0.4.0）+ 模板引擎条件块修复（each 内嵌套 `{{#if}}` 与顶层 if/else——storyboard / literary 导出同受益：标记泄漏与失效条件块消除）
- `scripts/validate_state.py`：Phase 3 WARNING——file_registry 含角色参考图（weight≥0.8）但 characters 未引用（非 BLOCKING，决策 4/B）
- `SKILL.md`：管线描述四点更新（file_registry / 实景图源 / 模型选择 / 编译预览导出）。注：按用户 2026-09-28 指示不再强制 ≤3,000 字符（效果优先），本版净 +174（G4 处置更新）
- `metadata/fields.yaml`：顶层 file_registry 注册 + 旧行双轨标注
- `CONSTITUTION.md`：目录布局补录 3 项（script-compilation / free-image-sources / reference-image-over-text）

**影响范围**：14 个文件（+685/−38，不含本条目）。全部为 additive / 缺陷修复类变更。

**迁移**：无破坏性变更。file_registry 双轨读取兼容（旧项目 `model_compilation.file_registry` 零迁移；P0#9 迁移脚本不纳入）；旧命名 deprecated 双轨声明维持。

---
## [0.30.4] — 2026-09-28

### Schema 还债收尾 + 治理残余清理 — 补记批次 A · 小修 N2-N5 · N6 对齐 · 布局补录

**背景**：四轮审计确认 schema 与代码/模板/门禁三层失配、目录布局与磁盘现状漂移、旧命名残留于 7 个角色/管线文档。批次 A（`9cdc96c`）已补 5 处定义但未入本日志；本版完成全部剩余还债并统一补记。

**补记（批次 A，9cdc96c）**：
- `assets/schemas/project-state.json`：补 5 处定义——`director_notes.has_characters`（三态 bool/null）、`visual_dev.style_direction`、`palette[].visual_cause` + `visual_dev.visual_cause`（双写兼容）、`scene_composition`（完整子树）、`world_building`（宽容定义）
- `CONSTITUTION.md`：数据流图命名对齐 + 旧命名 deprecated 声明
- `metadata/fields.yaml`：注册 3 条（has_characters / style_direction / palette[].visual_cause）

**修改（本版）**：
- `assets/schemas/project-state.json`：`characters[]` 补 rich 结构（character_id / visual_profile / wardrobe / props / silhouette / generation_notes；visual_profile 支持单角色 object 与群体 array 双形态）；`palette[]` 补场景级结构（scene_id / scene_title / color_temp / mood / 嵌套 palette / rationale / reference）——swatch 与场景级双风格并存
- 旧命名全仓统一（31 处 / 25 行 / 7 文件）：`color_palette→palette`、`mood_references→style_refs`、`character_design→characters`（4 处 `wardrobe.color_palette` 子字段保留）
- `scripts/prompt_assembler.py`：`core_props` 死读修复——读数、输出键名、fallback 模板全统一为 `key_props`（两实测项目冒烟验证通过）
- `CONSTITUTION.md`：目录布局补录 10 项（scripts/validate_state.py、metadata/phase_gates.yaml、README.md、references/meta/、cover-design-guide、downstream-integration、model-compiler、volcano-engine-integration、media/case-study-workflow、cases/assets）；car-commercial 悬空引用占位符化
- `references/downstream-integration.md`：补 volcano-engine-integration 入链（补上缺失入链）
- `metadata/fields.yaml`：palette/characters 描述更新（双风格标注）+ 删除未维护统计块

**影响范围**：13 个文件（+118/−48，不含本条目）。schema 为 additive 双形态定义，其余为文档/注释级改动。

**迁移**：无破坏性变更。旧命名保留双轨读取兼容（deprecated）；`key_props` 输出契约经全仓扫描确认无消费者破坏。

---

## [0.30.3] — 2026-06-30

### 封面生成下游集成 — 补齐交叉引用与触发时机声明

**背景**：封面生成（cover-design-guide）缺少触发时机、数据来源与费用属性的显式声明，下游集成文档未标注零费用。

**修改**：
- `references/cover-design-guide.md`：文件头更新——调用时机（Phase 7 确认门禁通过后步骤 7，用户显式选择生成）、数据来源（`project.*` / `visual_dev.*` / `storyboard[]`，Phase 7 确认时就绪）、不依赖 `model_compilation`（Phase 7.5）
- `references/downstream-integration.md`：封面设计节增加触发时机说明 + 零费用标注
- `references/pipelines/default.md`：Phase 7 步骤 7 封面选项增加「建议发布前生成」上下文提示
- `SKILL.md`：版本 0.30.2→0.30.3

**影响范围**：4 个文件（+10/−4），纯文档声明补充，无行为变化。

**迁移**：无破坏性变更。

---

## [0.30.2] — 2026-06-30

### Phase 7 导出顺序修复 — 导出移到确认门禁之后

**背景**：导出步骤（分镜技术表 Excel / 文学剧本 HTML）原先位于 Phase 7 确认门禁之前（步骤 4），且未显式询问导出格式。

**修改**：
- `references/pipelines/default.md`：导出步骤从确认门禁前移到确认通过后（步骤 4→步骤 7）；显式询问用户选择导出格式（分镜技术表 Excel / 文学剧本 HTML / 视频封面）；HTML storyboard 已在门禁中生成，不重复导出；步骤编号全链更新（门禁 4→5→6→7 导出→8 Phase 7.5）
- `SKILL.md`：版本 0.30.1→0.30.2
- `CONSTITUTION.md`：版本号同步

**影响范围**：3 个文件（+30/−12），导出时机与询问流程变更（随管线执行生效）。

**迁移**：无破坏性变更。

---

## [0.30.1] — 2026-06-29

### Phase 6/7 确认门禁 + Phase 8 预留

**背景**：Phase 6 image_gen 调用为被动「可选」，用户可能错过；Phase 7 缺少确认关卡直接编译；编译后缺乏下游工具引导。

**宪法审计**：三项全票通过（5/5 原则）。Phase 8 未建设仅预留。

**修改**：
- `references/pipelines/default.md`：
  - Phase 6 步骤 5：从「可选调用 image_gen」→ 显式交互询问用户，含跳过后的回退提示
  - Phase 7 步骤 5-7：新增 HTML storyboard 确认门禁——唯一最终确认关卡。四选项（确认/就地修改/定向重生成/完整回退）+ 30s 默认通过
  - 新增 Phase 8 预留（下游工具引导，仅引导不执行，4 条建设约束）
  - 阶段总览图 / 角色矩阵 / Loop 规则 / 跨阶段依赖同步更新
- `SKILL.md`：管线描述「8 阶段 + 1 预留」，版本 0.30.0→0.30.1
- `CONSTITUTION.md`：版本号同步

**信任链**：用户确认的 HTML storyboard 中的参考图 → model_compilation 中的 file_id → Seedance 使用的图。

**影响范围**：0 个角色文件、0 个脚本文件。Phase 8 未建设。

**迁移**：无破坏性变更。

---

## [0.30.0] — 2026-06-29

### Phase 7.5 模型编译层 — 新增 Model Compiler

**背景**：Seedance 2.0 4K 实测验证——Creative Package（给人读的）和模型调用指令（给模型消费的）之间存在格式鸿沟。六段式 prompt 编译、5 槽分配、Files API file_id 管理、arkcli --extra-body 构造等操作每次都要手动完成，缺乏系统化机制。

**宪法审计**：五原则全票通过（见 `references/model-compiler.md` §边界声明）。编译器为只读消费者，不修改上游数据，不执行网络请求。

**新增**：
- `references/model-compiler.md`（新建，~500 行）：编译器角色文件。含通用编译流程、六段式 prompt 模板、双层术语翻译表、三套 5 槽分配策略（character/product/graphic）、稀疏输入处理、Narrative Anchor 保留规则、质量标记（GOOD/DEGRADED/INSUFFICIENT）、干跑验证清单、Seedance 2.0 适配章节、扩展指南
- `assets/schemas/project-state.json`：新增 `model_compilation` 字段（含 `file_registry` / `shots[]` / `shot_chain`）+ `$defs.trace_entry`
- `references/pipelines/default.md`：新增完整 Phase 7.5 阶段定义（触发条件、操作序列、审核规则）；角色激活矩阵新增 Model Compiler 列；跨阶段依赖新增一行

**修改**：
- `SKILL.md`：管线描述 7→8 阶段，版本号 0.29.0→0.30.0
- `CONSTITUTION.md`：数据流图新增 Phase 7.5 框，版本号同步
- `metadata/fields.yaml`：注册 `model_compilation` 及其 4 个子字段
- `references/volcano-engine-integration.md`：Muse Video 工作流图新增 Phase 7.5 编译层

**删除**：
- `references/seedance-model-compiler.md`：内容已完全吸收到 `model-compiler.md`

**决策记录**（5/5 全票通过）：
1. Fast-Track 不纳入 Phase 7.5（编译层仅 default pipeline）
2. prompt_trace 存主 JSON（MVP 阶段可追溯性优先）
3. Phase 7 确认后自动进入编译
4. INSUFFICIENT 质量级别暂停等用户确认
5. seedance-model-compiler.md 直接删除

**影响范围**：0 个现有角色文件受影响。Fast-Track 管线不受影响。已有项目向后兼容（`model_compilation` 字段 optional）。

**迁移**：无破坏性变更。现有项目跳过 Phase 7.5 即可。

---

## [0.29.0] — 2026-06-29

### AD 角色文件 — CHAI 反主观化规则 (commit 048812d)

**背景**：OpenMontage 架构分析发现其 Anti-Subjective Rule（CMU/Harvard CHAI 研究）——情绪形容词不约束像素，应替换为视觉原因参数。

**修改**：
- `references/roles/art-director.md`：
  - 色调方案模板新增 `visual_cause` 字段，将情绪标签翻译为具体视觉参数（光的方向/色温/强度/大气效果），供 DP 和下游模型编译器直接消费
  - 色调生成算法增加 Step 3b：情绪标签→视觉原因翻译→写入 visual_cause
  - Agent Prompt「你不得」列表新增：禁止只用情绪形容词而不给视觉原因参数

**设计边界**：AD 保留「情绪→颜色」的抽象层级，visual_cause 为附加字段不替代 mood。完整词汇表（visual-vocabulary.md）留给 Phase 7.5 编译器开发时统一建立。

### Phase 3.5 风格定样 — 条件性子阶段 (commit 45e7546)

**背景**：OpenMontage Sample-First 协议——phase 3 产出文字，用户 phase 6 才看到画面。如果风格跑偏，phase 4-5 白做。

**修改**：
- `references/pipelines/default.md`：Phase 3 和 Phase 4 之间新增 Phase 3.5 条件性子阶段——2-3 张场景 moodboard + 每角色 1-2 张概念图，用户看图确认后锁定风格
- `SKILL.md`：管线描述拆为「Phase 3 文字 + Phase 3.5 定样」

### CONSTITUTION 数据流图修正 — 实际管线同步 (commit 99ec965)

**背景**：CON 数据流图自 v0.28.0 未更新，与实际 default.md 不一致（Phase 2-3 标注为并行但实际串行；Phase 4-5 合并但实际分开；缺少 Phase 3.5 和 Phase 5）。

**修改**：
- `CONSTITUTION.md`：数据流图全量重写为 8 阶段独立展开；规则 4「并行阶段」→「串行阶段+Phase 4 内链」；新增规则 5 Phase 3.5 条件性
- `SKILL.md`：版本号 0.28.0 → 0.29.0

### SKILL.md 瘦身 — 回归 ≤3,000 字符路由器 (commits f0e029d + d5e4172)

**背景**：SKILL.md body 4,010 chars，超出宪法限额 34%。案例引用/下游对接/INDEX自动化/禁止事项/产出验证段是参考资料寄居在路由文件中。

**修改**：
- `SKILL.md`：4,010 → 2,664 chars（-34%）——5 个段缩为 1 行指针；禁止事项搬入 CON
- `references/downstream-integration.md`（新建）：合成/视频/图片/音频/封面 5 类下游工具 + 选择指南
- `references/meta/verification-checklist.md`（新建）：CRITICAL/SUGGESTION/NITPICK 三级交付验证清单
- `CONSTITUTION.md`：Forbidden Patterns 7→12 条（含从 SKILL.md 迁入的 5 条 + 新增 2 轮上限）
- `references/pipelines/default.md`：Phase 7 操作序列显式引用 verification-checklist.md（对抗式审查修复）

### 审核严重度分类 — Director REVISE 三级标注 (commit 5923576)

**背景**：OpenMontage Reviewer Protocol — 当前 Director REVISE 不分轻重，逗号问题和色调全错消耗同等的 loop 配额。

**修改**：
- `references/roles/director.md`：
  - 新增 §审核严重度级别：CRITICAL（阻塞性）/ SUGGESTION（质量性）/ NITPICK（打磨性）
  - CRITICAL 2 轮后未修复 → REJECT；SUGGESTION 2 轮后未修复 → APPROVE with conditions
  - NITPICK 不消耗 loop 配额——仅有 NITPICK 时直接 APPROVE
  - REVISE 话术模板 + Agent Prompt 同步更新（finding 前加 `[严重度]` 标签）
- `references/pipelines/default.md`：Loop 规则速查表新增「NITPICK 不消耗 loop」

## [0.28.0] — 2026-06-18

### 维护修复 — CONSTITUTION.md 版本号对齐 + 死链接修复 (2026-06-19)

**背景**：build_index.py --check --deps 发现 1 个死链接；CONSTITUTION.md 版本号停留在 v0.27.1，与 SKILL.md/CHANGELOG 的 v0.28.0 不一致。

**修改**：
- `CONSTITUTION.md`：版本号 v0.27.1 → v0.28.0，补全 v0.28.0 变更摘要
- `references/batch-index-update.md`：从 skill registry 迁入解除死链接 → 独有内容（模糊匹配陷阱）吸收到 `case-study-workflow.md` → 文件删除
- `references/media/case-study-workflow.md`：瘦身 433→233 行（-46%），砍掉 INDEX.md 手动编辑历史内容（行号污染/批量 patch/管道一致性/AppData 同步等 200 行），重写文件头部明确运行时定位；保留视频获取分析 + 案例候选工具
- 验证：`build_index.py --check --deps` → 0 errors, 0 dead links ✓

### 参考视频拆解管线（Phase 1 步骤 2.5）— 完整闭环

**背景**：用户提供参考视频（本地文件 / 可下载 URL）要求复刻时，缺乏从视频到技法摘要的结构化拆解流程。

**修改**：
- `SKILL.md` 路由树：新增「用户提供参考视频」分支，位置在案例匹配分支之前
- `default.md` Phase 1：插入步骤 2.5（a→e），含视频获取/预处理/逐镜头拆解/拉片表校准/聚合确认
- 聚合维度 6 个（条件性）：narrative / cinematography / color+scene / character / sound / vfx
- 附加稀疏镜头索引（`shot_index[]`）：3-5 个关键参考帧时间码，角色按需 `ffmpeg -ss` 抽帧（**已删除**，见下方「全角色消费映射复核」）
- 错误处理：下载失败告警+问替代方案，不降级不猜测

### 案例拉片层（Pull-Sheet Appendix）— 高质量案例深层录入

**背景**：用户认定的高质量案例需要逐镜头技术参数 + 分镜图，供精确复刻时角色按需消费。

**修改**：
- `_TEMPLATE.md`：新增 §拉片附录 骨架（场景分组总览表 + 6 角色分段 + 分镜精选帧模板）
- `SKILL.md` 案例引用段：加拉片附录入口
- 新建 `references/cases/assets/` 目录（分镜图存储）
- 总览表按场景分组（方案 B），列名与拆解管线 2.5b 字段一致

### LJZ-COFFEE 首个拉片附录 — 完整实施

**背景**：首个高质量案例拉片附录实施。video_analyze 两遍交叉对比 + ffmpeg 逐镜头抽帧（14 张）+ vision_analyze 逐张内容-描述匹配。vision_analyze 发现 6 处 video_analyze 识别错误（地标/运镜/建筑），已在拉片表中标注修正。

**修改**：
- `references/cases/LJZ-COFFEE.md`：新增 §拉片附录（镜头序列总览 + 6 角色分段 + 分镜精选帧 + 消费映射速查），约 180 行，含 14 镜头的完整技术参数
- `references/cases/assets/LJZ-COFFEE/frame_*.jpg`：14 张逐镜头关键帧
- 校准流程固化：先拉片表→用户确认→再批量抽帧→vision_analyze 逐张验证（避免了此前 video_analyze 时间码偏差导致的内容-描述错位问题）
- `_TEMPLATE.md` §拉片附录：基于 LJZ-COFFEE 实战经验大幅更新——总览表表格+分镜图内嵌，6角色分段细化（叙事节奏表格/镜头语言5子项/色调场景7列表/角色设计表格/音效置信度列/特效密度曲线），新增消费映射速查
- 总览表格式迭代：列表→表格+分镜图内嵌（2次修正），移除表格下方备注块（纠正信息用★标注入单元格）

**vision_analyze 纠正项**（6 处）：
- 镜头 1 运镜：固定→缓推（透视汇聚线+浅景深确认）
- 镜头 5 背景：上海大剧院→飞碟形建筑（梅赛德斯-奔驰文化中心风格）
- 镜头 8 地标：陆家嘴环形天桥→独立粉锤（Tamper）形透明装置
- 镜头 10 背景：上海博物馆→白色现代主义立方建筑+外滩建筑群
- 镜头 9 装置：摩卡壶→咖啡机手柄（Portafilter），手柄=透明小人通道
- 镜头 6 运镜：固定→跟拍（背景 motion blur 确认）

### 全角色消费映射复核 + 拆解管线模板化

**背景**：LJZ-COFFEE 拉片附录实施后，发现 `_TEMPLATE.md` 的消费映射速查表存在系统性窄化——AD 只列了「色谱采样」、Writer/DP/Sound 漏了 §角色设计序列。同时 `pull-sheet-layer-design.md` 作为早期设计文档，内容已全部被 `pull-sheet-implementation.md` + `_TEMPLATE.md` 覆盖，且其消费映射表是漂移源头之一。

**修改**：
- `_TEMPLATE.md` §消费映射速查：全角色复核——Writer 加 §角色设计序列 / DP 加 §角色设计序列 / AD 展开为色调+空间+道具+材质+光源+角色 / Sound 加 §角色设计序列 / VFX 加类型+时机+密度曲线
- `default.md` §2.5b：拉片表列名内联替换为显式引用 `_TEMPLATE.md` §拉片附录 镜头序列总览（与案例库同构）；增加 `ffmpeg` 逐镜头抽帧（与案例库完全对齐，角色无需再按需 `ffmpeg -ss`）
- `default.md` §2.5d/e：删除稀疏镜头索引（`shot_index[]`）。拉片表已入 Project State，角色直接从拉片表时间码按需抽帧，无需额外维护 3-5 帧预精选索引
- `LJZ-COFFEE.md` §消费映射速查：对齐修正后模板（全角色补 §角色设计序列，AD 展开为 6 项，帧用途具体到技法要点）
- `pull-sheet-layer-design.md`：**删除**。设计文档，不在运行时路径上，内容已被后续文件完全覆盖
- `pull-sheet-implementation.md`：**删除**。校准工作流+格式合规已覆盖于 `_TEMPLATE.md`，`_TEMPLATE.md` 和 `LJZ-COFFEE.md` 中的引用同步移除
- `skill_manage` 同步删除 AppData skill registry 中的副本

### 架构迁移

- `references/media/case-study-workflow.md`：从 AppData 副本迁入工作区（宪法 §Directory Layout 已预留 `media/` 为跨角色媒体知识）
- `default.md` 步骤 2.5a 引用路径更新为 `references/media/case-study-workflow.md`

### PUDONG-CAT 拉片附录 — 第二个完整拉片案例

**背景**：用户指定 PUDONG-CAT（橘猫篇·303行技法层完整）补充逐镜头拉片分析。视频 80.9s, H.264 1080p 22MB。video_analyze ×2 + ffmpeg 28帧抽帧 + vision_analyze 逐张验证。vision_analyze 发现 9/28 处 video_analyze 识别错误（32%误识率），包括3处地标完全误认（迪士尼城堡/上海天文馆/Art Deco塔楼被误识为透明走廊/梅赛德斯中心/中华艺术宫）。

**修改**：
- `references/cases/PUDONG-CAT.md`：新增 §拉片附录（13组场景/28镜头/28分镜帧），约 340 行，含完整技术参数+9处vision纠正标注
- `references/cases/assets/PUDONG-CAT/frame_*.jpg`：28 张逐镜头关键帧
- 拉片表按 `_TEMPLATE.md` §拉片附录 标准格式

**vision_analyze 纠正项**（9 处）：
- 镜头 3 地面文字：有"PUDONG SHANGHAI"→无文字，仅东方明珠投影
- 镜头 5 空间：电梯内→电梯厅（门外有呼梯按钮）
- 镜头 8 建筑：透明走廊→上海迪士尼奇幻童话城堡
- 镜头 9 建筑：梅赛德斯奔驰文化中心→上海天文馆（三体结构）
- 镜头 10 建筑+姿态：中华艺术宫+猫站立→Art Deco塔楼+猫挂降落伞漂浮
- 镜头 16 格式：四分屏四国美食→单帧全俯视红烧肉+米饭
- 镜头 19 动作+元素：猫吹蒲公英+右侧有飞鸟→猫爪按压蒲公英，无飞鸟
- 镜头 23 色调定性：全片暖色最高潮→冷色调主导（夜空深蓝#050A15占70%+面积）
- 镜头 25 内容：双圆孔租房面试→猫眼虹膜超近特写（木纹视觉错觉）

### 绑定

- 拆解管线和拉片层分镜图：拆解管线逐镜头抽帧（与案例库同构，default.md §2.5b），案例库预抽+内嵌

---

