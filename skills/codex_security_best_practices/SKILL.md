# Codex Security Best Practices

## 来源区分

- 本技能属于 Codex 侧（OpenAI 出品，本地 `codex_*`）。老大提示词里说用 Codex 或 OpenAI 的技能时用本侧；说用 Claude 或 Superpowers 时改用 `claude_*` / `superpowers_*`，不要混用。未指定来源时按任务适配度选。

## 本地安装

- 上游原文在 ~/workspace/openai-skills-toolkit/vendor/openai-skills/skills/.curated/security-best-practices ，含 SKILL.md、references 和 scripts，Apache-2.0 许可，仓库是 https://github.com/openai/skills 。

- 动手前先读上游原文的对应部分，本文件只做 Muse 适配，冲突时以老大的要求和 Muse 工具现状为准。

## 什么时候用

- 老大明确要求安全审查、安全报告或按安全规范写代码时。

## Muse 适配做法

- 先识别语言和框架，再读上游 references 里对应的那一份，如 React、Next.js、FastAPI、Django、Flask、Express 或 Go。

- 报告按严重程度排序，每条给位置、风险和可落地的修复，不要只列原则。

- 只做防御性审查和修复，不提供攻击利用细节。

## 容易踩的坑

- 普通代码审查不要触发本技能，避免把每次改代码都变成安全报告。

- 不在报告里复述真实密钥，看到疑似泄露只报位置并建议轮换。

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Security Best Practices 上游仓库](https://github.com/openai/skills) 是原文出处，细节不确定时先查本地 vendor 原文，再查官网。
