# Claude Code Starter Pack

The skills a real builder actually runs, assembled to work together. No slop.

From [kaiships.ai](https://kaiships.ai) - real Claude Code agents and skills for solo builders.

This is a curated combination: a small kaiships-native core plus the best community skills, picked and fitted so they work as one setup. Every third-party skill is MIT and credited in [NOTICES.md](NOTICES.md); licenses are in [licenses/](licenses/). The value is the combination, not any single file.

## What's inside

**Core (kaiships)**
- `CLAUDE.md` - a curated starter you drop into any project.
- `model-routing.md` - route work to the right model so you stop overpaying.
- `skills/content-ideator` - turn trending research into ranked content angles.

**Skills** (in `skills/`)
- Systems & planning: `brainstorming`, `writing-plans`, `verification-before-completion`
- Testing & debugging: `test-driven-development`, `systematic-debugging`, `debugging-and-error-recovery`
- Code quality: `code-review-and-quality`, `code-simplification`
- Design: `ui-ux-pro-max`, `design-system`
- Diagrams: `archify`
- Writing & marketing: `avoid-ai-writing`, `copywriting`, `cro`, `ai-seo`
- Project management: `ccpm`
- Token efficiency: `caveman`

**Subagents** (in `agents/`)
- `code-reviewer`, `debugger`, `git-workflow-manager`, `technical-writer`

**Recommended (not bundled):** heavier MCP servers, harnesses, and dashboards are linked in [RECOMMENDED.md](RECOMMENDED.md), with a ready MCP config in [mcp/starter.mcp.json](mcp/starter.mcp.json).

## Install

Everything here is plain files.

**A skill** - copy into your Claude Code skills directory:

```
cp -R skills/systematic-debugging ~/.claude/skills/systematic-debugging
```

**A subagent** - copy into your agents directory:

```
cp agents/code-reviewer.md ~/.claude/agents/code-reviewer.md
```

**CLAUDE.md** - copy to a project root and edit for your project:

```
cp CLAUDE.md /path/to/your/project/CLAUDE.md
```

**MCP servers** - see `mcp/starter.mcp.json` and `RECOMMENDED.md`.

Or take the whole `skills/` and `agents/` folders at once - they are built to run together.

## Requirements

- [Claude Code](https://claude.com/claude-code) installed.
- A Claude plan that includes Claude Code.

## License

kaiships-native files: MIT. Bundled third-party skills: each under its own MIT license, retained in `licenses/` and credited in `NOTICES.md`.

## More

This is the free starter. The living library - fresh tested skills, drops, and support - lives in the kaiships community. See [kaiships.ai](https://kaiships.ai).

Real Claude Code agents. No slop.
