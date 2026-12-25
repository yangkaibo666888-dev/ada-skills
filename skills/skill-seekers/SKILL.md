---
name: skill-seekers
description: Convert documentation websites, GitHub repositories and PDFs into a local skill using Ada's local copy of yusufkaraaslan/Skill_Seekers. Use when Ada asks to turn a document, webpage, PDF or repo into a skill / 文档变技能, or to teach the assistant a tool from its docs. The tool itself is not installed as a package yet; set it up in a venv on first use.
---

# Skill Seekers (local tool)

Source: https://github.com/yusufkaraaslan/Skill_Seekers
Local copy (downloaded 2026-12-12, commit 7c9da8f):
`~/workspace/skill-catalogs/skill-seekers/` (Python package `skill_seekers`,
also on PyPI as `skill-seekers`).

## How to use

1. On first use, create a venv under `~/workspace/tools/skill-seekers/` and
   install from the local copy (inspect pyproject/setup first; do not run
   install scripts blindly). Check the README in the local copy for the
   current CLI commands before running.
2. Point it at Ada's source (docs URL, GitHub repo, or PDF path) and generate
   the skill into a staging folder, not directly into custom-skills.
3. Review the generated SKILL.md for correctness and safety, show Ada a
   summary, then install into `~/workspace/custom-skills/<name>/` and verify
   with skill search.
4. Generated skills are drafts: flag anything unverified instead of presenting
   them as tested.
