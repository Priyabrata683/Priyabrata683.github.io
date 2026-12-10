# Priyabrata Parida — portfolio

Personal portfolio site served by GitHub Pages: index.html, css/style.css, js/main.js, images in img/.

## How work runs here: planner + crew

Any task bigger than a one-line fix uses the **crew** skill (`.claude/skills/crew/SKILL.md`):

1. **planner** (Opus, extra-high effort) thinks: it reads the code and `memory/` and returns a plan of small, independent tasks, each with a check that proves it is done.
2. **worker** agents (Haiku) do one task each, in parallel where tasks don't touch the same file.
3. **verifier** agents (Haiku) check each task against its check. A task that fails goes back to a worker with the verifier's notes, at most 2 retries, then back to the planner.
4. The main session merges the results and updates `memory/`.

You pay the expensive model only to think; the cheap ones do the work.

## Models: who does what

- **Main session: Sonnet, with Opus as advisor** (`.claude/settings.json`: `model`, `advisorModel`). Sonnet writes code and runs the crew. Claude calls the Opus advisor when it needs to plan, gets stuck on a recurring error, or wants a review before finishing. The advisor is experimental: Claude Code shows "Advisor Tool (experimental) is on". Use `/advisor off` to turn it off for yourself, or `claude --model opus` for a session that needs Opus throughout.
- **Searching and reading: Haiku** (`.claude/agents/explore.md` overrides the built-in Explore agent).
- **Crew:** planner on Opus (extra-high effort); workers and verifiers on Haiku.

## 3D prototyping with Sculta (tool only)

`.mcp.json` adds the **Sculta** MCP server (`sculta-3d@0.4.6`, pinned; GPL-3.0): `eval`, `inspect`, `tx`, `export`. Claude Code asks you to approve it the first time.

- Use it to prototype or check a shape: build it, then render a preview or measure it, before hand-writing the matching three.js code in `js/main.js`.
- **The site stays "every model built in code".** Never add `.glb`, `.stl` or other model files to the site, and never load Sculta's code in the page. Write Sculta output only to `.sculta/`, which git ignores.
- It's a new project: keep the version pinned and read the changelog before upgrading. 0.4.6 has no `--root` limit on where its MCP server writes files.

## Shared brain

`memory/` is the one memory every agent reads before it starts:
- `memory/context.md`: what this project is, its stack, its conventions
- `memory/decisions.md`: decisions made and why (append, newest last)
- `memory/lessons.md`: mistakes and fixes worth not repeating

Planner and verifiers read all three. Workers get the relevant lines in their task brief.

## Context budget

Auto-compact triggers at 40% of the context window (`.claude/settings.json`), leaving the rest for big tasks.
