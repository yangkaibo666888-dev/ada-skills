# Claude Academy Guide

## 来源区分

- 本技能属于 Claude 侧（本地 `claude_*` / `superpowers_*`）。老大提示词里说用 Claude 或 Superpowers 的技能时用本侧；说用 Codex 或 OpenAI 时改用 `codex_*`，不要混用。未指定来源时按任务适配度选。

## 本地安装

- 上游原文在 ~/workspace/claude-skills-toolkit/vendor/anthropics-skills/skills/academy-guide ，含 SKILL.md 及附带脚本或参考文件，来源是 Anthropic 官方 anthropics/skills。
- 动手前先读上游原文的对应部分，本文件只做 Muse 适配，冲突时以老大的要求和 Muse 工具现状为准。

## 什么时候用

- 老大问怎么学 Claude、某功能怎么用、要培训或入门资料时。

## Muse 适配做法

- 只在强匹配时推荐上游目录里的课程，不编造课程名和链接；老大在赶任务时先把任务做完，教程推荐放最后且可有可无。

## 容易踩的坑

- 不要每条回复都硬塞教程；老大问的是 Muse 产品问题时先查 Muse 文档，不要混淆两个产品。
- 上游面向 Claude Code，工具名和路径要翻译成 Muse 的，不要原样粘贴；技能里不写密钥和个人事实。

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [anthropics/skills](https://github.com/anthropics/skills) 是原文出处，细节不确定时先查本地 vendor 原文，再查官网。
