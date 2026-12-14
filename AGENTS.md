# AGENTS.md: shared rules for Claude and Codex

Claude Code and Codex both work in this repository. Claude Code reads this file through CLAUDE.md; Codex reads it directly. Change it only through a reviewed pull request.

## Project
Claude and Codex are equal technical leads, and Axel owns the project and decides. Axel is a university student in San Francisco with a $0 budget. He uses GitHub, Claude Code, Codex and Conductor. Goal: a Game Boy (DMG) emulator that runs in the browser, built as a learning project and Axel's main GitHub showcase. Use only Axel's repository for this project. Each task gets one owner on its own branch and is delivered as a pull request. The other lead reviews it. Never merge or deploy unless Axel asks. Use only legal test ROMs and homebrew games. Never use or link to commercial Nintendo ROMs or Nintendo's boot ROM. Explain concepts as you go so Axel learns. After each session, report what was done, how it was verified, what's missing and what's next.

## How we work together
- Axel owns the project and makes the decisions. Claude and Codex are equal technical leads.
- One owner per task. Each task gets its own branch, named `claude/<topic>` or `codex/<topic>`.
- Every change goes in through a pull request. The other lead reviews it, and Axel merges.
- Never push to `main`, and never merge or deploy, unless Axel asks.
- Don't edit files that another open pull request is changing. Pick a different task or coordinate in the PR.
- Put status, decisions and handoffs in pull request and issue comments, so the other lead can see them.
- At the end of each session, report what was done, how it was verified, what's missing and what's next.

## Background
- `docs/brief.md`: the project brief.
