# Uninstall

The pack has no uninstall script. The steps below remove everything the
installer writes. They were tested on a temporary home folder, with the
real installer. The test file kept its own text.

## What gets removed

- 25 skill folders in `~/.claude/skills/` and `~/.codex/skills/`
- The managed block in `~/.claude/CLAUDE.md`
- The managed block in `~/.codex/AGENTS.md`

Nothing else is removed. Your own text in the two rules files stays.

## Steps

Run these commands from the root of a clone of the repository. The first
loop uses the folder names inside `skills/`. This way you delete only
the folders that belong to the pack.

1. Delete the skill folders.

   ```bash
   for name in $(ls skills); do
     rm -rf "$HOME/.claude/skills/$name" "$HOME/.codex/skills/$name"
   done
   ```

2. Define a helper that removes a block between two marker lines.

   ```bash
   rm_block() {
     awk -v s="$2" -v e="$3" '$0==s{skip=1;next} $0==e{skip=0;next} !skip' "$1" > "$1.tmp" && mv "$1.tmp" "$1"
   }
   ```

3. Remove the block from the Claude Code file, if the file exists.

   ```bash
   rm_block "$HOME/.claude/CLAUDE.md" "<!-- nd-skills-always-on -->" "<!-- /nd-skills-always-on -->"
   ```

4. Remove the block from the Codex file, if the file exists.

   ```bash
   rm_block "$HOME/.codex/AGENTS.md" "<!-- nd-skills -->" "<!-- /nd-skills -->"
   ```

5. Restart the agent.

## Check the result

```bash
grep -n 'nd-skills' ~/.claude/CLAUDE.md ~/.codex/AGENTS.md
ls ~/.claude/skills ~/.codex/skills
```

The `grep` command should print nothing. The folders should not list any
pack skill.

## Back up first

Copy the two rules files before you run the steps:

```bash
cp ~/.claude/CLAUDE.md ~/.claude/CLAUDE.md.bak
cp ~/.codex/AGENTS.md ~/.codex/AGENTS.md.bak
```

## Remove by hand

You can also open each rules file in an editor. Delete every line from
the start marker to the end marker, and delete both marker lines.

## If you used the skills-only install

You have no rules block. Delete the skill folders only (step 1). If the
`skills` tool installed them to another place, use the tool's own remove
command. This fork did not check that command.
