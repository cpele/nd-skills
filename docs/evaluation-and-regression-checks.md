# Evaluation and Regression Checks

The repository has two scripts and one data file for checks.

| File | Job |
|---|---|
| `evals/behavior-regressions.json` | A list of cases. Each case names skills and phrases that must stay in those skills |
| `scripts/check_behavior_regressions.py` | Reads the cases and checks the skill files |
| `scripts/audit_conversations.py` | Mines your own local agent logs for failure signals (optional) |

## Run the regression check

```bash
python3 scripts/check_behavior_regressions.py
bash -n install.sh
```

On the base version of this fork the output is:

```text
Behavior regression check passed: 12 cases
```

`bash -n install.sh` only checks the syntax of the installer. It prints
nothing when the syntax is valid.

## What the check proves

For each case, the script:

1. Loads the `SKILL.md` file of every skill named in the case.
2. Joins the texts, and compares them in lowercase.
3. Fails if any required phrase is missing.
4. Also fails if `skills/nd/agents/openai.yaml` is missing, or if it does
   not contain `allow_implicit_invocation: false`.

So the check proves that rule **text** is still in the files. It does not
prove that an agent obeys the rules. The upstream audit report says the
same: conversation-level tests are still needed to measure how well
new answers follow the rules.

## Case format

```json
{
  "id": "retain-positive-and-negative-constraints",
  "scenario": "Update the presentation only. Do not modify the microsite.",
  "skills": ["nd-working-memory", "nd-inhibit"],
  "requirements": ["constraint ledger", "intended target", "must not"]
}
```

| Field | Meaning |
|---|---|
| `id` | Short name for the case |
| `scenario` | A sentence that describes the situation. The script does not read it |
| `skills` | Skill folder names. The script checks their `SKILL.md` files |
| `requirements` | Phrases that must appear in at least one of those files |

The file has `"schema_version": 1` at the top.

## Add a case

1. Add an object to the `cases` list.
2. Use phrases that really appear in the skill text.
3. Run the check. It must pass.
4. To see the check work, remove one phrase from a skill in a scratch copy
   and run it again. It must fail with the case id.

## The conversation audit script

`scripts/audit_conversations.py` reads agent session logs in JSON Lines
format. By default it looks under `~/.claude/projects`,
`~/.codex/sessions`, and `~/.codex/archived_sessions`. According to its
header text, the report holds counts and short redacted excerpts, and
never whole messages, tool results, hidden reasoning, or file contents.

Options (from `--help`):

| Option | Meaning |
|---|---|
| `--claude-root`, `--codex-root` | Folders to read |
| `--include-subagents` | Count subagent files too |
| `--examples-per-signal` | Number of excerpts for each signal |
| `--snippet-chars` | Length of each excerpt |
| `--output` | Where to write the report |

Read the report before you share it. The script redacts paths, emails,
URLs, and tokens, but a short excerpt can still hold private words. This
fork did not run the script, because it reads personal logs.

## The upstream audit report

`docs/conversation-audit-2026-07-21.md` records one audit by the upstream
author, of their own sessions. It lists four failure groups (lost
constraints, stopping at milestones, "done" claims without evidence, and
questions that the code could answer). It lists the skill changes that
followed. It says the signal counts are leads, not proof, and that the
static checks cover rule text only.
