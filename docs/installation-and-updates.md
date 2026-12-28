# Installation and Updates

## Before you start

You need one of these agents:

- Claude Code (skills folder `~/.claude/skills`, rules file
  `~/.claude/CLAUDE.md`)
- Codex (skills folder `~/.codex/skills`, rules file
  `~/.codex/AGENTS.md`)

For the recommended install you also need `git`, Bash, `awk`, `cp`, and
`mktemp`. These come with macOS and with most Linux systems. The
installer was not tested on Windows. Use a Bash shell such as WSL there.

## Two layers, two install ways

The pack has two layers:

- **Skills.** Folders the agent can load when a request matches a skill.
- **Always-on rules.** A short block of text in your agent
  configuration. The agent reads it at the start of every session. It
  tells the agent when each skill applies, without loading each full
  skill.

| Way | Skills | Always-on rules |
|---|---|---|
| `./install.sh` (recommended) | Yes | Yes |
| `npx skills add jpoindexter/nd-skills` | Yes | No |

Without the always-on rules, the agent applies a skill only when your
request matches the skill description, or when you call it. Many
behaviors, such as the research gate, work best with the rules.

## Install with the script

```bash
git clone https://github.com/cpele/nd-skills.git
cd nd-skills
./install.sh
```

Expected output, for each agent folder that exists:

```text
Installing skills to Claude Code (/home/you/.claude/skills)...
  ✓ autism-layer
  ...
  ✓ synchronized always-on block in /home/you/.claude/CLAUDE.md
```

The last lines say that 25 skills are synchronized and ask you to
restart the agent.

If the script prints a warning that an agent folder was not found, it
skipped that agent. See [Troubleshooting](troubleshooting.md).

## Install the skills only

```bash
npx skills add jpoindexter/nd-skills
```

The command comes from the upstream README. This fork did not run it.

## Restart the agent

Close the agent session and start a new one. A running session keeps the
skills and rules it loaded at start.

## Check the install

1. List the skill folders. The command prints 25 if you have no other
   skills whose names start with `nd`:

   ```bash
   ls ~/.claude/skills | grep -c -E '^(nd|autism-layer|biz-weekly-review)'
   ```

   The folder names are the same in `~/.codex/skills`.

2. Check the rules block. This command prints `2`, the start marker and
   the end marker:

   ```bash
   grep -c 'nd-skills-always-on' ~/.claude/CLAUDE.md
   ```

   For Codex, open `~/.codex/AGENTS.md` and look for the lines
   `<!-- nd-skills -->` and `<!-- /nd-skills -->`.

3. In a new session type `/nd status` (Claude Code) or `$nd status`
   (Codex).

## Try the installer without risk

The installer reads the variable `ND_SKILLS_TARGET_HOME`. It then writes
to that folder, not to your real home folder.

```bash
mkdir -p /tmp/nd-test/.claude /tmp/nd-test/.codex
ND_SKILLS_TARGET_HOME=/tmp/nd-test ./install.sh
```

Look at the result, then delete `/tmp/nd-test`.

## Run the installer again

You can run `./install.sh` as often as you want. Each run:

- copies the skill folders again, which overwrites the installed copies
  of the same skills;
- replaces the managed block and keeps the text around it.

Do not edit installed skill files and expect the edits to last. The next
run overwrites them.

## Update

```bash
cd nd-skills
git pull
./install.sh
```

Then restart the agent. The installer does not delete a skill that the
newer version removed. If the changelog says a skill was removed, delete
its folder by hand.

## Where the files go

| What | Claude Code | Codex |
|---|---|---|
| Skill folders | `~/.claude/skills/<name>/` | `~/.codex/skills/<name>/` |
| Rules file | `~/.claude/CLAUDE.md` | `~/.codex/AGENTS.md` |
| Rules source in this repository | `templates/claude-always-on.md` | `templates/codex-always-on.md` |

See [Managed Blocks and Configuration](managed-blocks-and-configuration.md)
for the marker lines.
