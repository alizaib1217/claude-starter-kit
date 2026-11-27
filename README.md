# Claude Starter Kit

A guided setup for Claude Code. Many developers run it with no plugins and no rules, so they get generic answers and long sessions. This kit lets your own Claude walk you through a tested set of plugins and rules: it explains each one, and you pick what to install.

## How to use

Open Claude Code and say:

```
Read SETUP.md from https://github.com/alizaib1217/claude-starter-kit and walk me through it.
```

For each item, Claude explains what it does, asks y/n, and then asks whether it should run the install or show you the command. Nothing is installed without your yes, and your existing `CLAUDE.md` is never overwritten.

## What's included

| Item | Type | What it improves | Source |
|---|---|---|---|
| superpowers | core | Plans and asks before building | [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) |
| karpathy-guidelines | core | Surgical edits, fewer assumptions | [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) |
| ponytail | core | Smallest working diff | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) |
| claude-mem | core | Remembers past sessions | [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) |
| context7 | core | Current library docs | official marketplace |
| playwright | core | Checks UI in a real browser | official marketplace |
| github | core | Reads PRs, issues, CI | official marketplace |
| claude-hud | core | Shows context usage | [jarrodwatts/claude-hud](https://github.com/jarrodwatts/claude-hud) |
| writing rules | core | Short, plain answers | [rules/writing-rules.md](rules/writing-rules.md) |
| caveman | optional | Large token savings (terse replies) | [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) |
| ecc | optional | Many agents and skills; strict hooks | [affaan-m/ECC](https://github.com/affaan-m/ECC) |
| mattpocock-skills | optional | TDD and debugging skills | [mattpocock/skills](https://github.com/mattpocock/skills) |
| frontend-design | optional | Better-looking UI | official marketplace |
| code-review | optional | Bug review of a PR | official marketplace |

## Manual install

Every command is listed in [SETUP.md](SETUP.md) if you'd rather not use the walkthrough.

## Why these choices

See [docs/design.md](docs/design.md).
