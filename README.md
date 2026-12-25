# ada-skills

Ada's Muse skill library, shared so Anna and Sunny can use the same skills.

## Layout

- `skills/` — one folder per skill, each with its own `SKILL.md`

## Install (for Sunny / any Muse)

```bash
git clone https://github.com/yangkaibo666888-dev/ada-skills.git
cp -r ada-skills/skills/* ~/workspace/custom-skills/
```

Do not overwrite same-name skills without checking first. Skills that need an
API key, MCP server, or account login are noted in their own `SKILL.md`.

## Update

```bash
cd ada-skills && git pull
```
