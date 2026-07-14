# Claude Code Starter Pack

The Claude Code setup a real builder actually runs. Curated, tested, installable. No slop.

From [kaiships.ai](https://kaiships.ai) - real Claude Code agents and skills for solo builders.

## What's inside

| File | What it does |
|------|--------------|
| `CLAUDE.md` | A curated starter `CLAUDE.md` you drop into any project - sane defaults, tight structure, a no-slop working style. |
| `model-routing.md` | A model-routing playbook - which Claude model to use for which job so you stop overpaying (route planning to the top model, execution to a cheaper one). |
| `skills/content-ideator/` | A tested Claude Code skill that turns trending-topic research into ranked content angles. |

<!-- TODO(kai): add skill B (your pick), and a real example project once chosen. -->

## Install

Everything here is plain files. Install by copying into your project or your `~/.claude/`.

**CLAUDE.md** - copy to the root of a project:

```
cp CLAUDE.md /path/to/your/project/CLAUDE.md
```

**A skill** - copy into your Claude Code skills directory:

```
cp -R skills/content-ideator ~/.claude/skills/content-ideator
```

Then in Claude Code, the skill is available as `/content-ideator`.

**model-routing.md** - read it, then fold the rules you like into your own `CLAUDE.md`.

## Requirements

- [Claude Code](https://claude.com/claude-code) installed.
- A Claude plan that includes Claude Code.

## License

MIT. Use it, fork it, ship with it.

## More

This is the free starter. The living library - fresh tested skills, drops, and support - lives in the kaiships community. See [kaiships.ai](https://kaiships.ai).

Real Claude Code agents. No slop.
