# Changelog 归档原文 — 0.36.7–0.32.0

> 本文件是 2026-12-13 移入归档的 `CHANGELOG.md` 原文对应版本的逐字切片，不要在此新增条目，新条目写回 `CHANGELOG.md`。下文是历史记录：旧文件名、旧字段名、当时计数与旧指令多已失效；当前规则以同目录 `CHANGELOG.md` 为准。总索引见同目录 `CHANGELOG-ARCHIVE-0.1.0-0.36.7.md`。

---

# Changelog — 版本变更日志

> 记录每次修改的动机、内容、影响范围、迁移指南。
> 每次 git commit 涉及实质改动时同步更新此文件。
> 格式：`## [version] — YYYY-MM-DD`

---

## [0.36.7] — 2026-09-30

### README 版式调整：实测成片前置

**背景**：用户要求将「实测成片」（成片结果）调整到「项目实测」（制作过程截图）之前——成片优先、先看结果。

**改动**：
- `README.md` / `README.en.md`：「实测成片 / Rendered Shots」节移至「项目实测 / Project Showcase」节之前；版本行更新

**影响范围**：2 文件（双 README 节序调整，不含版本矩阵）。

**验证**：节点顺序复核（成片 → 实测 → 工作流）· build_index 0/0 · EOL 0 MIXED · 线上 raw 复核随推送。

**迁移**：无。

---
## [0.36.6] — 2026-09-30

### 实测成片上架：3 段渲染镜头（GIF 内联循环 + MP4 在线播放）

**背景**：用户挑选 3 段实测渲染镜头（项目共渲染 13 镜）→ README 新增「实测成片」展示（用户批准：GIF 内联 + 点击看原片方案）。

**改动**：
- `docs/preview/guangdong-slipper/renders/`（新增）：3 段 MP4 原片直拷不改码（s1/shot_p3 · s2/shot_p5 · s3/shot_p10，共 ≈12MB）；Pages 在线播放（S2/S3 含立体声）
- `docs/images/renders-0{1,2,3}-*.gif`（新增 3 张）：600px / 10fps / 128 色 GIF 预览（合计 ≈9.7MB，自动循环）
- `README.md` / `README.en.md`：新增「实测成片 / Rendered Shots」节（GIF 内联 + 点击 → MP4）；版本行更新
- `.gitignore`：`!docs/**/*.mp4` 例外（`*.mp4` 全局忽略为既有设计）

**影响范围**：12 文件（新增 6 = MP4 ×3 + GIF ×3；修改 6 = 双 README / .gitignore / SKILL / CONSTITUTION / CHANGELOG，不含本条目）。

**验证**：GIF 目检（抽帧无色带 / 马赛克；抖动克制）· MP4 直拷字节一致 · 线上播放与链接复核（6 链接）· build_index 0/0 · EOL 0 MIXED。

**迁移**：无。

---
## [0.36.5] — 2026-09-30

### 拉片表上架：Phase 1 拆解页在线预览 + README 06 升级可点击

**背景**：Phase 1 拉片分析同样产出了完整 HTML（`shotlist_v1.html`）——按 01–04 同款「图 = 页面截屏 + 点击打开完整页」待遇上架（用户拍板：方案 A）。

**改动**：
- `docs/preview/guangdong-slipper/reference/`（新增预览包）：`shotlist_v1.html` + 80 帧（按页面引用精确打包，2.97MB）；自包含、无外部依赖
- `docs/images/gallery-06-reference-deconstruction.jpg`：画廊 06 图更换为拉片表截图（1239×1495；标题 + 拆解说明 + 完整第 1 节）
- `README.md` / `README.en.md`：06 行改为「图 → 链接拉片表完整页」（与 01–04 同款）；引言改「点击 01–04、06」；版本行更新

**影响范围**：87 文件（新增 81 = reference 预览包；修改 6 = 双 README / 06 图替换 / SKILL / CONSTITUTION / CHANGELOG，不含本条目）。

**验证**：拉片表预览包本地渲染 80/80 全载零损坏 · 隐私扫描 clean（html 无本机路径）· build_index 0 errors / 0 dead links · EOL 0 MIXED · Pages 链接随推送复核（shotlist + gallery-06）。

**迁移**：无。

---
## [0.36.4] — 2026-09-30

### 项目实测画廊：README 实拍截图（单列）+ GitHub Pages 在线预览

**背景**：一次完整实测（guangdong-slipper《把广东省拖拍成奢侈品大片》90s 棚拍广告全链路）后画廊解冻——用户拍板（①6 图 ②单列布局 ③B 方案最完整在线预览）；README 从纯文字升级为实拍画廊 + 可点开的完整成品页。

**改动**：
- `docs/images/`（新增 6 张实拍截图 · 1185px 宽）：分镜总览 / 分镜中段 / 编译预览（S01 展开态）/ 文学剧本（标题页+场景1）/ 成片封面（竖+横合成）/ 参考视频拆解（拉片帧阵列）
- `docs/preview/guangdong-slipper/`（新增自包含在线预览包）：分镜页 + 编译预览（原生 details 手风琴）+ 文学剧本 + 24 张压缩帧（1200px / q5）+ 参考海报；HTML 副本引用改写（.png→.jpg）
- `README.md` / `README.en.md`：新增「项目实测」单列画廊节（6 图 + 图注 + 01–04 点击在线预览）+ 目录树登记 docs/ 行 + 版本行更新
- `.nojekyll`（新增）：Pages 静态直出（跳过 Jekyll 对 md 的渲染处理）
- `.gitignore`：docs/ 图片白名单例外（`!docs/**/*.png` / `!docs/**/*.jpg`，沿既有 assets/examples / cases/assets 例外惯例）
- `CONSTITUTION.md`：目录树登记 docs/ + 版本尾注 v0.36.4

**影响范围**：41 文件（新增 35 = docs 34 + .nojekyll；修改 6 = 双 README / CONSTITUTION / SKILL / CHANGELOG / .gitignore，不含本条目）。

**验证**：预览包本地渲染实测（分镜 19/19 · 编译预览 51/51 图全载零损坏 · accordion 19 组正常）· 隐私扫描（三个 HTML 无本机路径）· build_index 0 errors / 0 dead links · EOL 0 MIXED · Pages 随推送启用并复核链接。

**迁移**：无。

---
## [0.36.3] — 2026-09-29

### 仓库质量门：GitHub Actions CI（语法 / 索引 / 契约）

**背景**：公开仓库质量门补全（用户 2026-09-29 批准，包 3）—— 此前检查依赖本地会话手动执行；CI 上线后每次 push / PR 自动验证。

**改动**：
- `.github/workflows/quality-gate.yml`（新增）：Python 3.11 —— ① 全脚本语法检查（compileall）② build_index --check --deps（死链门禁）③ 示例项目 × schema 契约校验（Draft 2020-12 含 meta-schema 自检；依赖 pyyaml + jsonschema）
- `README.md` / `README.en.md`：目录树登记 CI 行
- `CONSTITUTION.md`：目录树登记 .github/workflows/ + 版本尾注

**影响范围**：4 文件（3 改 + 1 新增，不含本条目与版本矩阵）。

**验证**：本地 dry-run 三步骤全过（compileall ✓ / build_index 0 errors 0 dead links ✓ / 契约 2 示例 0 errors + meta-schema OK ✓）· YAML 解析 ✓ · CI 首跑经 gh run 复核 ✓

**迁移**：无（纯基础设施新增）。

---
## [0.36.2] — 2026-09-29

### 仓库门面收口：README 中英双语重写 + MIT LICENSE + 仓库描述更新

**背景**：公开仓库门面刷新（用户 2026-09-29 批准——画廊另批、About 采用调整版文案）。README 冻结于 v0.8.1（54 文件 / 16 案例 / 7 阶段旧口径 + registry.yaml 幽灵）；仓库无 LICENSE（GitHub 判定 NULL）与英文版；仓库描述为旧格式（非家庭惯例「中文｜English」）。

**改动**：
- `README.md`：全量重写（13 节骨架）——38 案例 / 6 角色 / 8+1 阶段 / 4 导出格式口径更新；通用 Agent Skills 定位（适配任何 AI Agent，Hermes 仅示例）；新增产出 / 门禁 / 开发自检 / 致谢 / 许可证节
- `README.en.md`（新增）：同结构英文版 + 语言互链
- `LICENSE`（新增）：MIT © 2026 Jiang Yong Luo
- `CONSTITUTION.md`：目录树登记 README.en.md / LICENSE 两行 + 版本尾注
- GitHub About：description 更新（调整版中文｜English 文案）

**影响范围**：5 文件（README 重写 + README.en 新增 + LICENSE 新增 + CONSTITUTION + 版本矩阵）。

**验证**：互链双向核 ✓ · 相对链接死链核 ✓ · git grep MIT 核（无第三处）✓ · EOL 保持 ✓ · build_index --check --deps 0/0 ✓ · gh description 读回 ✓

**迁移**：无（纯文档层；脚本 / schema / 管线零改动）。

---
## [0.36.1] — 2026-09-29

### 债务清偿 D2：validate_state 字幕绑定软检查（B-3 缓解第三腿补齐）

**背景**：F 轮债务扫描新发现——评估报告 §2.3 B-3（挂载孤儿）三条缓解中「validate_state 软检查」未实现（F2 批次未动 validate_state.py）。裁定 D2:a——补齐：镜像 check_first_frame_registry 模式，Phase 7 非阻塞软检查。

**改动**：
- `scripts/validate_state.py`：新增 `check_subtitle_bindings`（Phase 7 软检查——① panel_id 悬挂（无对应 storyboard panel）→ 警告；② 无 panel_id 未绑定条目计数 → 警告；均非阻塞）+ 接入 `validate()` 第 8 项

**影响范围**：1 文件 +48/−0 行（不含本条目与版本矩阵）。

**验证**：单测 6 例（空 / 无字幕 / 悬挂 / 未绑定 / 正常 / 混合）全 PASS + 内容断言 ✓ · 双项目 phase 2–7 回归与基线一致（wes-cat P7 保持 1 条既有警告、guangzhou 0，字幕检查零新警告）✓ · 注入副本（绑定存在）零新警告 ✓ · py_compile ✓ · build_index --check --deps 0/0 ✓ · EOL 保持（LF）✓

**迁移**：无破坏性变更（纯新增软检查；无字幕项目行为不变）。

---

## [0.36.0] — 2026-09-29

### 债务清偿 D1：示例数据 × schema 枚举对齐 — storyboard[].layout additive 扩展（扫描驱动）

**背景**：F 轮债务扫描（b01acf6..3ed32cc 区间 + 全仓）新发现——`assets/examples/` 两个示例项目各 4 处 `storyboard[].layout` 使用 `extreme-wide` / `extreme-close-up` / `medium-close-up`，超出最小枚举（wide / close-up / medium / detail / establishing）；此前校验口径（双项目）未覆盖示例。裁定 D1:a——按实测值 additive 扩展枚举（示例教学产物不动）。

**改动**：
- `assets/schemas/project-state.json`：`storyboard[].layout` enum additive +3 值（extreme-wide / extreme-close-up / medium-close-up）+ description 注记（生成门禁仅依赖 wide / establishing）

**影响范围**：1 文件 +1/−1 行（不含本条目与版本矩阵）。

**验证**：meta-schema (Draft 2020-12) ✓ · jsonschema 四口径——wes-cat 0/0 · guangzhou 0/0（保持）· sci-fi-short 4→0 · studio-ad-full 4→0（仅修复项、零新增）✓ · build_index --check --deps 0/0 ✓ · EOL 保持（LF）✓

**迁移**：无 —— 枚举放宽（additive），既有数据零影响。

---

## [0.35.1] — 2026-09-29

### F3.1：音频适配参数回填 — 官方文档核实（需求 C 续）

**背景**：v0.35.0 交付时两处适配章节为「📄 拟制」；用户提供官方文档链接（MiniMax 音乐生成 / 火山 DoubaoVoice 音频生成 HTTP）→ 按文档回填参数。未实测（专项试跑后升级 ✅）。

**改动**：
- **audio-gen-routing.md**：
  - §适配：MiniMax Music 3.0——端点 `POST https://api.minimax.cn/v1/music_generation`、`music-3.0` 模型族（Token Plan / 付费，RPM 120）、`prompt`（≤2000）/ `lyrics`（结构标签；非纯音乐必填 ≤3500）/ `is_instrumental` / `lyrics_optimizer` / `audio_setting`（44100 · 256000 · mp3）/ `output_format`（hex / url 24h）参数表 + 官方调用示例；**收录可用性公告**（2026-08-20 起付费接口不对新用户开放、免费接口停止——替代：MiniMax Audio 产品 / 开源模型 `MiniMax-Music3`（HF / ModelScope））
  - §适配：配音（TTS）——火山 DoubaoVoice 音频生成：端点 `POST https://openspeech.bytedance.com/api/v3/tts/create`、`X-Api-Key` 鉴权、`seed-audio-1.0`（16 语种 + 时间轴控制）、`text_prompt` 三模式（纯文本 / 参考音频 `@音频N`≤3 / 参考图片≤1）、`audio_config`（format / sample_rate / speech_rate / loudness_rate / pitch_rate / `enable_subtitle` 词级时间戳）、单次 ≤120s、水印与内容制作信息字段 + 与 `sound.narration` 映射建议（专项细化）
  - §音频路线选择：新增「音乐可用性提示」段
- **downstream-integration.md**：MiniMax / 火山方舟两行更新（含可用性警示与开源替代）

**影响范围**：2 文件 +版本矩阵。

**验证**：官方文档双源抓取成功（r.jina.ai 渲染通道，MiniMax 8.1KB / 火山 7.8KB）✓ · EOL 保持 ✓ · build_index 0/0 ✓

**迁移**：无（文档内容更新，无 schema / 管线变更）。

---

## [0.35.0] — 2026-09-29

### 批次 F3：视频配乐与配音 — 可选路线 + 解耦（需求 C）

**背景**：三项新需求裁定 C 组——路线询问 Phase 5 末尾（C1）；音轨文件 registry + 清单 audio_gen（C2）；新建 audio-gen-routing.md（C3）；执行边界＝仅编译指令 + 编译后询问引导；音乐首批适配 MiniMax Music 3.0；配音规划火山方舟·暂不测试（C4）；sound.narration 对象化（C5）；询问规则镜像 + 商用授权行（C6）；sound 命名漂移随批修正（D1）。

**改动**：
- **新增 `references/audio-gen-routing.md`**：§音频路线选择（R1 native / R2 external / R3 none / R4 mixed）+ §未适配模型处理 + §音轨登记规则 + §适配：MiniMax Music 3.0（📄 拟制·待专项）+ §适配：配音（火山方舟规划）+ 商用授权提示
- schema：顶层 `audio_gen`（route / music{target_model, brief, segments} / voice{target_tool, params, lines} / sfx{sources} / _meta）；`sound.narration` 对象（8 参数）；`file_registry.asset.asset_type` 枚举 + `audio`
- fields.yaml：audio_gen ×4 + sound.narration + sound 3 条补注册（music_refs / narration_language / silence_usage）+ file_registry.asset 描述更新
- default.md：Phase 5 产出行命名修正 + 步骤 3b（音频路线询问）；Phase 7.5 输入/产出 + 步骤 4h + 步骤 7b（音频模型引导）
- sound-designer.md：产出位置命名修正 + sfx_notes + 旁白模板对象化注记 + 音频生成 brief 能力
- tool-matrix.md / CONSTITUTION（目录树 + 数据流框线）：命名漂移修正 + audio-gen-routing 入树
- reference-image-over-text.md：资产协议表 + 音频资产行
- model-compiler.md：输入表 + §音频编译（分支 + 对轨纪律）
- validate_state.py：资产检查支持 `audio` 类型/前缀
- script-storyboard.html + export_html.py：声音设计区（music / refs / narration / silence / sfx / 路线；无声音项目自动隐藏）

**影响范围**：13 文件（12 改 + 1 新增）+317/−15（不含本条目与版本矩阵）。

**验证**：meta-schema ✓ · 双项目 0/0 ✓ · fields 79 路径解析（余 1 设计性）✓ · EOL 0 MIXED ✓ · py_compile ×2 ✓ · 资产检查 audio 单元 1/1 ✓ · **渲染冒烟**（有/无声音双态：声音区正确显隐、0 占位符泄漏）✓ · build_index 0/0 ✓

**迁移**：无破坏性变更（全 additive）；声音文档命名对齐实现（旧文档名 sfx_map / silence_strategy / reference_tracks 废止——测试项目旧数据不迁移，随 deprecated 双轨）。

---

## [0.34.0] — 2026-09-29

### 批次 F2：视频字幕文案 — 解耦层 + 故事板联动（需求 B）

**背景**：三项新需求裁定 B 组——顶层 `subtitles[]` 解耦（B1）；下游交付＝编译 spec + 展示（B2，SRT 后续可选）；panel 为主挂载 + scene 兼容（B3）；属性最小集 serif/sans · bottom/top/center · zh/en/bilingual（B4）；文案来源 dialogue 派生默认 + design/narration 可选 + 审核纳入（B5）。

**改动**：
- schema：新增顶层 `subtitles[]`（optional）——subtitle_id / panel_id（主挂载）/ scene_id / text_zh / text_en / language_mode / font_family / position / source / timing_note / speaker；`model_compilation.subtitles[]`（字幕合成 spec：名义时间轴 + 样式 + style_note）
- fields.yaml：注册 `subtitles` + `model_compilation.subtitles`（version_added 0.34.0）
- default.md：Phase 4 产出行 + 步骤 1b（Writer 派生/手写字幕）+ 审核字幕检查；Phase 6 输入/产出行 + 步骤 2b（panel 绑定）；Phase 7 确认门禁文案含字幕；Phase 7.5 输入/产出 + 步骤 4g + 步骤 8 核对
- script-storyboard.html + export_html.py：卡片新增 `_subtitles` 字幕行（`build_subtitle_line`：文本 / 语言·字体族·位置；未绑定条目跳过）
- script-compilation.html：shot 卡片新增「字幕（烧录 spec）」块
- model-compiler.md：新增 §字幕合成 spec（纪律：**字幕不进 video prompt**；挂载孤儿警告；SRT 后续可选）
- verification-checklist.md：字幕三项检查（悬挂 / dialogue 一致性 / 双语匹配）

**影响范围**：8 文件 +161/−11（不含本条目与版本矩阵）。

**验证**：meta-schema ✓ · 双项目 0/0 ✓ · fields 71 路径解析（余 1 设计性）✓ · EOL 0 MIXED ✓ · py_compile ✓ · **渲染冒烟**（注入测试字幕：故事板卡片 + 编译预览块渲染正确、未绑定条目跳过）✓ · build_index 0/0 ✓

**迁移**：无破坏性变更（全 additive；无字幕项目行为不变）。

---

## [0.33.0] — 2026-09-29

### 批次 F1：参考图/生图产物资产化（需求 A）

**背景**：三项新需求评估 18 项决策点全部获裁定（2026-09-29）；F1 = 需求 A「参考图与分镜生图资产化管理」——asset_type 分开枚举（character / product / key_shot / prop（预留））+ 资产生成门禁 + char_ / prod_ / shot_ / prop_ 命名。

**改动**：
- schema：`file_registry` 条目新增 `asset` 三键（全 optional additive）——`asset_type`（character 关键人物形象 / product 产品主体 / key_shot 关键分镜（含场景和道具）/ prop 关键道具（预留）；分开枚举、可扩展）、`asset_id`（char_ / prod_ / shot_ / prop_ 前缀）、`is_canonical`（代表图标记，每资产至多 1；角色优先级：用户原照 > 生成图）
- fields.yaml：注册 `file_registry.asset`（version_added 0.33.0）
- default.md：Phase 3.5 新增步骤 0.5「资产生成门禁」（候选清单 → 用户决策「是否生成 + 范围」）；步骤 3 补三视图资产化形式；新增 3b 产品资产图；步骤 3.5 补 `asset` 登记与 canonical 规则；Phase 6 步骤 5b 补 key_shot `asset` 键（`shot_p<panel_id>`）
- image-gen-routing.md：注入规则补产品/道具资产行；登记回写补 asset 三键
- model-compiler.md：5 槽 P4 补 canonical 道具解析；多模态引用映射补资产协议行
- reference-image-over-text.md：新增 §资产引用协议（四类资产表 + canonical 优先级 + 双轨回退解析）
- validate_state.py：新增 Phase 7 软检查 `check_asset_registry`（枚举合法性 / 前缀一致性 / canonical 唯一性；非阻塞）

**双轨兼容**：无 `asset` 键的条目按既有命名约定解析（行为与 v0.32.x 一致）；旧命名（cat_ref 等）零破坏。

**影响范围**：7 文件 +121/−9（不含本条目与版本矩阵）。

**验证**：meta-schema (Draft 2020-12) ✓ · 双项目 wes-cat 0/0、guangzhou 0/0 ✓ · fields 69 路径解析（仅设计性 `_meta_per_section`）✓ · EOL 各文件约定保持 0 MIXED ✓ · py_compile ✓ · validate_state Phase 7 冒烟 + 资产检查正例 4/4 ✓ · build_index --check --deps 0/0 ✓

**迁移**：无破坏性变更（全 additive）。

---

## [0.32.1] — 2026-09-29

### 债务清偿批次 E：Schema script 段缺口群 + 文档一致性（扫描驱动）

**背景**：v0.32.0 基线债务扫描（账本 §11.14）——8 项独立复核 + handoff 六项开放项逐项核查 + v0.31.0..v0.32.0 提交审计（12 项复核全过）后，两批获准实施（E1/E2）；README 刷新、视频侧本地通道实测、build_index G5 升级未获批准（维持现状）。

**E1 — Schema 补缺（T1 类残余缺口群）**：
- `assets/schemas/project-state.json`：
  - `script.character_bible[]` 补完整定义（character_id / name / identity{archetype, personality, background, motivation, flaw, role_arc} / voice{speech_style, pace, catchphrase, vocal_quality}）——writer.md §角色身份定义模板 + 双项目实测结构
  - `script.synopsis`、`script.scenes[].summary / emotional_curve / narrative_function` 补定义（按实测）
  - `vfx.transitions[].to_scene` → `["integer", "null"]`（收官转场无目标场景；guangzhou 旧数据 1→0 闭环）
- `metadata/fields.yaml`：新注册 4 条（synopsis / summary / emotional_curve / narrative_function；version_added=0.2.0 实证值）+ vfx.transitions 注记

**E2 — 文档一致性（7 文件 17 处）**：
- 阶段数口径统一「8 阶段 + 1 预留」6 处（default.md 标题 / CONSTITUTION 目录注释 / fast-track 2 处 / 两个 examples README）
- `narrative_structure` → `structure`（与 schema/fields.yaml/实测数据三方一致）4 处：CONSTITUTION 数据流框线 / default.md 2 处 / writer.md
- 措辞对齐 2 处：`slug/setting/summary` → `scene_title/location/summary`（default.md + CONSTITUTION 框线，框线等长保持）
- `volcano-engine-integration.md` 与 D0 实测对齐 7 处：@ 示例 → `first:URL` 形式 / flag 表 @ 标注 bug / Workaround 段补 2026-09-29 实测更新（图侧 `ref:file://D:/` 钉定、视频侧未实测）/ 裸模型名 3 处补全版本号

**未处置（未批准/维持）**：README 刷新（v0.8.1 冻结 N1）；视频侧本地通道实测；build_index G5 升级；SKILL.md 字符豁免维持（≈3,754 字符）；180 条技法相似警告维持。

**影响范围**：9 个文件（E1 2 文件 +75/−2；E2 7 文件 +19/−17；不含本条目）。

**验证（全部实测）**：meta-schema (Draft 2020-12) ✓ · 双项目 jsonschema 校验 wes-cat 0/0、guangzhou 1→0 ✓ · fields.yaml 68 路径解析（余 1 设计性 `_meta_per_section`）✓ · EOL 各文件按既有约定保持（0 MIXED）✓ · build_index --check --deps 0/0 ✓ · 残留扫描归零（README/CHANGELOG 保留项除外）✓

**迁移**：无破坏性变更（全 additive；to_scene null 为类型放宽）。

---

## [0.32.0] — 2026-09-29

### 批次 D：生图模型路由（解耦）+ 参考图直连生图 + 生图产物入编译链

**背景**：批次 C 后仍有两条断链——①参考图无法注入生图模型（分镜生图）；②生图产物（moodboard / 分镜图）无法进入编译链喂视频模型。用户裁定：**解耦**（不锁 Seedream；镜像视频侧 §模型选择 路由；先让用户选生图模型；skill 无参数的查模型文档）。

**新增**：
- `references/image-gen-routing.md`：生图模型路由与适配中枢——选择流程（镜像 model-compiler §模型选择）+ 适配章节（「适配：Seedream」✅ 2026-09-29 实测钉定；「适配：ComfyUI」📄 归纳）+ 参考图注入规则 + 未适配模型处理（读官方文档）+ 扩展指南
- Project State 顶层 `image_gen`（optional）：生图模型选择落点（`target_model` 自由字符串、不设 enum）
- `storyboard[].refs_used`（optional）：panel 生成输入的溯源
- `model_compilation.shots[].panel_id`（optional）：first_frame_ref 解析键

**修改**：
- `references/pipelines/default.md`：Phase 3.5 新增步骤 0（生图模型选择）+ 生成注入参考图 + 步骤 3.5 产物登记；Phase 3 步骤 4 改造；Phase 6 步骤 5 注入 + 新增 5b 登记（原子动作）；Phase 7 选项 C 覆盖规则；Phase 7.5 步骤 4f 解析指针；跨阶段依赖补行
- `references/model-compiler.md`：§多模态引用映射（first_frame_ref 解析规则 + first_frame / reference_image 分工澄清）+ 输入表 / 标签表 / 5 槽表更新 + 干跑清单 +2
- `scripts/validate_state.py`：Phase 7 软检查——已生成未登记的 panel → WARNING（非阻塞）
- `scripts/export_html.py`（v0.4.1）+ `assets/templates/export/script-compilation.html`：编译预览多模态引用映射扩展（首帧 / 尾帧行 + 未注册标记）
- `SKILL.md` / `CONSTITUTION.md` / `metadata/fields.yaml` / `references/media/image-gen-guide.md` / `references/downstream-integration.md`：路由入树 + 字段注册 + 交叉链接 + 版本矩阵

**D0 实测钉定（2026-09-29，Windows / arkcli v1.0.1）**：
- **通道**：`--input 'ref:file://D:/<正斜杠路径>'`（两斜杠 + 盘符）✅ 实测通过（单 / 双参考）；`@路径` 全系 ✗（invalid port，v1.0.1 未修复）；三斜杠 `file:///` ✗；`data:` ✗
- **参数**：Seedream 4.5 `--modality image` / `--size 2048x2048`（下限 ≈3.69M px）/ 多参考 ✓ / 输出固定名 `ark-gen.jpeg`（须改名）/「AI生成」水印不可去（`--watermark=false` 无效）
- **陷阱**：dry-run `validated: true` 不检验真实可跑性（以真实运行为准）；`arkcli docs *` 需 ARK_DOCS_MCP_URL（未配置）
- **成本**：2 张测试图（批准预算内）

**影响范围**：12 个文件（+325/−32，不含本条目）。

**迁移**：无破坏性变更（新字段全 optional；旧项目零迁移；first_frame 缺失仅软警告）。

---
