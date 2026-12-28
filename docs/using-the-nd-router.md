# Using the nd Router

The `nd` skill is the manual front door to the pack. You call it when you
want the agent to pick and apply the right support for the task in front
of you, and to say so.

## How to call it

| Agent | Command |
|---|---|
| Claude Code | `/nd [task]` |
| Codex | `$nd [task]` |

Claude Code runs installed skills as slash commands. According to the
upstream README, current Codex versions use skill mentions or the skills
picker, and do not support a custom `/nd`. Use `$nd` in Codex.

The router never starts on its own. Its metadata file sets
`allow_implicit_invocation: false`, and the check script keeps it that
way.

## What the router does

When you call it, the agent follows these steps (from
`skills/nd/SKILL.md`):

1. Take the text after the command as the task. If you gave none, use
   the active task and its latest rules.
2. Keep a short ledger: Outcome, Target, Must, Must not, Authority, Done
   evidence, and Now.
3. Pick **one primary skill** and **at most two supporting skills**.
   Read their files before it applies them.
4. State the choice in one line, show the next action, and do it.

The router does not print a catalog, run an assessment, or ask you a
questionnaire. The skill text says that routing must not replace work
when a safe next step is clear.

The agent may show this compact block:

```text
ND support: [selected skills]
Outcome: [terminal result]
Now: [one executable action]
Done when: [observable evidence]
```

## Routes the router prefers

| Your situation | Skill |
|---|---|
| Unclear start, or oversized work | `nd-task-initiation` or `nd-task-decomposition` |
| "Finish all of it" | `nd-goal-persistence` |
| Lost context, repeated corrections | `nd-working-memory` with `nd-inhibit` |
| Low capacity, overload | `nd-functional-minimums` or `nd-sensory-load` |
| Frustration or emotional intensity | `nd-emotion-regulation` |
| Repeated friction with a task | `nd-environment-scaffold` |
| Research spiral, drift, retry loop, hyperfocus | The matching gate or guard skill |
| Time, choice, transition, or closure friction | The matching focused skill |
| Decode a message, write a reply, masking, "peopled out" | `autism-layer` |
| Weekly review, "what did I ship" | `biz-weekly-review` |
| An unprompted nudge the agent is about to send | `nd-interrupt-budget` |
| Inbox or message triage | `nd-inbox-digest` |

## Controls

| Argument | Result |
|---|---|
| `status` | Shows the current ledger, the last verified evidence, the blocker, and the exact next action |
| `off` | Stops optional scaffolding for the current task. Safety checks, your explicit rules, and required agent instructions stay |
| anything else | Treated as the task, and routed |

## Guardrails written in the skill

- The router does not infer a diagnosis, capacity, or emotional state
  from your writing style, spelling, silence, or short messages.
- It does not load all skills when one to three cover the barrier.
- Invoking it does not widen the agent's permissions, and it does not
  relax verification.

## Related skill: the executive-function router

`nd-executive-function-router` does a similar job without a command. It
runs when you state a task-state barrier. It applies the single lightest
matching support and keeps working. See [Skill Reference](skill-reference.md).

## Examples

```text
/nd I have 14 failing tests and I can't face them
```

Likely route: a low-capacity skill such as `nd-functional-minimums`, with
`nd-task-decomposition`. The agent states what is the minimum safe
outcome, what it defers, and the first step.

```text
$nd status
```

The agent prints where the task stands and the exact next action.

These routes come from the router rules. The exact wording of the agent's
answer varies.
