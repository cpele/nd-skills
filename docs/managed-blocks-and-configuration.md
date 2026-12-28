# Managed Blocks and Configuration

The installer adds one managed block to your agent rules file. This page
explains the block, how the installer keeps it up to date, and how to
change it.

## The two blocks

| Agent | File | Start marker | End marker | Source in this repository |
|---|---|---|---|---|
| Claude Code | `~/.claude/CLAUDE.md` | `<!-- nd-skills-always-on -->` | `<!-- /nd-skills-always-on -->` | `templates/claude-always-on.md` |
| Codex | `~/.codex/AGENTS.md` | `<!-- nd-skills -->` | `<!-- /nd-skills -->` | `templates/codex-always-on.md` |

The two templates are the same except for the heading and the marker
lines. The Claude Code heading is "ND Skills — always on". The Codex
heading is "Neurodivergent Agent Skills — always on". Each template holds
a short intro and one bullet per skill, 24 bullets in all.

## How the installer updates a block

The installer runs an `awk` program (function `sync_managed_block` in
`install.sh`). It works like this:

1. If the target file does not exist, it creates an empty file.
2. It copies the file line by line to a temporary file.
3. At the first start marker it writes the whole new block, and it skips
   the old lines up to the end marker.
4. If the file has no start marker, it adds the block at the end, after a
   blank line.
5. It replaces the original file with the temporary file.

The program also has code for an older block format that had no end
marker. It looks for a bullet for `nd-sensory-load` as the old last line.
A normal install does not use this path.

The result: your text before and after the block stays. Text inside the
markers is replaced on every run.

## Change what is always on

You have three safe options:

- **Remove one skill's line.** Edit the template in your clone, and run
  `./install.sh` again. The skill folder stays installed, and the agent
  can still use it when a request matches, but the always-on block no
  longer mentions it.
- **Add your own rules.** Write them outside the markers.
- **Turn off scaffolding for one task.** Type `/nd off` or `$nd off`.

Do not edit inside the markers in your home folder. The next installer run
overwrites the edit.

## Environment variable

| Variable | Effect |
|---|---|
| `ND_SKILLS_TARGET_HOME` | The installer uses this folder instead of `$HOME` |

## Files the installer never writes

- Any file outside `.claude` and `.codex` of the target home
- Any project folder
- Any setting that is not the skill folders and the managed block

## Behavior on missing folders

If `~/.claude` is missing, the installer prints a warning and skips
Claude Code. It does the same for `~/.codex`. It does not create either
folder.
