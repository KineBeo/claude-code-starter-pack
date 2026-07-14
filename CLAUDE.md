# Project instructions

Auto-loaded by Claude Code every session in this project. Keep it short - a long CLAUDE.md costs tokens on every turn. Edit the sections below to fit your project.

## What this project is

<!-- One or two lines: what it does, the stack, the current goal. Replace this. -->
TODO: describe the project in 1-2 lines.

## How to work here

- Read before you write. Look at the relevant file and its neighbors before editing; match the surrounding style, naming, and structure.
- Smallest change that works. Do not refactor unrelated code or expand scope without asking.
- No slop. No filler comments, no restating the obvious, no hedging. Say what is true and what you did.
- Report honestly. If tests fail, say so with the output. If a step was skipped, say that. Do not claim something works until you have run it.
- Ask when a choice is genuinely the user's to make; otherwise pick the sensible default and note it.

## Model routing

- Default to a fast, cheaper model for writing and editing code, tests, and boilerplate.
- Switch to the strongest model for planning, hard architecture, and multi-step research.
- Keep context tight: fresh sessions per task, only the files that matter.
- Prefer outcome-shaped instructions over long lists of micro-steps.

See `model-routing.md` in this pack for the reasoning.

## Commands

<!-- The commands you run most, so Claude uses them instead of guessing. Replace these. -->
- Install: `TODO`
- Test: `TODO`
- Lint / typecheck: `TODO`
- Run / dev: `TODO`

## Conventions

<!-- Anything Claude keeps getting wrong: formatting, imports, patterns to follow or avoid. -->
- TODO: list project-specific conventions.

## Do not touch

<!-- Generated files, vendored code, secrets, migrations - things Claude should never edit. -->
- TODO: list off-limits paths.
