# Codex Security Threat Model

## 来源区分

- 本技能属于 Codex 侧（OpenAI 出品，本地 `codex_*`）。老大提示词里说用 Codex 或 OpenAI 的技能时用本侧；说用 Claude 或 Superpowers 时改用 `claude_*` / `superpowers_*`，不要混用。未指定来源时按任务适配度选。

## 本地安装

- 上游原文在 ~/workspace/openai-skills-toolkit/vendor/openai-skills/skills/.curated/security-threat-model ，含 SKILL.md、references 和 scripts，Apache-2.0 许可，仓库是 https://github.com/openai/skills 。

- 动手前先读上游原文的对应部分，本文件只做 Muse 适配，冲突时以老大的要求和 Muse 工具现状为准。

## 什么时候用

- 老大明确要对某个代码库或项目做威胁建模、排查攻击面时。

## Muse 适配做法

- 先摸清仓库结构和数据流，再按上游 references 的模板写 Markdown 威胁模型。

- 每条架构判断标注证据出处，假设单独列明，不要写成通用清单。

- 缓解措施按性价比排序，落到具体文件和配置。

## 容易踩的坑

- 这是防御性分析，不写可直接复用的攻击步骤。

- 范围先跟老大确认，整个仓库和单个模块的深度完全不同。

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Security Threat Model 上游仓库](https://github.com/openai/skills) 是原文出处，细节不确定时先查本地 vendor 原文，再查官网。
