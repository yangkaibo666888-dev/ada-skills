# Harness2 Recursive Agent Harnessing

## 本地安装

- 仓库在 ~/workspace/tools/harness2 ，Apache-2.0，虚拟环境 .venv 已装好，含 render 依赖。

- 本地 demo 用 .venv/bin/harness2-demo --output runs/demo --k 2 运行，不需要模型凭证，2026-12-21 实测 2 个任务全部完成，测试 70 passed。

## 什么时候用

- 老大提到 harness2、递归优化 agent 的提示词和工具系统、或要跑 JobBench、LAB、WorkBuddy-Bench 时。

- 理念是双层递归，任务层用 Propose、Probe、Compose 对比改进当前 harness，经验层把有效教训沉淀到持久 improvement harness，不改模型权重。

## 做法

- 先跑本地 demo 验证环境，再谈真实 benchmark，demo 结果在 runs/demo/demo.json。

- 把理念用到老大技能库时，跑 ~/workspace/custom-skills/skill_library_audit.py 做静态检查，用中文真实说法做 skill_search 探针，改进后复检，教训沉淀到 ~/workspace/custom-skills/IMPROVEMENT_HARNESS.md。

- 真实 benchmark 需要 Vertex AI 项目、gcloud 登录和模型配置，会产生 API 费用，动手前先跟老大确认模型、任务量和预算，并从 --max-tasks 1 和 --dry-run 开始。

- WorkBuddy-Bench 还需要 Docker，LAB 需要 Pandoc 和 Poppler，细节读仓库 docs/SETUP.md 与 docs/BENCHMARKS.md。

- 凭证只走安全流程，不写进 .env 以外的聊天和记忆，.env 本身不要外发。

## 容易踩的坑

- README 明说执行器网络不受限、Codex 沙箱关闭，正式评测前要按 docs/EXPERIMENTS.md 配置网络限制，防止摸到公开答案。

- 这是研究项目，不是 Google 官方支持产品，结论不要夸大成生产级保证。

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [google-research/harness2](https://github.com/google-research/harness2) 是上游仓库，论文和文档链接都在 README 里。
