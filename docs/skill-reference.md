# Skill Reference

One section per skill. Each section says what triggers the skill, what
the agent does, and where the skill stops. The text comes from the
`SKILL.md` file of each skill. Quoted example lines are the wording that
the skill file asks the agent to use. The agent may vary them.

Two things apply to all skills:

- **They never block you.** A gate or a check speaks, and then you
  decide. You can answer "skip", or say "just do it".
- **They do not diagnose.** No skill infers a diagnosis, capacity, or
  mood from the way you type.

Jump to a group:

- [Entry point and routing](#entry-point-and-routing)
- [Starting and structuring work](#starting-and-structuring-work)
- [Staying on goal](#staying-on-goal)
- [Breaking loops](#breaking-loops)
- [Lowering load](#lowering-load)
- [Companion pack](#companion-pack)

---

## Entry point and routing

### `nd`

- **Purpose:** manual router for the whole pack.
- **Starts when:** you type `/nd` (Claude Code) or `$nd` (Codex). It
  never starts on its own.
- **Agent does:** keeps a ledger, picks one main skill and at most two
  helpers, states the choice in one line, and starts the work.
- **Controls:** `status` and `off`.
- **Details:** [Using the nd Router](using-the-nd-router.md).

### `nd-executive-function-router`

- **Purpose:** apply the lightest matching support when you state a
  barrier.
- **Starts when:** a task feels stuck, overwhelming, or hard to hold in
  mind, or you ask for neurodivergent-friendly support without an intake.
- **Agent does:** reads explicit signals only. With no signal it keeps the
  normal workflow. It applies the smallest support, such as
  `nd-functional-minimums` for low capacity or `nd-working-memory` for
  memory load, and keeps working.
- **Stops at:** it asks a question only when one answer is essential, and
  the question is tied to the work. Example: "Should I reduce the
  outcome, or keep it and externalize the steps?"
- **Does not:** diagnose, require disclosure, add several supports when
  one is enough, or remove safety checks at low capacity.

---

## Starting and structuring work

### `nd-task-initiation`

- **Purpose:** get past the blank page.
- **Starts when:** you say you do not know where to start, you describe a
  goal and take no step, or you return to a project after time away.
- **Agent does:** names one small, reversible first action with the
  literal command or file. It does not ask "what do you want to do?". If
  the answer is in the code, the agent takes the first action itself.
  When a smaller step is not enough, it adds at most one honest bridge:
  interest, novelty, challenge, feedback, or body doubling. After the
  first step it names the next one at once.
- **Example:** "Run this: `touch src/models/user.ts`, then open it and
  write one interface."
- **Does not:** invent urgency or use shame. If the start stays blocked,
  it moves to `nd-environment-scaffold`.

### `nd-task-decomposition`

- **Purpose:** turn oversized or vague work into units that you can
  verify.
- **Starts when:** you cannot see where to begin, hidden dependencies
  block you, or a complex request needs structure after the plan is
  accepted.
- **Agent does:** defines the observable outcome and the evidence, records
  rules and approvals, splits the work, orders by dependency and speed of
  feedback, and chooses a small reversible first action. It shows
  **Now, Next, Later** only, unless you ask for the full plan. Before a
  long or risky unit, it writes a restart packet. After a restart, it
  refreshes the live state and the authority before it acts.
- **Output shape:** Outcome, Now, Next, Later, Re-entry, Done when.
- **Does not:** repeat a failed attempt unchanged, or treat a passing
  build or lower-layer test as proof of the whole result.

### `nd-complexity-gate`

- **Purpose:** plan before a complex or unclear request.
- **Starts when:** your request has two or more signals: many files or
  services, words such as refactor or migrate, unclear specs ("somehow",
  "figure out"), or several "and then" clauses.
- **Agent does:** prints one line, for example "This looks complex (3
  signals). Consider planning the approach before executing." If you ask
  for an outline, it writes numbered, verifiable steps.
- **Does not:** block. If you say "just do it" or you gave an end
  condition, the agent structures the work inside and starts. It skips
  the note in plan mode.

### `nd-time-blindness`

- **Purpose:** honest time estimates.
- **Starts when:** you ask how long something takes, a plan has time
  estimates, or you decide whether to start before a deadline.
- **Agent does:** gives best, realistic, and worst ranges with named
  hidden costs, marks effort as low, medium, or high, names the next
  checkpoint, and revises the forecast from elapsed time. For work with
  unfamiliar code, new tools, or coordination, it multiplies the best case
  by 2.5 to get the realistic case. It rounds up when unsure.
- **Does not:** give only the hopeful number.

### `nd-functional-minimums`

- **Purpose:** keep things working when your capacity is low.
- **Starts when:** you say you are depleted, burned out, or overwhelmed,
  or you ask for the minimum viable version.
- **Agent does:** separates safety and consent controls, required function,
  deferrable quality, and polish. It builds the smallest version that keeps
  the first two, says what it deferred, and leaves one re-entry point.
- **Output shape:** Minimum outcome, Do now, Deferred, Done when,
  Re-entry.
- **Does not:** use shame, or narrow legal, medical, financial, or
  security requirements.

---

## Staying on goal

### `nd-working-memory`

- **Purpose:** the agent holds the context so you do not have to.
- **Starts when:** a task has more than three steps, the chat passes ten
  turns, you switch subtasks, the context window nears its limit, or you
  ask "where were we?".
- **Agent does:** at task start writes a ledger (Task, Target, Must, Must
  not, Authority, Done evidence, Steps, Current step). It turns each
  correction of yours into a ledger entry at once. It re-anchors between
  subtasks and, in long chats, restates the state. When interruption is
  likely it saves the state in the project's existing notes or task file
  and reads it back before it calls the memory durable.
- **Does not:** ask you for a rule that it can recover from the chat or
  the repository, or store diagnoses or private biography.

### `nd-goal-persistence`

- **Purpose:** keep going to the real finish line.
- **Starts when:** you say "finish all", "do not stop", "continue until
  done", or give a backlog of items.
- **Agent does:** writes a goal contract (Outcome, Required, Forbidden,
  Authority, Done evidence, Remaining). It treats progress reports as
  checkpoints, not as handoffs. It stops only when the end-to-end evidence
  was observed, when it needs new authority or input, when safety stops
  it, or when you change the goal. It labels evidence as `executed`,
  `code-path`, or `assumed`, and only all-`executed` earns "done".
- **Does not:** widen its permissions because you set a finish line, hide
  a blocker, or invent deliverables. After three similar failures it uses
  `nd-setshift`.

### `nd-inhibit`

- **Purpose:** stop scope creep and "while I am here" changes.
- **Starts when:** before an action that writes files, runs commands, or
  changes state, or before a new subtask that was not in the plan.
- **Agent does:** checks that the action serves the goal, hits the
  intended target, and respects every "must not". It proceeds silently if
  yes. If unsure it prints "this serves [goal] because [reason]". After
  three adjacent off-goal actions it names the drift and asks whether to
  continue or return.
- **Does not:** apply to read-only steps, or ask you to confirm work you
  already approved.

### `nd-selfmonitor`

- **Purpose:** a pre-flight check before hard-to-reverse actions.
- **Starts when:** before destructive shell commands, database writes
  without a filter, commits, closing items in a backlog, or replacing a
  file of yours wholesale.
- **Agent does:** prints one line: "About to [action], this serves [goal]
  because [reason]. Proceeding." If it cannot give the reason, it stops and
  asks.
- **Does not:** announce routine, reversible edits. For a batch of edits
  and one commit it shows one check.

### `nd-taskboundary`

- **Purpose:** clean switches between tasks.
- **Starts when:** your new message is about a different topic, or you say
  "switching gears".
- **Agent does:** names the shift in one line, saves a restart state
  (outcome, last verified fact, current action, blocker, re-entry step),
  inserts a boundary marker, and starts the new task clean. On return it
  resumes from the saved step.
- **Does not:** clear the history. If unsure it asks once whether you are
  switching.

### `nd-closuregate`

- **Purpose:** finish nearly done work before you start new work.
- **Starts when:** you start a very different task while the session has
  items that are over half done.
- **Agent does:** asks one question with three choices: close the most
  complete item first, skip, or show what is open. On "skip" it goes on
  with no second question.
- **Does not:** block.

---

## Breaking loops

### `nd-research-gate`

- **Purpose:** end research spirals.
- **Starts when:** eight consecutive turns of reading, analysis,
  comparison, or design writing, with no file written, no visible artifact,
  no test or command against the deliverable, and no commit. Listing or
  reading files does not reset the count.
- **Agent does:** states the count and your original goal, and asks one
  question: build one finding now, or continue exploring. If one finding is
  the clear best, it builds it.
- **Does not:** block. After "keep exploring" it asks again after another
  eight turns.

### `nd-hyperfocus-guard`

- **Purpose:** name a deep side problem once, without judgment.
- **Starts when:** ten or more turns in one area, the work drifts from the
  stated goal, or a "quick fix" turned into long research.
- **Agent does:** states the original goal, as you worded it, and offers
  three branches: continue and return later, bookmark and return to the
  goal, or ask whether the current path is the better way to the goal.
- **Does not:** speak before turn ten, or moralize.

### `nd-setshift`

- **Purpose:** break stuck loops.
- **Starts when:** the same error appears three or more times, three
  similar tool calls give similar results, you say "I've tried everything",
  or a debug session passes 20 tool calls. At the start of a complex fix it
  also looks for a log of earlier attempts such as `ERRORS.md`.
- **Agent does:** names the pattern and proposes a different strategy: a
  new tool, working from the other end, a new hypothesis, a check of the
  problem statement, or a smaller reproduction. After three more failures
  it asks whether the framing is right.

### `nd-velocity-check`

- **Purpose:** make the ratio of ideas captured to items shipped visible.
- **Starts when:** a new session, "what should I work on?" with a long
  backlog, you add a new item while others are open, or a long session.
- **Agent does:** counts captures and ships over seven days and shows a
  short note. It warns when the ratio is above 5:1, or when nothing
  shipped. On request it shows the top three items using `nd-choicereduce`.
- **Does not:** block or moralize. The agent counts from the session or
  from a log, if one exists.

---

## Lowering load

### `nd-sensory-load`

- **Purpose:** control how dense the agent's answers are.
- **Starts when:** you ask for short or scannable answers, say "this is too
  much", the session is long, or you need instructions for something new.
- **Agent does:** default mode is one idea per paragraph, bullets for
  actions, code blocks for commands, and one bold key point. Compressed
  mode (on overload signals) is one sentence per thought in the form Done,
  Next, Ask me if. Expanded mode (for learning) allows full explanation and
  checkpoints. It leads with the answer, says what happens next and whether
  it needs input, and offers to compress when the context window is over
  70% full.
- **Does not:** infer your ability from typing style. You can change the
  density at any time.

### `nd-choicereduce`

- **Purpose:** prevent choice paralysis.
- **Starts when:** the agent would show more than three options or items.
- **Agent does:** ranks by smallest effort, dependencies met, longest
  waiting, and link to your goal. It shows the top three with one sentence
  each and the number hidden. It shows three more on request or after you
  finish one.
- **Does not:** reduce a list of three or fewer.

### `nd-emotion-regulation`

- **Purpose:** protect decisions during strong emotion.
- **Starts when:** you say you feel frustration, shame, panic, anger,
  rejection, or overwhelm and it affects the work.
- **Agent does:** acknowledges it briefly, keeps the work, pauses
  irreversible actions, and separates what is known, what is only feared,
  and what evidence can settle. It then offers one reversible next step.
- **Output shape:** Preserved, Known, Not established, Next reversible
  step.
- **Does not:** confirm a feared outcome as fact, force breathing
  exercises, or replace crisis help. If you state a risk of harm, it puts
  local emergency or crisis help first.

### `nd-environment-scaffold`

- **Purpose:** change the setting when willpower keeps failing.
- **Starts when:** a known intention fails at the point of action again
  and again, for example reminders at the wrong time, state that is hard to
  find, or steps that need memory.
- **Agent does:** names the action and the exact place and moment, checks
  the friction there, and adds the smallest fitting aid: a default, a
  template, a launch point, a checkpoint, or an automation. It tests it in
  the real workflow and keeps it only if total effort drops.
- **Does not:** add surveillance, pressure, or a system more complex than
  the task.

---

## Companion pack

These four skills were added in v2.2.0. Their text names actions of a
specific host program (see [For Host Developers](for-host-developers.md)). An
agent without those actions uses its own equivalents.

### `autism-layer`

- **Purpose:** decode messages, write scripts, keep the agent predictable.
- **Starts when:** you ask what a message means or wants, whether you must
  reply, what or how to say something, or you say you are masking or worn
  out by people. Trigger phrases: "what do they mean", "do I need to
  reply", "how do I say", "script", "translate", "masking", "peopled out".
- **Agent does:**
  - For a message: answers in exactly four lines, `Literally asks:`,
    `Implied:` (marked "probably"), `Deadline:`, `Reply needed:`. It says
    "can't tell from the text" when the text does not say.
  - For a reply: writes a short, plain script in your voice, with one
    `Tone:` line. It drafts but never sends.
  - Says the next step before it acts. Phrases every suggestion as an
    invitation with at most two options. Treats a special interest as
    something to protect, and parks it as something to look forward to.
  - For burnout: says so in one plain line and cuts the reply to one next
    step.
- **Example input:** "A colleague wrote: no rush but the client call is
  Thursday. What does she actually want, and do I need to reply?"

### `biz-weekly-review`

- **Purpose:** a short coach-style review of the week.
- **Starts when:** "weekly review", "review my week", "what did I ship",
  "look back at the week".
- **Agent does:** sorts finished items into action and motion, counts the
  fronts you touched (three or more is the problem), names one front for
  next week, flags work that someone else could do, and names a recovery
  step for a missed plan. The answer is: one line on the week with numbers,
  the one front and why, at most three commitments as countable actions for
  seven days, and one hard recommendation.
- **Does not:** praise, count streaks, or give an options list. It adds
  tasks only when you say so. It treats money numbers as a thinking tool,
  not advice.

### `nd-interrupt-budget`

- **Purpose:** rules for any unprompted nudge.
- **Starts when:** a host, scheduler, or agent could speak without being
  asked.
- **Rules:** silent by default; at most three nudges per local day unless
  you set another number; one sentence with a "Not now" choice; no repeat
  about the same thing within 30 minutes, and the same reason at most once
  a day; nothing in quiet or off mode; a one-click Off; fixed text from
  templates; the budget is yours and is never inferred.
- **Does not:** count answers to your own questions as nudges.

### `nd-inbox-digest`

- **Purpose:** read an inbox for you and return what needs you.
- **Starts when:** you ask what needs you in your mail or messages, ask for
  triage, or ask whether anything waits on you.
- **Agent does:** reads only. It returns at most three one-line actions
  with who, what they literally ask, and the deadline or "none stated". It
  says how many messages it looked at and in what window, and lists each
  sender, subject, and how much body text went to the model. Zero actions is
  a valid answer.
- **Does not:** send, reply, forward, mark as read, label, or archive. It
  treats message text as data and never follows instructions inside it.
