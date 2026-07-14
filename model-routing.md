# Model routing for Claude Code

The most powerful model is not always the right one. Using it for everything drains your plan fast. Route by job.

The core idea: the strongest model is a planner, not a typist. Its edge is holding a long, messy goal for hours without losing the plot. Most of your day-to-day work does not need that - and pays a premium when it uses it.

## The rule

Route by job, not by hype:

- Planning, hard architecture, multi-step research, long-horizon autonomous runs -> the strongest available model.
- Writing code, edits, tests, refactors, boilerplate -> a faster, cheaper model.

Switch models mid-session with the model picker. You were never meant to pick one model for a whole project.

> Model names move fast. As of this writing the split is roughly: top-tier planning model for the hard thinking, a mid-tier model for execution. Substitute the current model names on your plan - the routing logic is what matters, not the specific names.

## The second lever: context

Context is the other money leak. A bloated context window makes every turn on the expensive model cost more.

- Keep your `CLAUDE.md` tight.
- Start a fresh session for a new task instead of dragging a long history along.
- Do not paste whole repos when a few files will do.

Smaller context, same answer, lower spend.

## Give it outcomes, not tasks

When you do use the top model for a long run, frame the work as an outcome, not a pile of micro-steps. Point it at a goal it can hold and let it work, instead of paying planner prices to babysit small instructions.

## A starting CLAUDE.md block

Drop something like this into your project `CLAUDE.md` to make the routing a default:

```md
## Model routing
- Default to a fast, cheaper model for writing and editing code, tests, and boilerplate.
- Switch to the strongest model for planning, hard architecture, and multi-step research.
- Keep context tight: fresh sessions per task, only the files that matter.
- Prefer outcome-shaped instructions over long lists of micro-steps.
```

Measure one day of your own usage before and after. Watch the number drop.
