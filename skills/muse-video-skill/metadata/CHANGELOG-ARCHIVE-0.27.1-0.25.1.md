# Changelog 归档原文 — 0.27.1–0.25.1（原文顺序：0.25.0 在 0.25.1 之前）

> 本文件是 2026-12-13 移入归档的 `CHANGELOG.md` 原文对应版本的逐字切片，不要在此新增条目，新条目写回 `CHANGELOG.md`。下文是历史记录：旧文件名、旧字段名、当时计数与旧指令多已失效；当前规则以同目录 `CHANGELOG.md` 为准。总索引见同目录 `CHANGELOG-ARCHIVE-0.1.0-0.36.7.md`。

---

## [0.27.1] — 2026-06-18

### Director 门控角色专项审核覆盖

**背景**：v0.27.0 全链路审计发现 Director 在 4 个门控点（Phase 2/3/4/5）缺乏角色专项审核指令。通用 APPROVE 条件不覆盖 identity 具体性/voice 可翻译性，存在系统性盲区。

**修改**：
- `director.md` Agent Prompt「你必须」：新增角色专项质量检查清单（4 个 Phase 各 1 条）
- `director.md` Agent Prompt「你不得」：新增「character_bible identity 泛化时不得 approve Phase 2」
- `default.md` Phase 2/3/4/5 审核节点：各追加 1 行角色专项检查提示

### 其他

- 新增 `audit-handoff-v0.27.0.md`：全链路审计 handoff 文件

---

## [0.27.0] — 2026-06-18

### 方案 A — 角色身份层（character_bible）跨角色闭环

**背景**：`visual_dev.character_design[]` 只有视觉维度（visual_profile + wardrobe）。角色身份（性格/背景/动机/说话方式）不存在于任何结构化数据源。Writer P4、DP P4、Sound P5 各自从 visual_profile 逆推身份，产生不一致风险。根源在 Phase 2 Writer 产出场景时提到了角色但没有定义角色是谁——AD 在信息真空里做视觉设计。

**方案**：Phase 2 Writer 新增产出 `script.character_bible[]`（identity + voice），AD P3 将其翻译为视觉，Writer P4 + Sound P5 以 character_bible 为权威源而非逆推 visual_profile。

**修改文件**：

| # | 文件 | 改动类型 | 核心变化 |
|---|------|---------|---------|
| **1** | `metadata/fields.yaml` | 新增 | `script.character_bible` 字段，affected_roles=[writer, art-director, sound-designer]，phases=[2,3,4,5] |
| **2** | `writer.md` §宪法约束 | 修正 | 区分 P2/P4 角色：P2 读 vision→产出 character_bible，P4 读 character_bible+character_design |
| **3** | `writer.md` §角色身份定义 | 新增 | identity 模板（archetype/personality/background/motivation/flaw/role_arc）+ voice 模板 + 字段消费关系表 |
| **4** | `writer.md` Agent Prompt | 修正 | P2 加 character_bible 产出指令；P4 消费从 character_design[] 改为 character_bible[].voice + character_design[] |
| **5** | `art-director.md` §宪法约束 | 修正 | 追齐 Phase 3 实际输入：加 script.logline + script.scenes[] + character_bible[] |
| **6** | `art-director.md` §角色视觉翻译 | 新增 | identity→visual_profile 映射表 + identity→wardrobe 映射规则 + 应用规则 |
| **7** | `art-director.md` Agent Prompt | 修正 | 角色消费从「盲填 checklist」改为「读 character_bible → §映射表翻译 → 填 checklist」 |
| **8** | `sound-designer.md` §宪法约束 | 修正 | 加读 script.character_bible[] |
| **9** | `sound-designer.md` §角色声音签名 | 扩充 | 新增 character_bible.voice→声音签名映射（权威源）；visual_profile 降为辅助维度（仅步音 Foley） |
| **10** | `sound-designer.md` Agent Prompt | 修正 | 消费从 character_design[] 改为 character_bible[].voice + character_design[] |
| **11** | `default.md` Phase 2/3 | 同步 | Phase 2 产出表加 character_bible[]；Phase 3 输入表加 character_bible[]；Phase 2 操作序列加 2b 步骤 |
| **12** | `scripts/prompt_assembler.py` | 新增 | expand_each 支持 script.character_bible |
| **13** | `writer.md` §角色驱动对白 | 修正 | 技法段触发行从 `visual_dev.character_design[]` 改为 `character_bible[].voice + character_design[]`——与 Agent Prompt L266 对齐 |

### 拆解管线聚合维度扩展 — 5→6 维度（条件性）

**背景**：v0.27.0 完成角色消费全链路闭合后，拆解管线步骤 2.5d 的聚合维度暴露出两个缺口：① 缺角色维度（character）—— Writer P2 产 character_bible、Art Director P3 做 character_design、DP P4 和 Sound P5 也消费角色数据；② color 维度命名太窄——Art Director 现在管色调+场景搭建。

**修改文件**：

| # | 文件 | 改动 | 核心变化 |
|---|------|------|---------|
| **14** | `default.md` Phase 1 步骤 2.5b+d | 修正 | 2.5b 拉片表字段 `7→9`（调色→色调+场景、+角色、+特效）；2.5d 聚合维度 `5→6`：`narrative / cinematography / color+scene / character（如有角色） / sound / vfx`。拉片表字段与聚合维度形成 1:1 映射 |
| **15** | `video-deconstruction-pipeline.md` | 同步 | 拉片表字段 + 聚合维度对齐 default.md；`color+scene_composition`→`color+scene` 统一命名 |
| **16** | `pull-sheet-layer-design.md` 实施要点 #6 | 更新 | 标记已完成，记录新维度列表和角色条件性提取逻辑 |

---

## [0.26.3] — 2026-06-18

### P0 修正 + P1 — 角色消费全链路闭合（技法下沉架构版）

**背景**：v0.26.2 的 P0 在 Writer/DP Agent Prompt 中嵌入了角色消费的 HOW 细节（如「高瘦→低角度」「哑光→柔光」），违反了 `skill-maintenance.md` 陷阱 4b 的设计规则——Agent Prompt 应只声明 WHAT（读什么、参考哪节），HOW 细节应下沉到技法库子节。同时 P1（Sound Designer 角色消费 + has_characters 管线结构化）尚未执行。

**方案**：从 `fields.yaml` 元数据修正出发，按 `skill-maintenance.md §四` 标准顺序执行全链路修正。

**修改文件**：

| # | 文件 | 改动类型 | 核心变化 |
|---|------|---------|---------|
| **1** | `metadata/fields.yaml` | 修正 | `visual_dev.characters` → `affected_roles` 加 dp+sound-designer，`affected_phases` 加 5；sound-designer 统计 7→8 |
| **2** | `writer.md` §宪法约束 | 修正 | 读列表显式加 `visual_dev.character_design[]`（如有角色） |
| **3** | `writer.md` §对白技巧 | 新增 | §角色驱动对白（年龄/性格/背景→对白映射表 + 应用规则） |
| **4** | `writer.md` Agent prompt | 瘦身 | 角色消费 4 行 HOW 细节 → 1 行引用 `§角色驱动对白` |
| **5** | `dp.md` §宪法约束 | 修正 | `visual_dev.*` 显式列出 `character_design[]` |
| **6** | `dp.md` §灯光方案 | 新增 | §角色材质与灯光（哑光/亮面/透明/深色→灯光策略） |
| **7** | `dp.md` §构图 | 新增 | §角色体型与构图角度（体型→构图 + 标志物→特写时机） |
| **8** | `dp.md` Agent prompt | 瘦身 | 角色消费 5 行 HOW 细节 → 1 行引用两技法段 |
| **9** | `sound-designer.md` §宪法约束 | 修正 | `visual_dev.*` 显式列出 `character_design[]` |
| **10** | `sound-designer.md` §音效体系 | 新增 | §角色声音签名设计（性格/年龄/体型/口头禅→声音映射表） |
| **11** | `sound-designer.md` Agent prompt | 重写 | +场景地点 ambience + 角色消费 1 行引用 + 声音同质化禁止 |
| **12** | `default.md` Phase 1 | 新增 | 产出表加 `director_notes.has_characters`（bool/null）；操作序列加提取步骤 4b |
| — | `director.md` | 未修改 | vision 模板已有「角色需求」字段，Agent prompt 保持 5 条干净 |

**架构决策**：
- 角色消费 HOW 细节从 Agent Prompt 移除，下沉到各 role doc 技法库子节（§角色驱动对白 / §角色材质与灯光 / §角色体型与构图角度 / §角色声音签名设计）
- `has_characters` 由管线（default.md Phase 1）提取，不污染 Director Agent Prompt
- 修正从 `fields.yaml` 元数据开始（声明消费者），而非从 Agent Prompt 打补丁

**上游**：v0.26.2（P0：Writer/DP Agent Prompt 场景地点+角色消费初始版）
**下游**：Writer Phase 4（对白）、DP Phase 4（镜头/灯光）、Sound Designer Phase 5（声音签名）
**迁移**：无破坏性变更。技法段为新增内容，Agent Prompt 瘦身不改变行为语义。

---

## [0.26.2] — 2026-06-18

### P0 — Writer/DP Agent Prompt 场景地点+角色消费；Director Vision 模板新增核心场景/地点

**背景**：当前 Director Vision 模板无「在哪拍」字段。下游 Writer/DP 各自猜测场景，导致对白缺乏空间语境、灯光缺乏真实光源动机。角色同理——Director 说「有角色」→ Art Director 产出角色设计 → 但 Writer/DP 的 Agent Prompt 里没有消费角色设计的指令。

**方案**：三文件联动，构建完整的「场景地点 → 角色 → 下游消费」逻辑链。

| # | 文件 | 改动类型 | 核心变化 |
|---|------|---------|---------|
| **P0-1** | `writer.md` §Agent 注入 Prompt | 替换 | 「你必须」7→9 条（+场景地点消费、+角色对白风格匹配含年龄/性格/背景三维）；「你不得」4→5 条（+角色语气一致性反约束） |
| **P0-2** | `dp.md` §Agent 注入 Prompt | 替换 | 「你必须」7→9 条（+场景地点→光源动机、+角色 visual_profile/wardrobe 四维消费）；「你不得」4→5 条（+忽略角色体型特征禁止项） |
| **P0-3** | `director.md` §Vision 模板 | 插入 | 新增「核心场景/地点」段落（场景数量预估 + 场景 N 地点/氛围 + 场景约束），插入在「核心信息」与「风格参考」之间 |

**设计原则**：
```
Director P1: "在哪拍" → 核心场景/地点
  ├─→ Writer: 场景地点 → 对白语境（咖啡厅=近距离私密，太空站=空旷紧迫）
  ├─→ DP:     场景地点 → 可用光源类型（室内/户外/太空）
  └─→ Art Director: 地点锚点 → 空间布局真实依据

Director P1: "有角色" → Art Director 产出 visual_dev
  ├─→ Writer: 年龄/性格/背景 → 对白风格匹配
  └─→ DP:    visual_profile/wardrobe → 构图角度/特写时机/灯光色温
```

**上游**：无（三个角色均可独立读取 director_notes.vision）
**下游**：Writer Phase 2/4（对白生成）、DP Phase 4（镜头/灯光方案）
**迁移**：无破坏性变更。新增字段不改变现有 Agent 行为，仅增强约束精度。

### CHANGELOG 补录 — v0.26.1 场景文档视觉策略参数

- 补录 commit `e090718`（4 scene docs + _TEMPLATE 补全 Art Director 视觉策略参数）到 v0.26.1 条目，原 CHANGELOG 仅记录了 art-director.md / default.md / fields.yaml 而遗漏场景文档变更。

---

## [0.26.1] — 2026-06-18

### Art Director 职责扩展 — 通用场景搭建（scene_composition）

**背景**：Phase 3 Art Director 产出色调/风格/情绪/人物/world_building，但 world_building 限定 sci-fi 场景。场景搭建（空间布局/核心道具/视觉重心）没有通用归属，散落在 Writer/DP 之间。

**方案**：新增 `visual_dev.scene_composition[]` 作为 Phase 3 通用产出——Art Director 为每个场景定义前/中/远景布局、核心道具、视觉重心和深度策略。不限场景类型，sci-fi 项目的 world_building 在其上叠加。

**变更概要**：

| 类别 | 变更 |
|------|------|
| **art-director.md** | 职责表 + 新增 §场景搭建模板（JSON 模板 + 决策树 + 视觉重心优先级 + AD/DP 分工）；§世界观标注为叠加层；常见错误 + Agent prompt 更新 |
| **default.md** | Phase 3 产出字段 + 操作序列步骤 3b；Phase 6 分镜消费点提及 scene_composition |
| **fields.yaml** | 注册 `visual_dev.scene_composition` + `visual_dev.world_building`（补此前缺失条目） |

**上游**：无（Phase 3 新增产出）
**下游**：DP（构图焦点）、Phase 6 分镜（panel.art_direction）、Phase 7 组装（prompt_assembler 后续追加）
**迁移**：无破坏性变更。现有 Project State JSON 无 scene_composition 字段，工具按空数组处理。

### 场景文档视觉策略参数补全

**背景**：Art Director Phase 3 新增 `scene_composition` 产出需要各场景类型提供配套的视觉策略参数（空间布局/深度策略/核心道具/色彩策略/材质方向/视觉重心优先级/空间情绪），供 Writer/DP/Sound Designer 按场景类型加载消费。

| 文件 | 变更 |
|------|------|
| `scenes/sci-fi.md` | 新增 §视觉策略 子节（空间布局/深度策略/核心道具/色彩策略/材质方向/视觉重心优先级/空间情绪） |
| `scenes/studio-ad.md` | 新增 §视觉策略 子节（同上 7 维） |
| `scenes/product-demo.md` | 新增 §视觉策略 子节（同上 7 维） |
| `scenes/logo-animation.md` | 新增 §视觉策略 子节（同上 7 维） |
| `scenes/_TEMPLATE.md` | 新增视觉策略模板 + Agent 使用说明补 AD Phase 3 加载指令 |

**上游**：Phase 3 Art Director scene_composition 产出
**下游**：Writer/DP/Sound Designer 按场景类型加载角色参数时同步消费视觉策略
**迁移**：无破坏性变更。现有 Project State JSON 无视觉策略字段，工具按空处理。

### P1 收尾 — scene_composition 下游消费补全（7 点）

| # | 消费点 | 变更 |
|---|--------|------|
| 1 | `default.md` Phase 3 step 1 | `色调规则 + 风格库` → `色调规则 + 风格库 + 场景搭建模板` |
| 2 | `fast-track.md` 阶段A 产出 | `（色调+风格）` → `（色调+风格+场景搭建）` |
| 3 | `phase_gates.yaml` Phase 4 warn_if_empty | 新增 `- visual_dev.scene_composition` |
| 4 | `prompt_assembler.py` fill_template() | 新增 `expand_each` for `visual_dev.scene_composition` + `visual_dev.world_building` |
| 4b | `prompt_assembler.py` _fallback_template() | 新增 §Visual Development（Scene Composition + World Building）渲染段 |
| 5 | `dp.md` §角色定位 | 输入说明：Art Director 产出 → 含 scene_composition（视觉重心 → 构图决策） |
| 5b | `dp.md` §构图决策树 | 前置消费引用：先读取 scene_composition 视觉重心/空间布局，构图在其上叠加 |
| 6 | `scenes/sci-fi.md` §世界观规则模板 | 标注 scene_composition 是基础层，sci-fi 科技规则在其上叠加 |
| 7 | `prompt_assembler.py` build_hyperframes_config() | scenes_cfg 新增 `spatial_layout/core_props/visual_focus/depth_strategy` 字段，通过 scene_composition lookup 填入 |

---

## [0.26.0] — 2026-06-18

### 架构一致性优化 — 场景参数下沉 + SCENE_TYPES 动态化 + 元数据工具化

**背景**：CONSTITUTION 被反转——Role doc 持有场景特定参数表（dp.md L90-97 / writer.md L145-152 / sound-designer.md L78-85），而非 Scene doc 自包含。加场景需碰 8 文件，核心问题是必须项远超 2 个。

**方案**：场景参数下沉到 scene doc、SCENE_TYPES 从硬编码改为 SKILL.md 路由树动态解析、手动 YAML 元数据替换为工具驱动。

**变更概要**：

| 类别 | 变更 |
|------|------|
| **场景参数下沉** | 4 个 scene doc 新增「角色参数」节（灯光策略 + 情绪曲线 + 音效密度）；3 个 role doc 删除场景参数表，替换为 scene doc 引用 |
| **SCENE_TYPES 动态化** | `build_index.py` 从 SKILL.md 路由树解析场景类型（新增 `parse_scene_types_from_skill_md()`）；`_TEMPLATE.md` 场景值改为引用 SKILL.md |
| **元数据工具化** | 新建 `scripts/inventory.py`（动态文件清单，替代 registry.yaml）；`build_index.py --check --deps`（死链接检测，替代 dependencies.yaml）；删除 `metadata/registry.yaml` + `dependencies.yaml`；`fields.yaml` enum_values 标注自动生成 |
| **CONSTITUTION 修订** | 元数据治理章从手动 3-YAML → 工具驱动；Directory Layout 更新；版本号 bump |

**新增文件**：
- `scripts/inventory.py` — 动态文件清单（160 行，支持 --json / --deps / --list-roles）

**删除文件**：
- `metadata/registry.yaml` — 713 行手动文件注册表
- `metadata/dependencies.yaml` — 149 行手动依赖图

**修改文件**（共 12 个）：
- `references/scenes/{studio-ad,product-demo,logo-animation,sci-fi}.md` — +120 行场景参数
- `references/roles/{dp,writer,sound-designer}.md` — -24 行场景表，+9 行引用指令
- `scripts/build_index.py` — +117 行（动态 SCENE_TYPES + --deps + --list-scenes）
- `references/cases/_TEMPLATE.md` — 场景值引用 SKILL.md
- `metadata/fields.yaml` — enum_values 自动生成，affected_roles/phases 修正
- `CONSTITUTION.md` — 63 行修订
- `SKILL.md` — 版本号 v0.25.1 → v0.26.0

**影响**：
- 加场景从 8 处 → 2 处（scene doc + SKILL.md 路由树加一行）
- SCENE_TYPES 从 4 副本硬编码 → SKILL.md 路由树为唯一权威源
- 元数据从手动维护 → 工具自动扫描

**迁移指南**：
- 无需迁移。所有 38 案例 frontmatter 未变，INDEX.md 生成结果一致。
- 新增场景类型时：创建 `references/scenes/<type>.md` + 在 SKILL.md 路由树加一行 → `build_index.py --check` 自动识别。

## [0.25.0] — 2026-06-16

### 重大变更 — INDEX.md 自动化（build_index.py）

**背景**：INDEX.md 的 6 张交叉引用表（710+ 项手动映射）长期由 Agent 手动维护，每新增案例需修改 6-7 张表，经常出现遗漏、重复和技术名不一致。3 个 INDEX 修复 commit 证明了手动维护的不可持续性。

**方案**：所有案例文件增加 YAML frontmatter，INDEX.md 由 `scripts/build_index.py` 自动生成。

**新增文件**：
- `scripts/build_index.py` — 核心索引生成脚本（629 行）
  - 从案例 YAML frontmatter 读取元信息 + 技法标签 + 风格 + 场景关联
  - 自动生成全部 6 张交叉引用表
  - 内置校验器：检测命名不一致（编辑距离）、重复 ID、缺失必填字段
  - 三种模式：`--check`（CI）、`--write`（生成）、`--diff`（预览）
- `scripts/migrate_to_frontmatter.py` — 一次性迁移脚本（260 行）
  - 解析 38 个旧案例的「元信息」表和「技法标签」段
  - 自动生成 YAML frontmatter 并插入案例文件

**修改文件**：
- `references/cases/*.md` — 全部 38 个案例增加 YAML frontmatter
  - 技法自动从旧格式迁移（解析成功率 100%）
  - 清理 8 处 substring containment 命名不一致（如 "微观史诗"→"微观史诗叙事"）
- `references/cases/INDEX.md` — 从手动变成自动生成产物（869→996 行）
  - 新 INDEX.md 标注 "本文件由脚本自动生成，禁止手动编辑"
  - SOP 更新为 `python scripts/build_index.py --write`
- `SKILL.md` — v0.24.0→0.25.0，新增「INDEX.md 自动化」章节
- `metadata/registry.yaml` — Total files 72→75, Phase 3: 12→13

**案例 YAML frontmatter 格式**：
```yaml
---
id: BR2049
name: 银翼杀手2049
type: film
year: 2017
director: Denis Villeneuve
primary_scene: sci-fi
secondary_scene: studio-ad
tags: [巨物美学, 单一光源, 色彩叙事]
techniques:
  narrative: [沉默对白, 巨物美学叙事]
  cinematography: [单一光源, 环形构图]
  color: [色彩叙事, 雾霾黄+霓虹蓝]
  vfx: [粒子氛围, 全息投影]
  sound: [合成器低音+留白]
  creative: []
styles: [cyberpunk, epic, gritty, dreamy]
scene_relations:
  extra_strong: []
  extra_reference: [studio-ad]
---
```

**迁移指南**：
- 已有案例：已自动迁移完毕，无需手动操作。
- 新增案例：按 `_TEMPLATE.md` 创建后，运行 `python scripts/build_index.py --check && python scripts/build_index.py --write`。
- 修改案例技法：编辑 frontmatter → 运行 build_index.py → commit 案例文件 + INDEX.md。
- **禁止手动编辑 INDEX.md** — 所有数据来源于案例 frontmatter。

**校验能力**：
- ✅ 0 errors, 180 warnings（warnings 检测到 710+ 项技法中存在的命名漂移）
- 8 处高置信度 substring containment 重复已修复
- 剩余 180 条 warnings 大部分为跨角色技法共享通用词的误报（如 "无对白叙事" vs "无对白纯视觉叙事" 是不同技法）

### 影响范围
- 受影响文件：SKILL.md, INDEX.md, registry.yaml, CHANGELOG.md, 全部 38 个案例文件
- 新增文件：scripts/build_index.py, scripts/migrate_to_frontmatter.py
- 下游影响：无。INDEX.md 格式向后兼容，Agent 查询方式不变。
- 工作流变化：新增案例时不再手动更新 6 张 INDEX 表 → 只需填写 YAML frontmatter + 运行脚本。

### 后续修复 — v0.25.0 发布后（2026-06-17）

- **build_index.py**：`=` → `→`（INDEX.md header 文案统一连接符风格）
- **_TEMPLATE.md**（5 个 fix commit）：
  - YAML frontmatter 格式修正：注释移出 frontmatter、缩进/行内注释清理、Block Style 规范化
  - setext heading 渲染误判：行19 `---` → `***` + `extra_reference: []` 与 `---` 间加空行
  - `extra_strong`/`extra_reference` 恢复 `[]` 占位（与 `styles`/`creative` 一致）
- **build_index.py**：防御 `null` `scene_relations`（None → `[]`）

## [0.25.1] — 2026-06-17

### 场景类型硬校验

- **build_index.py**：`validate()` 新增场景类型校验 —— `primary_scene` 非空且必须在 `SCENE_TYPES` 中，`secondary_scene` 非空同理
- **WKW-ML.md**：`primary_scene` 从 `custom（艺术电影 / art-film）` → `custom`，"艺术电影"追加到 tags
- **PIXAR-LOGO.md**：`secondary_scene` 从 `animation` → `studio-ad`（animation 是否加入 SCENE_TYPES 待后续决策）
- **_TEMPLATE.md**：`primary_scene` / `secondary_scene` 说明行追加场景约束提示

---

