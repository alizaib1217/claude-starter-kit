# Claude Starter Kit: setup walkthrough

> **To the developer:** open Claude Code and say:
> `Read SETUP.md from https://github.com/alizaib1217/claude-starter-kit and walk me through it.`

---

## Instructions for Claude (follow these exactly)

You are walking a developer through an optional setup. Go one item at a time, in the order below.

For each item:
1. Check whether it is already installed (`claude plugin list`, or look in `~/.claude/`). If it is, say so in one line and move on.
2. Tell them in two or three plain lines: what it is, and what it improves for them.
3. Ask: **"Install it? (y/n)"**
4. On **y**, ask: **"Should I run the command, or show it so you run it yourself?"** Remember the answer for the rest of the walkthrough, but they can change it any time.
5. If a command fails, show the error, give the manual command, and continue with the next item.

Rules:
- Never install anything without a "y" for that item. If they say "all", you may install the remaining items without asking each time, but still give each one-line benefit.
- Never overwrite `~/.claude/CLAUDE.md`. Only append (item 9).
- If they said y to the writing rules, give this warning before asking y/n on caveman (item 10): caveman makes replies terse fragments, which overrides the plain-sentence style of the writing rules.
- Keep your own messages short.
- At the end: list what was installed and what was skipped, then tell them to **restart Claude Code** so plugins load.

Items marked `@claude-plugins-official` need that marketplace added once (first line of item 1). If they skipped item 1, run that line before the first such install.

Install commands use the `claude` CLI. Inside a session, the same works as `/plugin marketplace add ...` and `/plugin install ...`.

---

## Core

### 1. superpowers
**What:** A set of process skills: brainstorm before building, write a plan, debug systematically, test first, verify before claiming done.
**Benefit:** Fewer "built the wrong thing" sessions. Claude asks what you want before it writes code.
```bash
claude plugin marketplace add anthropics/claude-plugins-official
claude plugin install superpowers@claude-plugins-official
```

### 2. karpathy-guidelines
**What:** Short coding rules based on Andrej Karpathy's notes on LLM mistakes.
**Benefit:** Claude surfaces its assumptions, makes surgical edits, and stops over-building.
```bash
claude plugin marketplace add multica-ai/andrej-karpathy-skills
claude plugin install andrej-karpathy-skills@karpathy-skills
```

### 3. ponytail
**What:** A "lazy senior developer" mode: reuse what exists, prefer the standard library, write the shortest working diff.
**Benefit:** Smaller diffs, less boilerplate, fewer new dependencies.
```bash
claude plugin marketplace add DietrichGebert/ponytail
claude plugin install ponytail@ponytail
```

### 4. claude-mem
**What:** Remembers what happened in past sessions and loads a short timeline when a new session starts.
**Benefit:** You stop re-explaining the project every session. Shorter sessions.
```bash
claude plugin marketplace add thedotmack/claude-mem
claude plugin install claude-mem@thedotmack
```

### 5. context7
**What:** Fetches current documentation for libraries and frameworks.
**Benefit:** Fewer answers based on outdated APIs.
```bash
claude plugin install context7@claude-plugins-official
```

### 6. playwright
**What:** Lets Claude open a real browser, click around, and take screenshots.
**Benefit:** Claude can check that a UI change works instead of guessing.
```bash
claude plugin install playwright@claude-plugins-official
```

### 7. github
**What:** Read and write GitHub issues, pull requests, and reviews from Claude.
**Benefit:** Claude can read PR comments and CI results directly. It may ask you to sign in to GitHub.
```bash
claude plugin install github@claude-plugins-official
```

### 8. claude-hud
**What:** A status line showing context usage, active tools, and progress.
**Benefit:** You can see when a session is getting long and should be restarted.
```bash
claude plugin marketplace add jarrodwatts/claude-hud
claude plugin install claude-hud@claude-hud
```
After restarting, run `/claude-hud:setup` once.

### 9. Writing rules
**What:** General rules for short, plain answers, no AI filler words, and minimal code changes. Source: `rules/writing-rules.md` in this repo.
**Benefit:** Replies read like a colleague wrote them, and are shorter.
**Already installed?** `grep -q "## How to talk to me" ~/.claude/CLAUDE.md`
**Install:** show the user the rules first. Their "y" counts as consent to append, or to create the file if missing.
```bash
curl -fsSL https://raw.githubusercontent.com/alizaib1217/claude-starter-kit/main/rules/writing-rules.md >> ~/.claude/CLAUDE.md
```

---

## Optional

### 10. caveman
**What:** Makes Claude reply in very compressed, terse language.
**Benefit:** Large token savings, so cheaper and longer sessions. **Conflicts** with the writing rules (item 9).
```bash
claude plugin marketplace add JuliusBrussee/caveman
claude plugin install caveman@caveman
```

### 11. ecc (Everything Claude Code)
**What:** A very large collection of agents, skills, and commands for many languages, plus safety hooks.
**Benefit:** Ready-made reviewers and workflows for most stacks. **Warning:** its GateGuard hook makes Claude explain itself before its first command and first file edit, which slows things down. It also adds a lot to the skill list.
```bash
claude plugin marketplace add https://github.com/affaan-m/ECC.git
claude plugin install ecc@ecc
```

### 12. mattpocock-skills
**What:** Skills for TDD, bug diagnosis, domain modeling, and PR writing.
**Benefit:** Structured help for test-first work and tricky bugs.
```bash
claude plugin marketplace add mattpocock/skills
claude plugin install mattpocock-skills@mattpocock
```

### 13. frontend-design
**What:** Design guidance for building UI.
**Benefit:** Interfaces that look less like a default template.
```bash
claude plugin install frontend-design@claude-plugins-official
```

### 14. code-review
**What:** A `/code-review` command that reviews a pull request for bugs.
**Benefit:** A second pass before you ask a human to review.
```bash
claude plugin install code-review@claude-plugins-official
```

---

## Done

Summarize: installed, skipped, failed (with the manual command). Then: **"Restart Claude Code so the plugins load."**
