<h1 align="center">🧰 product management skills</h1>

<p align="center"><b>Runs a structured product management process in Claude Code with one slash command.</b></p>

<p align="center"><img src="assets/readme/hero.png" width="900" alt="The live page for the competitor analysis skill"></p>

<p align="center"><b><a href="https://03shraddha.github.io/pm-skills">try it live →</a></b></p>

<p align="center"><a href="https://github.com/03shraddha/pm-skills"><img alt="GitHub stars" src="https://img.shields.io/github/stars/03shraddha/pm-skills?logo=github&label=stars"></a> <a href="https://03shraddha.github.io/pm-skills/"><img alt="Live page status" src="https://img.shields.io/website?url=https%3A%2F%2F03shraddha.github.io%2Fpm-skills%2F&label=live&logo=githubpages"></a></p>
<p align="center">Works with<br><a href="https://github.com/anthropics/claude-code"><img alt="Claude Code" src="https://img.shields.io/badge/Claude%20Code-1e1b4b?logo=claude&logoColor=white"></a> <a href="https://cursor.com"><img alt="Cursor" src="https://img.shields.io/badge/Cursor-1e1b4b?logo=cursor&logoColor=white"></a></p>

## Features

6 claude code skills i think every product person will find helpful. use them to move faster, think clearer, and skip the repetitive stuff.

<p align="center">🔭<br><b>Know your rivals</b><br>maps 5 direct competitors: moats, gaps, pricing, and agent accessibility</p>

<p align="center">💡<br><b>Fresh ideas</b><br>generates ideas (PM / designer / engineer / agent layer lenses) or designs lean experiments</p>

<p align="center">🧪<br><b>Test before you build</b><br>surfaces and prioritizes the riskiest assumptions before you build</p>

<p align="center">⚖️<br><b>Know what to cut</b><br>scores and segments a backlog into what to build, bet on, or cut</p>

<p align="center">🎤<br><b>Better interviews</b><br>writes interview scripts or synthesizes transcripts into PM insights</p>

<p align="center">📊<br><b>Metrics that matter</b><br>designs a metrics dashboard or builds an opportunity solution tree</p>

<p align="center">♻️<br><b>Write once, reuse</b><br>write once, reuse forever.</p>

<p align="center">🤖<br><b>Ready for agents</b><br>products now need to serve two kinds of users: humans through a UI, and AI agents through structured interfaces.</p>

## In action

A competitor analysis of Ringg AI, saved in this repository as [ringg-ai-competitor-analysis.md](ringg-ai-competitor-analysis.md). Its competitive set:

| Competitor | Position | Funding | HQ |
|---|---|---|---|
| **Vapi AI** | Developer platform leader | ~$25M | San Francisco |
| **Retell AI** | SMB to enterprise, compliance-first | $4.6M (profitable) | San Francisco |
| **Bland AI** | High-volume outbound, dev-heavy | $65M | San Francisco |
| **Synthflow AI** | No-code + agency white-label | $30M | Berlin |
| **PolyAI** | Fortune 500 managed service | $200M+ | London |

## skills vs prompts

prompts are one-time instructions you retype every session. skills are saved workflows: type `/skill-name` and claude runs a structured process with built-in frameworks and the right output format. write once, reuse forever.

skills can also bundle python scripts, reference files, and assets, loaded progressively. only what claude needs, when it needs it. no wasted tokens.

## Fit

Use it when:

- you are preparing a product review, a strategy sprint or a competitive brief.
- you are sizing a backlog, mapping risky assumptions or planning customer interviews.

Look elsewhere when:

- you want a full lifecycle library: [phuryn/pm-skills](https://github.com/phuryn/pm-skills) ships 72 skills and [product-on-purpose/pm-skills](https://github.com/product-on-purpose/pm-skills) ships 68.
- you need user story writing, prd drafting, sprint retros or stakeholder updates: they are not here yet.

if you're a pm who uses claude code, these might save you a ton of time too.

Skills run in Claude Code or Cursor, on the model you already use. Install one by downloading its SKILL.md file into your skills folder. [CONTRIBUTING](.github/CONTRIBUTING.md) has the steps, and the [skills page](docs/skills.md) lists what each skill takes in and hands back.

## How it compares

| | [03shraddha/pm-skills](https://github.com/03shraddha/pm-skills) | [phuryn/pm-skills](https://github.com/phuryn/pm-skills) | [product-on-purpose/pm-skills](https://github.com/product-on-purpose/pm-skills) |
|---|---|---|---|
| Skills | 6 | 72 | 68 |
| Installation | Copy file | Plugin | Plugin |
| Workflows | ❌ | ✅ | ✅ |
| License | None | MIT | Apache 2.0 |

## Security and limits

No credential. The skills are markdown files that run inside your own agent, so your host's model does the writing. The competitor analysis skill searches the web for its research.

- ❌ installs software: each skill is one text file.
- ❌ updates itself
