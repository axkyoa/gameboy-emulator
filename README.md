# Game Boy emulator

A Game Boy (DMG) emulator that runs in your browser, written in TypeScript from scratch.

**Status:** planning. No code yet.

## What we're doing

An emulator is a program that pretends to be another computer. This one pretends to be the original 1989 Game Boy: its CPU, memory, screen, timers, buttons and sound. Run a Game Boy program on it, and it should behave exactly as it would on the real hardware.

We're building it step by step. Each step is checked automatically against public test ROMs, small programs written to prove an emulator is correct:

1. **Setup:** a TypeScript project, a static site on GitHub Pages and tests that run on every pull request.
2. **Warm-up, CHIP-8:** a much simpler machine. Building it first teaches the core loop of fetching, decoding and running instructions in about a weekend.
3. **The Game Boy CPU (SM83):** every instruction, checked against Blargg's `cpu_instrs` test ROMs. The reference is the [Pan Docs](https://gbdev.io/pandocs/).
4. **Graphics, timers and input:** pass the `dmg-acid2` test, then run free homebrew games.
5. **Polish:** sound, save states, touch controls for phones and a good-looking site. Maybe later, an iPhone version in Swift.

## The goal

- **Learn how computers really work** by building one in software, instruction by instruction.
- **A showcase on GitHub:** a public, tested emulator that anyone can open in their browser and play.
- **Done means:** passing Blargg's CPU tests and `dmg-acid2` in CI, and running homebrew games smoothly in the browser on a laptop or a phone.

Lots of Game Boy emulators exist already. That's fine: the point is the skill, the depth and a polished build, not being first.

## Rules we follow

- **Legal ROMs only.** We use public test ROMs and free homebrew games. We never use or link to commercial Nintendo games or Nintendo's boot ROM.
- **$0 budget.** Free tools and free hosting only.

## Who works on it

Axel owns the project and makes the decisions. Claude (Claude Code) and Codex (ChatGPT) are co-developers. Each task gets one owner and its own branch, then goes in as a pull request that the other one reviews. Axel merges. The full rules are in [AGENTS.md](AGENTS.md), and the original plan is in [docs/brief.md](docs/brief.md).
