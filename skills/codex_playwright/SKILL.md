# Codex Playwright Browser Automation

## 来源区分

- 本技能属于 Codex 侧（OpenAI 出品，本地 `codex_*`）。老大提示词里说用 Codex 或 OpenAI 的技能时用本侧；说用 Claude 或 Superpowers 时改用 `claude_*` / `superpowers_*`，不要混用。未指定来源时按任务适配度选。

## 本地安装

- 上游原文在 ~/workspace/openai-skills-toolkit/vendor/openai-skills/skills/.curated/playwright ，含 SKILL.md、references 和 scripts，Apache-2.0 许可，仓库是 https://github.com/openai/skills 。

- 动手前先读上游原文的对应部分，本文件只做 Muse 适配，冲突时以老大的要求和 Muse 工具现状为准。

## 什么时候用

- 要对本地网页或自己做的应用做脚本化浏览器测试、截图、表单流程验证时。

## Muse 适配做法

- 日常上网办事优先 Muse 自带浏览器 browser.browse，Playwright 留给本地项目测试和可重复脚本。

- 本地已装 @playwright/cli 与 playwright 1.67 和 Chromium headless shell，在 ~/workspace/openai-skills-toolkit 里用 npx playwright 或上游 wrapper 脚本调用。

- 命令细节读上游 references/cli.md 与 workflows.md，失败时留截图和 trace 再排错。

## 容易踩的坑

- 不要用 Playwright 绕过网站的登录、验证码或访问限制，遇到拦截就停下来告诉老大。

- 脚本里不写真实账号密码，需要登录的流程走 Muse 浏览器和安全保险箱。

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Playwright Browser Automation 上游仓库](https://github.com/openai/skills) 是原文出处，细节不确定时先查本地 vendor 原文，再查官网。
