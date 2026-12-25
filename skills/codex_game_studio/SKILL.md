# Codex Game Studio

## 来源区分

- 本技能属于 Codex 侧（OpenAI 出品，本地 `codex_*`）。老大提示词里说用 Codex 或 OpenAI 的技能时用本侧；说用 Claude 或 Superpowers 时改用 `claude_*` / `superpowers_*`，不要混用。未指定来源时按任务适配度选。

## 本地安装

- 上游原文在 ~/workspace/openai-skills-toolkit/vendor/openai-plugins/plugins/game-studio ，含 SKILL.md、references 和 scripts，Apache-2.0 许可，仓库是 https://github.com/openai/plugins 。

- 动手前先读上游原文的对应部分，本文件只做 Muse 适配，冲突时以老大的要求和 Muse 工具现状为准。

## 什么时候用

- 老大要做能玩的网页游戏，需要策划、选引擎、做素材和试玩测试一整条流水线时。

## Muse 适配做法

- 默认 2D 走 Phaser，明确要 3D 才上 Three.js 或 React Three Fiber，选型依据读上游 references/engine-selection.md。

- 上游插件含 game-studio 与 game-playtest 两个子技能和精灵图脚本，做素材时直接用本地 vendor 里的脚本。

- 成品做成 Muse 空间交付老大试玩，试玩清单按上游 playtest-checklist 过一遍再交付。

## 容易踩的坑

- 先做出能玩的核心循环再堆素材，不要一上来做大世界。

- 移动端触控和帧率要在真机尺寸下验，不要只看桌面预览。

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Game Studio 上游仓库](https://github.com/openai/plugins) 是原文出处，细节不确定时先查本地 vendor 原文，再查官网。
