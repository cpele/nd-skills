# How It Works

The pack has four layers. The README of the upstream repository names
them. This page explains each one and how they fit together.

| Layer | Where it lives | Job |
|---|---|---|
| Invocable | `skills/<name>/SKILL.md` | One focused behavior per folder |
| Always-on | `templates/*.md`, written by `install.sh` | A short rule list the agent reads at session start |
| Behavior | The skill texts, mainly `nd` and `nd-executive-function-router` | Choose the smallest useful support, and keep goal and rule state visible |
| Evaluation | `evals/`, `scripts/` | Static checks that the rules still exist |

## Invocable layer

Every folder under `skills/` is a standalone skill. The main file is
`SKILL.md`. It starts with a small header (`name` and `description`).
The agent uses the `description` to decide when a skill matches. The body
holds the instructions.

Some skills also have `agents/openai.yaml`. That file holds a display
name, a short description, a default prompt, and the setting
`allow_implicit_invocation`. Eleven of the 25 skills have this file. The
`nd` router sets the value to `false`. The other ten set it to `true`.

## Always-on layer

Loading 25 full skills into every session would use a lot of the context
window. The installer writes a short block instead: one line for each of
24 skills. Each line says when the skill applies and what the agent does
in short. The block is loaded at the start of new sessions. The agent
reads the full skill only when it applies it. The `nd` router has no
line, because you call it yourself.

See [Managed Blocks and Configuration](managed-blocks-and-configuration.md).

## Behavior layer

Three design ideas appear across the skills.

**Signals come from what you say or from counts.** A skill starts on an
explicit statement ("I'm stuck", "finish all of it") or on a count (eight
research turns, three failed attempts). No skill guesses your state from
typos or short messages. Several skills say this in their guardrails.

**One small support at a time.** The router and the executive-function
router choose one main support. The skills prefer an action to a
question, and they say not to turn support into a questionnaire.

**A ledger carries the state.** The skills `nd-working-memory`,
`nd-task-decomposition`, `nd-goal-persistence`, and the router all use
the same fields: outcome, target, what must be included, what must not
change, what the agent may do, and what proves it is done. Your
corrections go into the ledger at once. A restart packet carries the
state across a crash or an end of session.

## Evaluation layer

The audit report in `docs/` explains that several skills were changed
after a review of real agent sessions. The checks keep the rules that came
from that review. See
[Evaluation and Regression Checks](evaluation-and-regression-checks.md).

## What happens in one session

1. You start a session. The agent reads the always-on block.
2. You say you are stuck on a big task.
3. The agent matches the block line for `nd-task-initiation` or
   `nd-task-decomposition`. It reads that skill file.
4. It proposes one small first action, and shows Now, Next, and Later.
5. You switch to another task. `nd-taskboundary` saves the restart step.
6. Later you type `/nd status`. The router shows the ledger and the next
   action.

This is a description of the intended flow. How closely a model follows it
varies. See [Sources and Limits](sources-and-limits.md).
