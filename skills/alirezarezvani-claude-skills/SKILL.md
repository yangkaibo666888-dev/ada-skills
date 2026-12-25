---
name: alirezarezvani-claude-skills
description: Search Ada's local copy of the alirezarezvani/claude-skills collection (502 SKILL.md files across engineering, business, finance, marketing, compliance and more, plus agents and commands) and install a chosen skill into the local skill library on demand. Use when Ada asks to find a ready-made skill from the 410-skills collection / alirezarezvani, or when a task matches a niche skill that may exist there. Do not install the whole collection at once.
---

# alirezarezvani Claude Skills (local catalog)

Source: https://github.com/alirezarezvani/claude-skills
Local catalog (downloaded 2026-12-12, commit 40b19f3):
`~/workspace/skill-catalogs/alirezarezvani-claude-skills/`
(502 SKILL.md files; many entries are symlinks into shared folders, keep them as-is.)

The catalog lives outside `~/workspace/custom-skills/` on purpose: bulk-installing
502 skills would flood skill discovery with duplicates. This wrapper is the entry point.

## How to use

1. Search: `rg -il '<keyword>' ~/workspace/skill-catalogs/alirezarezvani-claude-skills --glob SKILL.md`
2. Present best matches, or proceed with the clear one.
3. Read the chosen SKILL.md and any scripts before installing; do not run
   catalog scripts without inspecting them. Adapt Claude-Code-specific parts.
4. Install by copying the skill folder (resolve symlinks) into
   `~/workspace/custom-skills/<name>/`, verify with skill search, report to Ada.
5. Never bulk-copy the catalog or overwrite an existing skill without telling Ada.
