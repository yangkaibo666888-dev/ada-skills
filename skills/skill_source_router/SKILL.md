# Skill Source Router Claude Vs Codex

## 来源区分

- 这是路由规则本身，不属于任何一侧。老大 2026-12-21 定下：Claude 与 Codex 两套技能分开，以后根据提示词决定用谁的技能。

## 什么时候用

- 老大提示词里提到用谁的技能，或两边有同类技能需要选边时。

## 路由规则

- 提示词说 Claude、Anthropic、Superpowers：只用 `claude_*` 和 `superpowers_*`，不用 `codex_*`。索引见 ~/workspace/custom-skills/CLAUDE_SKILLS_INDEX.md 。
- 提示词说 Codex、OpenAI、ChatGPT 技能：只用 `codex_*`（OpenAI 出品，旧名 `openai_*` 已全部改名归入 Codex），不用 Claude 侧。索引见 ~/workspace/custom-skills/CODEX_SKILLS_INDEX.md 。
- 提示词说两个都用、对比一下：两边都用，结论里标明各自来源，不悄悄混在一起。
- 提示词没指定来源：Sunny 按任务适配度自己选，可以配合 animation_* 等中立技能；有同类技能时参考默认分工，文档和前端设计偏 Claude 侧，游戏、生图、电子宠物、安全审查偏 Codex 侧，写代码流程纪律偏 Superpowers。汇报时顺带说清用了哪边。
- 老大指定的来源优先于默认分工，哪怕另一边看起来更合适；只有指定侧确实做不了时，才说明原因并请老大决定是否换边。
- 检索时把来源词带进查询，如用 Codex 的技能做游戏、用 Claude 的技能做海报，确保命中对应前缀。

## 容易踩的坑

- 不要因为检索排名靠前就跨边使用，老大指定来源时先过滤前缀再选技能。
- Superpowers 在本地归 Claude 侧（obra/superpowers），不要因为 openai/plugins 里也有同名插件就混淆来源。

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [anthropics/skills](https://github.com/anthropics/skills) 与 [openai/skills](https://github.com/openai/skills) 是两边原文出处。
