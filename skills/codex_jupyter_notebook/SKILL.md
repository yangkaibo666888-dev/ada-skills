# Codex Jupyter Notebook

## 来源区分

- 本技能属于 Codex 侧（OpenAI 出品，本地 `codex_*`）。老大提示词里说用 Codex 或 OpenAI 的技能时用本侧；说用 Claude 或 Superpowers 时改用 `claude_*` / `superpowers_*`，不要混用。未指定来源时按任务适配度选。

## 本地安装

- 上游原文在 ~/workspace/openai-skills-toolkit/vendor/openai-skills/skills/.curated/jupyter-notebook ，含 SKILL.md、references 和 scripts，Apache-2.0 许可，仓库是 https://github.com/openai/skills 。

- 动手前先读上游原文的对应部分，本文件只做 Muse 适配，冲突时以老大的要求和 Muse 工具现状为准。

## 什么时候用

- 老大要数据分析、实验记录或教学型 notebook，数据、图表和结论放一起时。

## Muse 适配做法

- 本地环境在 ~/workspace/openai-skills-toolkit/.venv，已装 JupyterLab 4.7、ipykernel 和 nbformat。

- 新建 notebook 用上游 scripts/new_notebook.py 和 assets 里的实验或教程模板，不要从空白硬写 JSON。

- 交付前实际执行一遍全部 cell，图表和结论要对得上，随机过程固定种子。

## 容易踩的坑

- notebook 里不留密钥和个人数据，输出过大时清理后再交付。

- 只写代码不写结论的 notebook 对老大没用，每段分析后加一句人话总结。

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Jupyter Notebook 上游仓库](https://github.com/openai/skills) 是原文出处，细节不确定时先查本地 vendor 原文，再查官网。
