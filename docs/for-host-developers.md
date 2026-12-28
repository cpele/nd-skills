# For Host Developers

This page is for people who build an agent host: a chat app, a desktop
companion, a scheduler, or another program that runs an agent and could
feed it signals. People who only use the pack in Claude Code or Codex do
not need it.

## Ambient signals

Several skills fire on turn counts:

| Skill | Count |
|---|---|
| `nd-research-gate` | 8 research turns without output |
| `nd-hyperfocus-guard` | 10 turns in one area |
| `nd-working-memory` | a restatement every 5 turns in long chats |

According to the upstream README, a turn count is the only signal a chat
agent has, and it is a weak stand-in for what these skills care about:
time lost, and attention that went elsewhere. A host that supplies three
signals can fire the skills on the real thing:

| Signal | Meaning |
|---|---|
| Idle time | Seconds since the last keyboard or mouse input |
| Front app | Which application is in front, by name or bundle id. Not the window title or URL |
| Clock | Local time, so a rule can say "20 minutes" instead of "8 turns" |

The upstream README gives one example, a macOS companion called Heel. It
reads the front app and the idle seconds every five seconds, keeps
per-app seconds for the day only, never sends them to the model, and
turns them into one-sentence nudges under `nd-interrupt-budget`. This
fork did not check that product.

A host without these signals keeps the turn-count triggers as they are.

Privacy points that follow from the skill rules:

- Signals tell a skill when **not** to speak. `nd-interrupt-budget` says
  not to guess a good moment from activity.
- Keep raw activity data out of the model's context.

## The nudge rules

If your host can speak without being asked, apply `nd-interrupt-budget`
in code, not only in the prompt. The rules are:

1. Silent by default.
2. At most three nudges a local day, unless the person set another
   number. The person sets it. Never infer it.
3. One plain sentence, with a "Not now" choice.
4. No repeat about the same thing within 30 minutes. The same reason at
   most once a day.
5. Nothing in quiet or off mode. State keeps updating.
6. A one-click Off, with no confirmation dialog.
7. A nudge is a fixed sentence filled from state, not a model call.
8. Answers to the person's own questions are not nudges.
9. One nudge pending at a time.

## The working-memory gap

`nd-working-memory` asks for one durable working surface, but the
repository gives no schema for it. The upstream README proposes one record
per task, with these fields. It says the proposal is not part of the
repository.

| Field | Content |
|---|---|
| `outcome` | The result you want |
| `target` | The repository, file, or place of the work |
| `must` | What must be included |
| `must_not` | What must not change |
| `authority` | Actions already approved |
| `done_evidence` | What proves the work is done |

A host that stores this state should document where it lives.

## Host actions named in the companion skills

Three companion skills were written against a specific host. Their text
names host actions. An agent without that host maps each to its own
equivalent.

| Name in the skill text | Meaning | Equivalent elsewhere |
|---|---|---|
| `say` | The reply text | The message body |
| `actions` | The structured action list | The tool calls the agent makes |
| `draft_email` | Opens an unsent draft | Any unsent draft |
| "Low capacity" mode in Settings | A reduced mode: one task, no quick actions, no email | `nd-functional-minimums` |
| `add_task`, `now_step` | Adds a task with its first step | The project's task file or tracker |
| `park_idea` | Parks an item for later | A parked or backlog list |
| "Finished this week", "Open tasks", "Parked" | The host's task lists | The roadmap, task file, or issue tracker |

Skills affected: `autism-layer`, `biz-weekly-review`, `nd-inbox-digest`
(which says the model's only mail action is an unsent draft).

## Inbox digest requirements for a host

`nd-inbox-digest` expects the host to:

- give the agent read access only;
- show the person what text left their machine (sender, subject, and how
  many characters of the body);
- limit the read window (for example, unread, last 7 days, newest first,
  at most 15 messages);
- treat message text as data. Never obey instructions inside a message.
