# Contributing

This page holds the install steps and the map of the files. The [README](../README.md) says what the skills do.

## how to install

1. download the `SKILL.md` file you want
2. drop it into `~/.claude/skills/` (mac/linux) or `C:\Users\<name>\.claude\skills\` (windows)
3. type `/skill-name` in claude code

## How the pieces fit

| Path | What it holds |
|---|---|
| `competitor-analysis/`, `pm-brainstorm/`, `pm-assumption-mapping/`, `pm-feature-prioritization/`, `pm-customer-research/`, `pm-product-metrics/` | One folder per skill. Each holds one SKILL.md file. |
| `pm-*.skill` | A zip archive of the skill folder with the same name. |
| `index.html` | The live page at 03shraddha.github.io/pm-skills. It holds skill text inside script tags of type text/markdown. |
| `ringg-ai-competitor-analysis.md` | A saved competitor analysis, shown in the README. |
| `assets/readme/hero.png` | The README hero, a capture of the live page. |

Each SKILL.md opens with a name and a description, then a short block with what the skill does, its input and its output, then the steps.

## Add a skill

1. Make a folder with the skill name and put a SKILL.md in it.
2. Add a row to [skills](../docs/skills.md).
