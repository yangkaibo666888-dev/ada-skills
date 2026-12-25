# Codex OpenAI Docs

## 来源区分

- 本技能属于 Codex 侧（OpenAI 出品，本地 `codex_*`）。老大提示词里说用 Codex 或 OpenAI 的技能时用本侧；说用 Claude 或 Superpowers 时改用 `claude_*` / `superpowers_*`，不要混用。未指定来源时按任务适配度选。

## 本地安装

- 上游原文在 ~/workspace/openai-skills-toolkit/vendor/openai-skills/skills/.curated/openai-docs ，含 SKILL.md、references 和 scripts，Apache-2.0 许可，仓库是 https://github.com/openai/skills 。

- 动手前先读上游原文的对应部分，本文件只做 Muse 适配，冲突时以老大的要求和 Muse 工具现状为准。

## 什么时候用

- 老大问 OpenAI 产品、API、模型选型或升级迁移，需要官方依据时。

## Muse 适配做法

- 优先查 developers.openai.com 等官方域名，用 browser.search 和 browser.open 取证并附引用。

- 模型和价格这类易变信息必须现查，不要凭记忆报。

- 上游 references 里的 latest-model 和 upgrade-guide 只作线索，以官网当前页面为准。

## 容易踩的坑

- 查不到官方依据就明说，不要拿二手博客冒充官方文档。

- Muse 自身的问题查 Muse 文档，不要混进 OpenAI 资料。

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [OpenAI Docs 上游仓库](https://github.com/openai/skills) 是原文出处，细节不确定时先查本地 vendor 原文，再查官网。
