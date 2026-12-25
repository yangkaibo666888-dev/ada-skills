# Codex Define Goal

## 来源区分

- 本技能属于 Codex 侧（OpenAI 出品，本地 `codex_*`）。老大提示词里说用 Codex 或 OpenAI 的技能时用本侧；说用 Claude 或 Superpowers 时改用 `claude_*` / `superpowers_*`，不要混用。未指定来源时按任务适配度选。

## 本地安装

- 上游原文在 ~/workspace/openai-skills-toolkit/vendor/openai-skills/skills/.curated/define-goal ，含 SKILL.md、references 和 scripts，Apache-2.0 许可，仓库是 https://github.com/openai/skills 。

- 动手前先读上游原文的对应部分，本文件只做 Muse 适配，冲突时以老大的要求和 Muse 工具现状为准。

## 什么时候用

- 老大给出涨粉、搞钱、做副业这类含糊目标，或要新建、细化一个长期目标时。

## Muse 适配做法

- 先读本地上游 SKILL.md 的提问框架，一次只问一个关键问题，把目标收敛成可量化结果。

- 定义好后用 Muse 的 goals 技能和 user_goal 工具落盘，不要只停留在聊天里。

- 写清成功证据、范围边界和复查节奏，活动量不等于成果。

## 容易踩的坑

- 不要替老大编数字指标，量级和期限要他确认或明确标注为建议。

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Define Goal 上游仓库](https://github.com/openai/skills) 是原文出处，细节不确定时先查本地 vendor 原文，再查官网。
