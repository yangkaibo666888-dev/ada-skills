# Changelog — 版本变更日志

> 记录每次实质改动的动机、内容、影响范围与迁移指南；每次涉及实质改动的 git commit 同步更新此文件。
> 格式：`## [version] — YYYY-MM-DD`，最新条目在最前。升版本时 `SKILL.md` / `CONSTITUTION.md` / 本文件三处版本号必须一致，最新条目版本号与 git tag 一致。
> 0.1.0–0.36.7 的完整原始条目（逐版文件清单、验证记录、案例技法明细）已移入同目录归档，见文末 Detail Files；本文件保留当前仍成立的规则、兼容约定与逐版简史。两者对「现在是什么样」说法不一致时，以本文件为准。

## [0.36.7] — 2026-09-30

README 版式调整：`README.md` / `README.en.md` 的「实测成片 / Rendered Shots」节移至「项目实测 / Project Showcase」节之前——成片优先、先看结果。迁移：无。

## 当前状态（截至 0.36.7，2026-09-30）

### 管线与角色

- Default 管线为 **8 阶段 + 1 预留**：1 需求沟通 → 2 内容梳理 → 3 视觉开发 → 3.5 风格定样（条件性：2–3 张场景 moodboard + 每角色 1–2 张概念图，用户看图确认后锁定风格）→ 4 脚本 → 5 声音方向 → 6 分镜 → 7 组装+调优 → 7.5 模型编译 → 8 下游工具引导（预留未建设，仅引导不执行，建设遵循「机场指示牌」原则）。Fast-Track 合并阶段 2+3+4 一稿过，不含 Phase 7.5。
- 每阶段角色产出经 Director 审核，修改 ≤2 轮。REVISE 按严重度标注：CRITICAL 两轮未修复 → REJECT；SUGGESTION 两轮未修复 → APPROVE with conditions；NITPICK 不消耗 loop 配额。Director 在 Phase 2/3/4/5 有角色专项检查，`character_bible` identity 泛化时不得 approve Phase 2。
- Phase 7 的 HTML storyboard 是唯一最终确认关卡（确认 / 就地修改 / 定向重生成 / 完整回退四选项 + 30s 默认通过）；确认的参考图经 `file_id` 锁定进编译。导出在确认门禁之后（步骤 7），显式询问格式（分镜技术表 Excel / 文学剧本 HTML / 视频封面），门禁中已生成的 HTML storyboard 不重复导出。封面在门禁通过后由用户显式选择生成，数据取 `project.*` / `visual_dev.*` / `storyboard[]`，不依赖 `model_compilation`，零费用，建议发布前生成。
- Phase 6 显式询问是否调用 image_gen 生成分镜图（跳过时给回退提示），可选获取免版权实景参考图。Phase 1 步骤 2.5 是参考视频拆解子流程（获取 → 预处理 → 逐镜头拉片表 → 校准 → 聚合确认），聚合 6 个条件性维度：narrative / cinematography / color+scene / character / sound / vfx；下载失败告警并问替代方案，不降级不猜测。稀疏镜头索引 `shot_index[]` 已删除，角色直接按拉片表时间码抽帧。
- 角色身份以 `script.character_bible[]`（identity + voice，Writer Phase 2 产出）为权威源：Art Director Phase 3 按映射表翻译为视觉，Writer Phase 4 与 Sound Phase 5 读 bible，不从 `visual_profile` 逆推。Director Vision 含「核心场景/地点」；`director_notes.has_characters`（bool/null）由管线 Phase 1 提取，不进 Director prompt。
- Art Director Phase 3 通用产出 `visual_dev.scene_composition[]`（前/中/远景、核心道具、视觉重心、深度策略），sci-fi 的 `world_building` 是其上的叠加层。色调方案带 `visual_cause`：情绪标签必须翻译为光的方向/色温/强度/大气效果等视觉参数，不许只用情绪形容词（CHAI 反主观化规则），`mood` 保留不替代。
- Agent Prompt 只声明 WHAT（读什么、参考哪节），HOW 细节下沉到各角色技法子节（如 §角色驱动对白、§角色材质与灯光、§角色体型与构图角度、§角色声音签名设计）。字段消费关系先改 `metadata/fields.yaml` 元数据，再改各角色文档。
- 场景参数（灯光策略、情绪曲线、音效密度、视觉策略 7 维）自包含在场景文档里，角色文档只引用。新增场景类型只需建 `references/scenes/<type>.md` + 在 `SKILL.md` 路由树加一行；`build_index.py` 从路由树动态解析 `SCENE_TYPES`，路由树是唯一权威源。现有场景类型：studio-ad / logo-animation / product-demo / sci-fi / custom（animation 不是场景类型）。
- `SKILL.md` 不再强制 ≤3,000 字符（2026-09-28 用户指示，效果优先）。

### 数据与兼容

- `assets/schemas/project-state.json` 是所有角色的唯一共享接口。0.30.0 以来的字段扩展全部 additive 且 optional，旧项目零迁移；例外与双轨兼容见下「迁移与兼容」。
- 顶层 `file_registry` 是全管线参考图注册表（Phase 1 起登记，全链按逻辑名引用、不重述参考图已有内容）；`model_compilation.file_registry` 是旧路径，编译器先读顶层、回退旧路径。条目可带 `asset{asset_type, asset_id, is_canonical}`：类型 character / product / key_shot / prop（预留），ID 前缀 char_ / prod_ / shot_ / prop_，每资产至多 1 张 canonical，用户原照优先于生成图；无 `asset` 键的条目按旧命名约定解析。Phase 3.5 步骤 0.5 是资产生成门禁（候选清单 → 用户决定是否生成及范围）；key_shot 命名 `shot_p<panel_id>`，分镜生成图登记为 `first_frame_p<panel_id>`。
- 顶层 `subtitles[]` 与对白解耦：`panel_id` 为主挂载键、`scene_id` 兼容，文案默认由 dialogue 派生（design/narration 可选）。编译产出 `model_compilation.subtitles[]` 烧录 spec（名义时间轴 + 样式）；**字幕不进 video prompt**，走后期烧录。SRT 导出是后续可选，未做。
- 顶层 `audio_gen`（route / music / voice / sfx）+ `sound.narration` 对象化。音频路线在 Phase 5 末尾询问（R1 native / R2 external / R3 none / R4 mixed），Phase 7.5 编译消费并给模型引导；执行边界是只编译指令、不代生成。音轨文件登记进 `file_registry`（`asset_type: audio`）。
- 顶层 `image_gen.target_model` 是自由字符串、不设 enum；`storyboard[].refs_used` 记录 panel 生成输入溯源，`model_compilation.shots[].panel_id` 是 first_frame 解析键。`storyboard[].layout` 枚举含 extreme-wide / extreme-close-up / medium-close-up，生成门禁只依赖 wide / establishing。`vfx.transitions[].to_scene` 可为 null（收官转场）。
- `scripts/validate_state.py` 是纯读数门禁工具（`--input <project-state.json> --phase <2-7> [--quiet]`，退出码 0 通过 / 1 阻塞，规则源 `metadata/phase_gates.yaml`），管线进入 Phase 2–7 前先跑。Phase 7 有三项非阻塞软检查：首帧登记、资产登记（枚举/前缀/canonical 唯一性）、字幕绑定（悬挂 panel_id / 未绑定计数）；Phase 3 对 weight≥0.8 的角色参考图未被 characters 引用给 WARNING。
- 案例索引由 `scripts/build_index.py` 从案例 YAML frontmatter 自动生成（`--check` / `--write` / `--diff`，`--deps` 查死链），**禁止手动编辑 `references/cases/INDEX.md`**；新增案例按 `_TEMPLATE.md` 写 frontmatter 后跑 build_index。`scripts/inventory.py` 给动态文件清单。约 180 条技法相似警告大多是跨角色通用词误报，维持不处理。

### 模型路由与编译

- 生图、视频、音频三侧都解耦：先让用户选模型，未适配模型读其官方文档，不锁单一厂商。路由中枢分别是 `references/image-gen-routing.md`、`references/model-compiler.md`（§模型选择，Phase 7 子步骤 6.5 前置选择）、`references/audio-gen-routing.md`；免版权图源见 `references/free-image-sources.md`（Wikimedia Commons 免 key → Unsplash/Pexels/Pixabay 会话级 key → 请用户补充；标注来源、下载本地化）；参考图引用链权威源是 `references/reference-image-over-text.md`。
- Phase 7.5 Model Compiler 是只读消费者（不改上游数据、不发网络请求）：六段式 prompt、双层术语翻译、三套 5 槽分配（character / product / graphic）、Narrative Anchor 保留、质量标记 GOOD / DEGRADED / INSUFFICIENT（INSUFFICIENT 暂停等用户确认），已适配 Seedance 2.0；编译后导出编译预览 HTML 供用户二次确认。`prompt_trace` 存主 JSON。
- Seedream 适配 ✅ 2026-09-29 实测钉定（Windows / arkcli v1.0.1）：参考图通道用 `--input 'ref:file://D:/<正斜杠路径>'`（两斜杠 + 盘符，单/双参考均通）；`@路径` 全系报错（invalid port）、三斜杠 `file:///` 与 `data:` 均不通。Seedream 4.5 `--modality image`、`--size 2048x2048`（下限约 3.69M px）、多参考可用、输出固定名 `ark-gen.jpeg` 须改名、「AI生成」水印不可去（`--watermark=false` 无效）。dry-run 的 `validated: true` 不证明真能跑，以真实运行为准；`arkcli docs *` 需要未配置的 ARK_DOCS_MCP_URL。视频侧本地通道未实测。ComfyUI 适配是 📄 归纳、未实测。
- 音频适配参数按官方文档回填、**未实测**（📄，专项试跑后才升级 ✅）：MiniMax Music 3.0 端点 `POST https://api.minimax.cn/v1/music_generation`，`prompt` ≤2000、非纯音乐 `lyrics` 必填 ≤3500、`audio_setting` 44100/256000/mp3、输出 hex 或 24h url；注意 2026-08-20 起付费接口不对新用户开放、免费接口停止，替代是 MiniMax Audio 产品或开源 `MiniMax-Music3`（HF / ModelScope）。配音为火山 DoubaoVoice `seed-audio-1.0`，端点 `POST https://openspeech.bytedance.com/api/v3/tts/create`，`X-Api-Key` 鉴权，`text_prompt` 三模式（纯文本 / 参考音频 `@音频N`≤3 / 参考图片≤1），`enable_subtitle` 给词级时间戳，单次 ≤120s。完整参数表在 `audio-gen-routing.md`，推荐前先核可用性。
- 参考视频分析不可单信 video_analyze：LJZ-COFFEE 拉片有 6 处识别错误、PUDONG-CAT 28 镜有 9 处（32%，含 3 处地标完全误认），均靠逐帧抽帧 + vision_analyze 逐张验证纠正。校准流程固定为：先拉片表 → 用户确认 → 再批量抽帧 → 逐张验证。video_analyze 对 H.264 可用，av1 编码会 400/413；YouTube 下载可用 `--extractor-args "youtube:player_client=android"` 绕 bot 检测；成对的 1 分钟内短片合并为一个案例、提炼共性公式。

### 案例库、示例与脚本

- 案例库共 **38 个案例**，类型 8/8 全覆盖（film / commercial / short-film / music-video / animation / documentary / experimental / logo-animation），六角色维度消费。高质量案例带拉片附录（场景分组总览 + 6 角色分段 + 分镜精选帧 + 消费映射速查，帧存 `references/cases/assets/<id>/`；已有 LJZ-COFFEE 14 镜、PUDONG-CAT 28 镜）。逐案技法与盲区覆盖在各案例文件与 INDEX 里，归档里有逐版新增记录。
- 两个完整示例在 `assets/examples/`：studio-ad-full《光影之间》（5 场景 7 分镜）与 sci-fi-short《最后的记忆贩》（8 场景 8 分镜 1 角色），均可按各自 README 命令独立再生全部产出。
- 脚本：`format_script.py`、`storyboard_grid.py`（≤6 面板 2×3、≤9 面板 3×3）、`prompt_assembler.py`（产 Creative Pack 并生成 ComfyUI/HyperFrames/Kling/Runway 配置，`key_props` 为统一键名）、`export_html.py`（`--literary` / `--storyboard` / `--compilation`）、`export_xlsx.py`（需 openpyxl）、`moodboard_compare.py`、`build_index.py`、`inventory.py`、`validate_state.py`。导出共 4 种格式口径（文学剧本 HTML / 分镜 HTML / 编译预览 HTML / 分镜技术表 Excel）。
- 无外部运行时依赖（Excel 导出与 CI 契约校验除外）；下游对接 HyperFrames / ComfyUI / image_gen 等见 `references/downstream-integration.md`，交付验证清单见 `references/meta/verification-checklist.md`，媒体参考在 `references/media/`（生图指南、角色一致性 6 策略、工具矩阵、案例拆解工作流），封面与火山引擎对接分别是 `references/cover-design-guide.md` 与 `references/volcano-engine-integration.md`。

### 仓库与展示

- 双语 README（通用 Agent Skills 定位，Hermes 仅为示例；38 案例 × 六角色 × 8+1 阶段口径）、MIT `LICENSE`（© 2026 Jiang Yong Luo）、GitHub About 为「中文｜English」格式。
- 实测展示来自 guangdong-slipper《把广东省拖拍成奢侈品大片》90s 全链路：`docs/images/` 有 6 张项目实测截图 + 3 张成片 GIF 预览（600px / 10fps），`docs/preview/guangdong-slipper/` 是自包含在线预览包（分镜页、编译预览、文学剧本、24 张压缩帧、参考拉片表 `shotlist_v1.html` + 80 帧、3 段渲染 MP4 原片，项目共渲染 13 镜，S2/S3 含立体声），`.nojekyll` 让 GitHub Pages 静态直出。`.gitignore` 对 docs 下图片与 MP4 开了白名单例外（全局忽略 `*.mp4` 是既有设计）。
- CI 质量门 `.github/workflows/quality-gate.yml`（Python 3.11）：全脚本语法检查、`build_index --check --deps` 死链门禁、示例项目 × schema 契约校验（Draft 2020-12 含 meta-schema 自检），push / PR 自动跑。

## 迁移与兼容

- 旧命名双轨读取（deprecated，不迁移旧数据）：`color_palette`→`palette`（`wardrobe.color_palette` 子字段保留）、`mood_references`→`style_refs`、`character_design`→`characters`、`narrative_structure`→`structure`、场景字段 `slug/setting/summary`→`scene_title/location/summary`；声音旧名 `sfx_map` / `silence_strategy` / `reference_tracks` 已废止，旧测试数据不迁移。`characters[].visual_profile` 支持单角色 object 与群体 array 双形态，`palette[]` 支持 swatch 与场景级双风格，`visual_cause` 在 palette 与 visual_dev 双写兼容。
- 已删除、不要再引用的文件：`metadata/registry.yaml`、`metadata/dependencies.yaml`（工具驱动替代）、`references/seedance-model-compiler.md`、`pull-sheet-layer-design.md`、`pull-sheet-implementation.md`（内容已并入 `_TEMPLATE.md`）。`migrate_to_frontmatter.py` 是一次性迁移脚本。
- build_index G5 升级未获批准，截至 0.36.7 维持现状。
- 源日志无 0.17.0 条目；0.25.1 条目在归档中排在 0.25.0 之后，是原始顺序。

## 版本简史

- **[0.36.7] 2026-09-30** — README 实测成片前置（见上）。
- **[0.36.6] 2026-09-30** — 实测成片上架：3 段渲染镜头 GIF 内联 + MP4 在线播放。
- **[0.36.5] 2026-09-30** — Phase 1 拉片表上架在线预览，README 画廊 06 可点击。
- **[0.36.4] 2026-09-30** — 项目实测画廊（6 图单列）+ GitHub Pages 自包含预览包 + `.nojekyll`。
- **[0.36.3] 2026-09-29** — GitHub Actions CI 质量门（语法 / 索引 / 契约）。
- **[0.36.2] 2026-09-29** — README 中英双语重写 + MIT LICENSE + 仓库描述更新（旧 README 冻结于 0.8.1 口径至此）。
- **[0.36.1] 2026-09-29** — `validate_state` 字幕绑定软检查，补齐字幕挂载孤儿缓解的第三腿。
- **[0.36.0] 2026-09-29** — `storyboard[].layout` 枚举按示例实测值 additive 扩展三值。
- **[0.35.1] 2026-09-29** — MiniMax Music 3.0 与火山 DoubaoVoice 参数按官方文档回填（含 MiniMax 可用性公告）。
- **[0.35.0] 2026-09-29** — 批次 F3：音频配乐与配音可选路线 + `audio_gen` 解耦 + `audio-gen-routing.md`。
- **[0.34.0] 2026-09-29** — 批次 F2：顶层 `subtitles[]` 字幕解耦层 + 故事板联动 + 烧录 spec。
- **[0.33.0] 2026-09-29** — 批次 F1：参考图/生图产物资产化（asset 三键 + 生成门禁 + canonical 规则）。
- **[0.32.1] 2026-09-29** — 批次 E：schema script 段缺口群补齐 + 命名/文档一致性清偿。
- **[0.32.0] 2026-09-29** — 批次 D：生图模型路由解耦 + 参考图直连生图 + 生图产物入编译链；Seedream 通道实测钉定。
- **[0.31.0] 2026-09-28** — 批次 C：参考图引用链（顶层 `file_registry`）+ 免版权图源 + 编译预览确认 + 模型选择前置。
- **[0.30.4] 2026-09-28** — Schema 还债收尾：批次 A 五处定义补记 + characters/palette 双形态 + 旧命名全仓统一 + `key_props` 死读修复。
- **[0.30.3] 2026-06-30** — 封面生成触发时机、数据来源与零费用声明补齐。
- **[0.30.2] 2026-06-30** — Phase 7 导出移到确认门禁之后并显式询问格式。
- **[0.30.1] 2026-06-29** — Phase 6 显式询问生图、Phase 7 确认门禁、Phase 8 预留。
- **[0.30.0] 2026-06-29** — Phase 7.5 模型编译层（Model Compiler，适配 Seedance 2.0）。
- **[0.29.0] 2026-06-29** — Art Director `visual_cause` 反主观化；Phase 3.5 风格定样；SKILL.md 瘦身并拆出 downstream-integration / verification-checklist；Director REVISE 三级严重度。
- **[0.28.0] 2026-06-18** — 参考视频拆解管线闭环 + 案例拉片附录层；LJZ-COFFEE、PUDONG-CAT 拉片附录；消费映射全角色复核，两份拉片设计文档删除。
- **[0.27.1] 2026-06-18** — Director 四个门控点角色专项审核覆盖。
- **[0.27.0] 2026-06-18** — 角色身份层 `character_bible` 跨角色闭环；拆解聚合维度 5→6。
- **[0.26.3] 2026-06-18** — 角色消费 HOW 下沉技法库、Agent Prompt 只留 WHAT；Sound 角色消费与 `has_characters` 管线化。
- **[0.26.2] 2026-06-18** — Director Vision 加核心场景/地点，Writer/DP 消费场景与角色（HOW 形式次版被 0.26.3 取代）。
- **[0.26.1] 2026-06-18** — Art Director 通用场景搭建 `scene_composition` + 场景文档视觉策略参数 + 下游消费补全。
- **[0.26.0] 2026-06-18** — 场景参数下沉场景文档、SCENE_TYPES 动态化、元数据工具化（删 registry/dependencies 两 YAML）。
- **[0.25.1] 2026-06-17** — build_index 场景类型硬校验（WKW-ML / PIXAR-LOGO 场景值修正）。
- **[0.25.0] 2026-06-16** — INDEX.md 自动化：案例 YAML frontmatter + `build_index.py` 生成六张交叉引用表。
- **[0.24.0] 2026-06-16** — 案例 +4 至 38：CHANEL-NO5-FILM、COCA-COLA-HAPPINESS-FACTORY、APPLE-EVENT-LOGO、PIXAR-LOGO（LOGO 三种哲学光谱完成）。
- **[0.23.0] 2026-06-16** — NIO-10TH-LOGO，首个纯 LOGO 动画案例。
- **[0.22.0] 2026-06-16** — ACHROMA，首个 AI 全流程完整叙事短片案例。
- **[0.21.0] 2026-06-16** — MACHINE-HALLUCINATION，首个实验影像案例。
- **[0.20.0] 2026-06-16** — APPLE-EDUCATION、APPLE-EVENT-HIGHLIGHTS（品牌使命 vs 发布会集锦对照）。
- **[0.19.0] 2026-06-16** — APPLE-FLASH 双片合并案例；沉淀 av1 / YouTube 下载 / 短片合并三条教训。
- **[0.18.0] 2026-06-15** — IPAD-AIR-M4、IPHONE-AIR（场景融入 vs 悬浮美学对照）。
- **[0.16.0] 2026-06-15** — MACBOOK-NEO（入门级 + 价格锚点 + 手部交互）。
- **[0.15.0] 2026-06-15** — IPHONE17PRO（制造过程叙事）。
- **[0.14.0] 2026-06-15** — PUDONG-CAT（橘猫 POV + Wes Anderson 美学，后加拉片附录）。
- **[0.13.0] 2026-06-15** — BJIFF-SWIFT（雨燕 POV + 电影嵌套）。
- **[0.12.0] 2026-06-15** — VOLCENGINE-FL（POV 过山车 + 赛博国潮）。
- **[0.11.0] 2026-06-15** — LJZ-COFFEE（微缩城市，后加首个拉片附录）。
- **[0.10.1] 2026-06-15** — LOUVRE-MAP（猫视角双城蒙太奇，首个下载+AI 分析建案）。
- **[0.10.0] 2026-06-15** — OKGO-TOM、PIPER、KOYAANISQATSI 开 music-video / animation / documentary，类型 8/8 全覆盖。
- **[0.9.0] 2026-06-15** — 阶段门禁验证系统：`phase_gates.yaml` + `validate_state.py`。
- **[0.8.1] 2026-06-12** — README 场景覆盖表；生图指南与工具矩阵扩充（ChatGPT Image / NanoBanana / 即梦 / LibTV / TAPNOW / happyhorse）。
- **[0.8.0] 2026-06-12** — 国际标杆广告 +4 至 16：HONDA-COG、GUINNESS-SURFER、APPLE-1984、IKEA-LAMP。
- **[0.7.0] 2026-06-12** — 国际标杆广告 +4 至 12：OLDSPICE-MAN、JOHNLEWIS-PENGUIN、SONY-BALLS、VOLVO-SPLIT。
- **[0.6.0] 2026-06-12** — 硬核电影 +3 至 8：WKW-ML、WANDERING-E、PACIFIC-RIM。
- **[0.5.0] 2026-06-12** — 案例库 +4 至 5：APPLE-WH、NIKE-YCS、APPLE-DB、COSMOS-L。
- **[0.4.0] 2026-06-12** — 两个完整示例项目（studio-ad-full、sci-fi-short）。
- **[0.3.0] 2026-06-12** — 模板、核心脚本与导出脚本/模板（Markdown / HTML / Excel）。
- **[0.2.0] 2026-06-12** — 管线（default + fast-track）、六角色、四个场景、媒体参考文档。
- **[0.1.0] 2026-06-12** — 初始版：CONSTITUTION 五原则、SKILL 路由、Project State schema、案例库骨架（BR2049 首案）、字段元数据。设计决策：美术定调与人物设定合并为视觉开发、新增声音指导角色、Creative Package JSON 标准化、案例六表交叉索引、HTML+Excel 导出。

## 新增条目格式

新条目加在最新条目之前，并同步更新「当前状态」与「版本简史」；条目本身按下面模板写，动机、影响范围、迁移不要省：

```markdown
## [X.Y.Z] — YYYY-MM-DD

### 新增
-

### 修改
-

### 删除
-

### 影响分析
- 受影响的文件：...
- 受影响的字段：...
- 需要迁移的内容：...

### 迁移指南
1. ...
2. ...
```

## Detail Files

- `metadata/CHANGELOG-ARCHIVE-0.1.0-0.36.7.md`（与本文件同目录）— 0.1.0–0.36.7 全部原始条目的逐字归档：逐版动机、文件清单与行数、验证记录、案例技法与盲区明细、拉片纠正项、决策出处。需要查某一版具体改了哪些文件、当时如何验证、某案例为何收录、或旧字段/旧文件名的来历时，用 `muse.read` 打开它；日常判断当前规则只读本文件即可。
