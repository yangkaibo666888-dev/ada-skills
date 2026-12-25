# Codex Hatch Pet

## 来源区分

- 本技能属于 Codex 侧（OpenAI 出品，本地 `codex_*`）。老大提示词里说用 Codex 或 OpenAI 的技能时用本侧；说用 Claude 或 Superpowers 时改用 `claude_*` / `superpowers_*`，不要混用。未指定来源时按任务适配度选。

## 本地安装

- 上游原文在 ~/workspace/openai-skills-toolkit/vendor/openai-skills/skills/.curated/hatch-pet ，含 SKILL.md、references 和 scripts，Apache-2.0 许可，仓库是 https://github.com/openai/skills 。

- 动手前先读上游原文的对应部分，本文件只做 Muse 适配，冲突时以老大的要求和 Muse 工具现状为准。

## 什么时候用

- 老大给头像或角色图，要做成会动的电子宠物精灵图，带多组动作时。

## Muse 适配做法

- 生图环节用 Muse 的 media 工具按上游 references/animation-rows.md 逐行动画生成，同一角色锁定同一参考图。

- 拼图、校验和预览用上游 scripts 里的 compose_atlas.py、validate_atlas.py、make_contact_sheet.py，它们已在本地 vendor。

- 交付前看 QA contact sheet 检查每行动画连贯性和透明边距，pet.json 打包格式按上游 codex-pet-contract.md。

## 容易踩的坑

- 上游目标格式是 Codex 宠物，交付给老大时同时给通用精灵图和预览 GIF，不要只给 Codex 包。

- 逐行生成最容易角色漂移，先定基准图再生成其余行。

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Hatch Pet 上游仓库](https://github.com/openai/skills) 是原文出处，细节不确定时先查本地 vendor 原文，再查官网。
