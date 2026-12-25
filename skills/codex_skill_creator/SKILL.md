# Codex Skill Creator

## 来源区分

- 本技能属于 Codex 侧（OpenAI 出品，本地 `codex_*`）。老大提示词里说用 Codex 或 OpenAI 的技能时用本侧；说用 Claude 或 Superpowers 时改用 `claude_*` / `superpowers_*`，不要混用。未指定来源时按任务适配度选。

## 本地安装

- 上游原文在 ~/workspace/openai-skills-toolkit/vendor/openai-skills/skills/.system/skill-creator ，含 SKILL.md、references 和 scripts，Apache-2.0 许可，仓库是 https://github.com/openai/skills 。

- 动手前先读上游原文的对应部分，本文件只做 Muse 适配，冲突时以老大的要求和 Muse 工具现状为准。

## 什么时候用

- 老大要新建或改一个技能、把截图里的技能装进本地库、或把一次成功做法沉淀成可复用流程时。

## Muse 适配做法

- 先用 `muse.skill_search` 查已有技能，能改旧的就不新建近似重复的。

- Muse 本地技能格式是 ~/workspace/custom-skills/<snake_name>/ 下的 skill.yaml 加 SKILL.md，照 /opt/muse/skills/custom-connector-setup/templates/skill/ 模板写，不要照抄上游的 agents/openai.yaml。

- description 写清做什么和什么时候触发，细节放 references 或脚本，正文保持精简。

- 写完用 `muse.skill_search` 验证能检索到，再向老大汇报分类和位置。

## 容易踩的坑

- 上游原文面向 Codex，路径和工具名要翻译成 Muse 的，不要原样粘贴。

- 技能里不写密钥和个人事实，事实进记忆，方法进技能。

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Skill Creator 上游仓库](https://github.com/openai/skills) 是原文出处，细节不确定时先查本地 vendor 原文，再查官网。
