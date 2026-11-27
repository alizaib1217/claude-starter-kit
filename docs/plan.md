# Claude Starter Kit Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans. Steps use checkbox (`- [ ]`) syntax.

**Goal:** A public repo with `SETUP.md` (a walkthrough the user's Claude runs) and `README.md` (for people browsing).

**Architecture:** Two markdown files plus `rules/writing-rules.md`. No scripts. The user's Claude reads SETUP.md and runs the walkthrough.

**Tech Stack:** Markdown, Claude Code `/plugin` commands.

**Spec:** `docs/design.md`

## Global Constraints
- Never install without a y/n from the user.
- After a yes, ask: run it, or show the command.
- Never overwrite CLAUDE.md. Append only, after asking.
- Nothing personal: no names, employers, or project names.
- Claude runs no git commit or push. The user publishes.

## Review Focus
- The user already has a plugin installed: skip it and say so.
- An install command fails: show the error, offer a manual command, continue.
- The user says "all": still show each benefit, but install without asking item by item.
- The user's machine has no `~/.claude/CLAUDE.md` yet: create it only after asking.
- caveman is chosen together with the writing rules: warn about the conflict once.

---

### Task 1: Verify install sources
**Files:** none (notes go into Task 2)
- [ ] For each catalog item, read its source repo README and record the exact marketplace and install command.
- [ ] Find caveman's real source repo, because it is installed as loose skills here.
- [ ] Check: every core and optional item has a command that came from its own README.

### Task 2: SETUP.md
**Files:** Create `SETUP.md`
- [ ] Opening block for the agent: the walkthrough rules (the Global Constraints above plus Review Focus behavior).
- [ ] One section per item: name, one-line "what", one-line "benefit", install command(s), and the y/n prompt.
- [ ] Order: core items first, then optional ones.
- [ ] End with a summary of what was installed and skipped, plus "restart Claude Code".

### Task 3: Writing rules
**Files:** Create `rules/writing-rules.md`
- [ ] A general version of plain-answers and the anti-AI rules, with no 6-line cap, no step mode and no lessons.
- [ ] SETUP.md item "writing rules" appends this file to `~/.claude/CLAUDE.md` after asking.

### Task 4: README.md
**Files:** Create `README.md`
- [ ] What it is, who it's for, and a table of items (core/optional, one-line benefit, source link).
- [ ] How to use: "Open Claude Code and say: Read SETUP.md from <repo url> and walk me through it."
- [ ] Link `docs/design.md`.

### Task 5: Dry run
- [ ] A fresh subagent reads SETUP.md as a new user with nothing installed, simulates answering y/n, and reports unclear or broken steps, without installing anything.
- [ ] Fix what it finds.
- [ ] Give the user the git commands to publish, for them to run.
