# Troubleshooting

## The installer printed a warning about a missing folder

```text
⚠ Claude Code directory not found at /home/you/.claude
```

The installer only works on an agent folder that already exists. It does
not create one. Create the folder, or start that agent once so the agent
creates it. The second option was not verified by this fork. Then run
`./install.sh` again.

## `/nd` is not found

1. Restart the agent. A running session does not see new skills.
2. Check that `~/.claude/skills/nd/SKILL.md` exists.
3. In Codex, use `$nd`. Codex has no custom `/nd` command, according to
   the upstream README.

## The agent does not seem to follow the rules

1. Check that you ran `./install.sh`, not only the `npx` command. Only
   the script writes the always-on block.
2. Check that the rules file holds the block. Look for the line
   `<!-- nd-skills-always-on -->` in `~/.claude/CLAUDE.md`, or
   `<!-- nd-skills -->` in `~/.codex/AGENTS.md`.
3. Start a new session after the install.
4. Remember the limit: the rules are instructions to a language model,
   and the model can ignore them. See [Sources and Limits](sources-and-limits.md).
5. Call a skill by name or use `/nd` to make the agent apply it now.

## The agent talks to me too much about "patterns"

The gates for research, hyperfocus, drift, and closure each speak once
and do not block. To stop optional scaffolding for the current task, type
`/nd off` or `$nd off`. For a permanent change, edit your rules file or
remove the skill. See [Uninstall](uninstall.md).

## I get unprompted nudges

The skill `nd-interrupt-budget` keeps nudges to a daily budget, three per
day unless you set another number. It applies to hosts and agents that
can speak without being asked. A plain chat agent does not send
unprompted messages. If a tool sends many, say "no nudges" to the agent
or turn the nudges off in the tool. See [For Host Developers](for-host-developers.md).

## My own text in the rules file changed

The installer replaces only the lines between the two marker lines. If
you edit inside the markers, the next run overwrites your edit. Keep your
own text outside the markers.

## I see the block twice

Run `grep -n 'nd-skills' ~/.claude/CLAUDE.md`. Each block has one start
and one end marker. If you see more than one pair, remove the extra pair
by hand, or follow [Uninstall](uninstall.md) and install again. This fork did
not reproduce a case of a double block. The installer test inserted one
block after two runs.

## A removed skill is still installed

The installer does not delete old folders. Delete the folder by hand
from `~/.claude/skills` or `~/.codex/skills`.

## The check script fails

Run it and read the message:

```bash
python3 scripts/check_behavior_regressions.py
```

Each line names a case and the missing rule phrase. See
[Evaluation and Regression Checks](evaluation-and-regression-checks.md).

## Still stuck

Open an issue in this repository. For a problem in a skill or in the
installer, also look at the
[upstream issues](https://github.com/jpoindexter/nd-skills/issues).
