# Claude Starter Kit: design

## Why
Many developers run Claude Code with no plugins and no rules, so they get generic answers and long, expensive sessions. This kit gives them a tested setup they can install piece by piece.

## Goals
- One file (`SETUP.md`) that a developer hands to their Claude. Claude walks through each item, explains the benefit, and asks y/n.
- After a yes, Claude asks: "Should I run the install, or show you the command?"
- `README.md` lets people see on GitHub what is included before they start.
- Public GitHub repo, separate from any work project.

## Non-goals
- Personal rules: language lessons, step-by-step reply mode, weekly report, project memory.
- An install script or plugin marketplace.

## Anti-goals
- Installing anything without asking.
- Overwriting an existing CLAUDE.md. New rules are appended only after the user agrees.

## Approaches
1. Plugin marketplace repo: native, auto-updates, but no per-item explanations.
2. Install script: fast, but risks overwriting files and has no conversation.
3. **Chosen: agent-readable SETUP.md + README.md.** The user's own Claude explains each item and installs only what they pick. Picked by the user.

## Catalog
- Core: superpowers, karpathy-guidelines, ponytail, claude-mem, context7, playwright, github, claude-hud, general writing rules.
- Optional: caveman (warning: conflicts with the writing rules), ecc (large; GateGuard blocks commands), mattpocock-skills, frontend-design, code-review.
- Left out: canva, supabase, greptile, huggingface, firecrawl (too niche), remember and claude-memory (overlap with claude-mem), and personal skills.

## Left to the builder
- The exact install commands per item, checked against each source repo.
- The wording of the general writing rules, made from the user's plain-answers and anti-AI rules with the personal parts removed.

## Publishing
The user creates the GitHub repo and runs the git commands themselves. Claude never commits or pushes.
