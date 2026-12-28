# Writing a New Skill

This page describes the shape that the existing skills have. It is derived
from reading all 25 skill files, the installer, and the check script.
There is no formal specification in the repository.

## 1. Create the folder

```text
skills/
  nd-my-skill/
    SKILL.md
    agents/
      openai.yaml    (optional)
```

The installer copies every folder under `skills/`, so a new folder is
installed with no change to the script.

## 2. Write `SKILL.md`

Start with a header block:

```markdown
---
name: nd-my-skill
description: One or two sentences. Say when the skill applies, and what it does.
---
```

The `name` matches the folder name. The `description` is what the agent
reads to decide whether the skill matches a request. Put the trigger
conditions in it.

Then write the body. The newer skills use these sections:

| Section | Content |
|---|---|
| Title and one line of purpose | What the skill protects |
| When to apply / trigger | Stated signals or counts. Avoid guessing your state |
| Procedure or Rules | Numbered, concrete steps. A short output shape in a code block helps |
| Guardrails | What the skill must not do. Include "do not diagnose" |
| Completion Check | What you can see when the skill worked |
| Source Basis | Where the idea comes from, paraphrased |

Older skills use "What this addresses", "Instructions", and "Science
basis" instead. Pick one style and keep it.

Rules that run through the pack, which a new skill should keep:

- Act on explicit statements or counts, not on style, typos, or silence.
- Never block. Offer a choice and accept "skip".
- Prefer an action to a question. Inspect before asking.
- Keep any message to one idea, and keep a way for you to dismiss it.
- Make safety, consent, and irreversible steps stay in force at low
  capacity.

## 3. Add metadata for Codex (optional)

The file `agents/openai.yaml` looks like this (from the `nd` skill):

```yaml
interface:
  display_name: "ND Router"
  short_description: "Route a task through the ND support skill pack."
  default_prompt: "Use $nd to select and apply the smallest useful neurodivergent-support skills to the current task, then continue the work."

policy:
  allow_implicit_invocation: false
```

Set `allow_implicit_invocation` to `true` when the agent may start the
skill without being asked. Eleven skills ship this file. The other 14 do
not, so the file is optional.

## 4. Add the always-on line

Add one bullet to both templates, `templates/claude-always-on.md` and
`templates/codex-always-on.md`. Keep each bullet to one or two sentences
that say when the skill applies and what the agent does. Keep the two
files the same, except for the heading and the markers.

## 5. Add a regression case

Add a case to `evals/behavior-regressions.json`. See
[Evaluation and Regression Checks](evaluation-and-regression-checks.md).

## 6. Update the counts

`install.sh` prints a fixed sentence at the end: "All 25 skills and their
always-on behaviors are synchronized." The README also says 25. Update
both when the number changes.

## 7. Test

```bash
python3 scripts/check_behavior_regressions.py
bash -n install.sh
mkdir -p /tmp/nd-test/.claude /tmp/nd-test/.codex
ND_SKILLS_TARGET_HOME=/tmp/nd-test ./install.sh
ls /tmp/nd-test/.claude/skills
```

Check that your skill folder is in the list, and that the managed block
holds your bullet.

## 8. Try it with an agent

Install in a real home folder, restart the agent, and give it a request
that should start the skill. Then give it a request that should not.
Both results matter.

## Style for documentation

Fork documentation is plain and short. Keep sentences short, use active
voice, and name each command in a code block.
