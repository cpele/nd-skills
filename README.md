# nd-skills

Agent skills that make Claude Code and Codex easier to work with when
you have ADHD, autism, or another neurodivergent way of working. The
pack holds 25 skills. They keep goals and constraints in view, cut
choice and text overload, and break stuck loops, without asking you to
disclose a diagnosis.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

> **About this fork.** This repository is a fork of
> [jpoindexter/nd-skills](https://github.com/jpoindexter/nd-skills).
> The fork adds user documentation: this README and the
> [wiki](https://github.com/cpele/nd-skills/wiki). The skills, the
> installer, and the checks are the upstream work. Credit for them goes
> to the upstream author. Both projects use the MIT license.

## Contents

- [What it does](#what-it-does)
- [What it is not](#what-it-is-not)
- [Requirements](#requirements)
- [Quick start](#quick-start)
- [Daily use](#daily-use)
- [The 25 skills](#the-25-skills)
- [What the installer changes](#what-the-installer-changes)
- [Update and uninstall](#update-and-uninstall)
- [Limits you should know](#limits-you-should-know)
- [Documentation](#documentation)
- [Get help](#get-help)
- [Contribute](#contribute)
- [Maintainers, license, and sources](#maintainers-license-and-sources)

## What it does

A coding agent works well for a long session only if it holds your goal,
your "do not touch" rules, and your last known state. The skills in this
pack tell the agent how to do that, and how to talk to you when your
attention or energy is limited. For example, the agent will:

- keep a visible list of what you asked for, what it must not change,
  and what proves the work is done;
- show only three options when you face a long list;
- name a research spiral, a stuck loop, or a drift away from your goal,
  once, and then let you decide;
- save the exact restart step before you switch tasks;
- give a realistic time range with the hidden costs, not one hopeful
  number;
- shorten its answers when you say you are overloaded.

Each skill reacts to a stated signal, such as "I'm stuck", "finish
everything", or a counted pattern such as eight research turns in a row.
The agent does not guess your state from your typing style.

## What it is not

- It is not medical advice, a diagnosis, or a treatment.
- It does not test or label you. No skill asks for a diagnosis.
- It does not make an agent obey the rules every time. See
  [Limits you should know](#limits-you-should-know).

## Requirements

| Item | Needed for |
|---|---|
| Claude Code, Codex, or another agent that reads Markdown skills | Using the skills |
| Bash, `awk`, `cp`, `mktemp` | `install.sh` |
| `git` | Cloning the repository |
| `npx` (Node.js) | The optional skills-only install |
| Python 3 | The optional validation checks |

## Quick start

Choose one way to install.

**Way 1: skills and always-on rules (recommended).**

```bash
git clone https://github.com/cpele/nd-skills.git
cd nd-skills
./install.sh
```

The installer copies all skills and adds a managed rules block to your
agent configuration. It only touches the Claude Code folder `~/.claude`
and the Codex folder `~/.codex` if they already exist. See
[What the installer changes](#what-the-installer-changes).

**Way 2: skills only.** According to the upstream README, this command
installs the skills without the always-on rules:

```bash
npx skills add jpoindexter/nd-skills
```

Without the always-on rules, a skill acts only when your request matches
its description or when you call it by name.

**Then restart** Claude Code or Codex. New sessions load the updated
skills and rules.

**Check the result.** In Claude Code, type `/nd status`. In Codex, type
`$nd status`. The agent shows the current task state. You can also
check that the folder `~/.claude/skills/nd` exists.

## Daily use

Most of the time you do nothing special. The always-on block tells the
agent when each skill applies. You can also steer it.

| You want | You type | Notes |
|---|---|---|
| Route this task through the pack | `/nd your task` in Claude Code, `$nd your task` in Codex | Picks one main skill and at most two helpers, then starts work |
| See the current goal and next step | `/nd status` or `$nd status` | Shows the ledger, the last verified evidence, the blocker, and the next action |
| Stop the extra scaffolding for this task | `/nd off` or `$nd off` | Safety checks and your explicit rules stay |
| Get shorter answers | "Give me the short version" | `nd-sensory-load` applies |
| Keep going to the end | "Finish all of it, do not stop" | `nd-goal-persistence` applies |
| Decode a message | "What does she actually want? Do I need to reply?" | `autism-layer` answers in four labelled lines |

Codex has no custom slash commands in current versions, according to the
upstream README. Use `$nd` there.

Two examples of what you see:

*You are stuck.* You write: "I don't know where to start on the billing
refactor." `nd-task-initiation` makes the agent name one small, reversible
first action, for example "Run this command and paste the output", not a
question such as "What do you want to do?".

*You change topic.* You write: "Switching gears, the login page is
broken." `nd-taskboundary` makes the agent save the old task's restart
step, mark the boundary, and start the new task clean.

## The 25 skills

Each link opens the skill file. The wiki has a
[reference page](https://github.com/cpele/nd-skills/wiki/Skill-Reference)
with triggers and examples for every skill.

**Entry point and routing**

| Skill | What it does |
|---|---|
| [`nd`](skills/nd/SKILL.md) | The manual router. Explicit use only. |
| [`nd-executive-function-router`](skills/nd-executive-function-router/SKILL.md) | Picks the lightest support for a stated task-state barrier. |

**Starting and structuring work**

| Skill | What it does |
|---|---|
| [`nd-task-initiation`](skills/nd-task-initiation/SKILL.md) | Gives one concrete, reversible first action. |
| [`nd-task-decomposition`](skills/nd-task-decomposition/SKILL.md) | Splits big work into Now, Next, Later with a restart step. |
| [`nd-complexity-gate`](skills/nd-complexity-gate/SKILL.md) | Suggests a plan before a complex request. Never blocks. |
| [`nd-time-blindness`](skills/nd-time-blindness/SKILL.md) | Gives best, realistic, and worst time ranges with hidden costs. |
| [`nd-functional-minimums`](skills/nd-functional-minimums/SKILL.md) | Builds the smallest safe, useful outcome when your capacity is low. |

**Staying on goal**

| Skill | What it does |
|---|---|
| [`nd-working-memory`](skills/nd-working-memory/SKILL.md) | Keeps a goal, rules, and progress ledger, and restates it. |
| [`nd-goal-persistence`](skills/nd-goal-persistence/SKILL.md) | Keeps working until real end-to-end evidence or a true blocker. |
| [`nd-inhibit`](skills/nd-inhibit/SKILL.md) | Checks an action against the goal and your "must not" rules. |
| [`nd-selfmonitor`](skills/nd-selfmonitor/SKILL.md) | Shows one intent line before a destructive action. |
| [`nd-taskboundary`](skills/nd-taskboundary/SKILL.md) | Saves state and marks a clean break when the topic changes. |
| [`nd-closuregate`](skills/nd-closuregate/SKILL.md) | Asks once whether to finish nearly done work before a new task. |

**Breaking loops**

| Skill | What it does |
|---|---|
| [`nd-research-gate`](skills/nd-research-gate/SKILL.md) | After eight research turns with no output, offers to build now. |
| [`nd-hyperfocus-guard`](skills/nd-hyperfocus-guard/SKILL.md) | After ten turns deep in one area, names it and offers a way back. |
| [`nd-setshift`](skills/nd-setshift/SKILL.md) | After three similar failures, proposes a different approach. |
| [`nd-velocity-check`](skills/nd-velocity-check/SKILL.md) | Shows the ratio of ideas captured to items shipped. |

**Lowering load**

| Skill | What it does |
|---|---|
| [`nd-sensory-load`](skills/nd-sensory-load/SKILL.md) | Controls answer length, density, and predictability. |
| [`nd-choicereduce`](skills/nd-choicereduce/SKILL.md) | Shows only the top three options. |
| [`nd-emotion-regulation`](skills/nd-emotion-regulation/SKILL.md) | Separates facts from fear and picks one reversible step. |
| [`nd-environment-scaffold`](skills/nd-environment-scaffold/SKILL.md) | Changes cues and defaults when willpower keeps failing. |

**Companion pack (people and messages)**

| Skill | What it does |
|---|---|
| [`autism-layer`](skills/autism-layer/SKILL.md) | Reads a message literally, drafts scripts, phrases offers as invitations. |
| [`nd-inbox-digest`](skills/nd-inbox-digest/SKILL.md) | Turns an inbox into at most three literal actions. Read-only. |
| [`nd-interrupt-budget`](skills/nd-interrupt-budget/SKILL.md) | Keeps unprompted nudges rare, short, and under your control. |
| [`biz-weekly-review`](skills/biz-weekly-review/SKILL.md) | Reviews your week and gives one focus and at most three commitments. |

## What the installer changes

`install.sh` does the following, according to the script:

1. Copies every folder in `skills/` to `~/.claude/skills/` if
   `~/.claude` exists.
2. Writes the managed block from `templates/claude-always-on.md` into
   `~/.claude/CLAUDE.md`.
3. Does the same for Codex: skills to `~/.codex/skills/`, and the block
   from `templates/codex-always-on.md` into `~/.codex/AGENTS.md`.

The managed block sits between two marker comments. Each run replaces
only that block and keeps the rest of your file. If an agent folder is
missing, the installer prints a warning and skips that agent. It does
not create the folder.

To try the installer without touching your real configuration, set a
different home folder:

```bash
mkdir -p /tmp/nd-test/.claude /tmp/nd-test/.codex
ND_SKILLS_TARGET_HOME=/tmp/nd-test ./install.sh
```

## Update and uninstall

**Update.** Pull the new files and run the installer again.

```bash
git pull
./install.sh
```

**Uninstall.** The pack has no uninstall script. The wiki page
[Uninstall](https://github.com/cpele/nd-skills/wiki/Uninstall) gives the
steps, tested with the installer. In short:

1. Delete the 25 skill folders from `~/.claude/skills/` and
   `~/.codex/skills/`.
2. Delete the managed block between its two marker comments in
   `~/.claude/CLAUDE.md` and `~/.codex/AGENTS.md`.
3. Restart the agent.

## Limits you should know

- The rules are instructions to a language model. The agent can still
  ignore them. The upstream test suite only checks that the rule text is
  present in the skill files. It does not measure how the agent behaves.
- Several skills count turns (8, 10, 5). A turn count is a weak signal.
  The README of the upstream repository explains what a host program
  would need to supply for better signals. The wiki has a page for host
  developers.
- The "Science basis" sections in the skill files are the upstream
  author's own summaries. This fork has not checked them. Treat them as
  background, not as proof.
- The always-on block adds about 30 lines to every new session. That
  text uses part of the agent's context window.

## Documentation

The [wiki](https://github.com/cpele/nd-skills/wiki) holds the longer
material:

- installation details, update, and uninstall;
- how the router and the always-on block work;
- one reference section per skill, with triggers and examples;
- a "I am stuck on this, which skill helps?" index;
- troubleshooting;
- how to run the checks and write a new skill;
- notes for people who build agent hosts;
- the changelog and the fork maintenance notes.

## Get help

- Read the [Troubleshooting](https://github.com/cpele/nd-skills/wiki/Troubleshooting)
  wiki page first.
- Open an issue in this repository for a problem with the
  documentation or with the fork.
- For a problem in a skill or in the installer, check the
  [upstream issues](https://github.com/jpoindexter/nd-skills/issues).

## Contribute

Documentation fixes are welcome. Before you open a pull request, run the
checks:

```bash
python3 scripts/check_behavior_regressions.py
bash -n install.sh
```

The wiki page "Writing a New Skill" describes the skill file format.

## Maintainers, license, and sources

- **Upstream author:** [jpoindexter](https://github.com/jpoindexter).
  The skills, the installer, and the checks are their work.
- **Fork maintainer:** the owner of this repository. The fork adds the
  documentation only.
- **License:** MIT. See [LICENSE](LICENSE). The upstream copyright notice
  stays in place.
- **Sources of the ideas:** the skills paraphrase concepts from the
  *Smart but Scattered* series (Dawson and Guare), *ADD-Friendly Ways to
  Organize Your Life* (Kolberg and Nadeau), *How to Keep House While
  Drowning* (KC Davis), *Your Brain's Not Broken Workbook* (Rosier),
  *Self-Care for Autistic People* (Neff), *Unmasking Autism* (Price), and
  the Oxford NESTL Toolkit. The pack bundles no source text.
