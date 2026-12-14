# Project brief: Game Boy emulator

To set up the new project, paste the "Project instructions" section into the project's instructions and upload this file.

## Project instructions (suggested)
Claude and Codex are equal technical leads, and Axel owns the project and decides. Axel is a university student in San Francisco with a $0 budget. He uses GitHub, Claude Code, Codex and Conductor. Goal: a Game Boy (DMG) emulator that runs in the browser, built as a learning project and Axel's main GitHub showcase. Use only Axel's repository for this project. Each task gets one owner on its own branch and is delivered as a pull request. The other lead reviews it. Never merge or deploy unless Axel asks. Use only legal test ROMs and homebrew games. Never use or link to commercial Nintendo ROMs or Nintendo's boot ROM. Explain concepts as you go so Axel learns. After each session, report what was done, how it was verified, what's missing and what's next.

## Context
- The idea came out of the ReForge project on 2026-12-14. Axel chose it as the hobby project with "wow" factor and as his GitHub showcase. It replaces ReForge.
- Many emulators already exist. That's fine: the point is skill, depth and a polished public build.

## Plan
1. **Setup:** a new repository, TypeScript, a static site with no paid hosting (GitHub Pages works), and a test runner with GitHub Actions.
2. **Step 0, CHIP-8 (about a weekend):** the core loop of reading, decoding and running instructions, plus display, keys, timers and public CHIP-8 test ROMs.
3. **Step 1, Game Boy CPU (SM83):** use the Pan Docs as the reference and pass Blargg's cpu_instrs test ROMs in CI.
4. **Step 2, graphics, timers and input:** pass dmg-acid2, then boot free homebrew games.
5. **Step 3, sound, save states, touch controls and a polished site.** Later, a Swift port for iPhone.

## Work split (suggested)
- Each lead owns separate components so they never edit the same files. For example, one lead does CPU and memory, the other does graphics and timers.
- The test-ROM CI harness is shared and changes only through reviewed pull requests.

## First decision for the new project
- Repository name and visibility (public is better for a showcase).
- Confirm TypeScript, and whether to use any build tool (Vite is free).
