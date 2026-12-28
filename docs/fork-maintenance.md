# Fork Maintenance

This page is for the maintainer of the fork.

## What differs from upstream

| Area | Status |
|---|---|
| `README.md` | Rewritten in this fork |
| `docs/` pages, except the audit report | Added in this fork |
| `skills/`, `templates/`, `install.sh`, `scripts/`, `evals/`, `docs/`, `LICENSE` | Same as upstream at the base commit |

Base commit: `37c3177` ("docs: add a practical skill example",
2026-12-10).

## Remotes

| Remote | URL | Use |
|---|---|---|
| `origin` | Your fork on GitHub | Push your work here |
| `upstream` | `https://github.com/jpoindexter/nd-skills.git` | Fetch upstream changes here |

Add the remote after you clone your fork:

```bash
git remote add upstream https://github.com/jpoindexter/nd-skills.git
git remote -v
```

## Take in upstream changes

1. Fetch.

   ```bash
   git fetch upstream
   ```

2. See what changed.

   ```bash
   git log --oneline main..upstream/main
   git diff main upstream/main --stat
   ```

3. Merge into a working branch.

   ```bash
   git switch -c sync/upstream-$(date +%Y-%m-%d) main
   git merge upstream/main
   ```

4. Solve conflicts. Conflicts are most likely in `README.md`. Keep the
   fork's structure, and bring in new facts from upstream.

5. Update the documentation for every change in a skill, in the
   installer, or in the checks:

   - the skill count in the README and in [Skill Reference](skill-reference.md);
   - the tables in [Skills by Situation](skills-by-situation.md);
   - the [Changelog](changelog.md);
   - the case count on [Evaluation and Regression Checks](evaluation-and-regression-checks.md).

6. Run the checks.

   ```bash
   python3 scripts/check_behavior_regressions.py
   bash -n install.sh
   ```

7. Open a pull request inside your fork, and merge it.

## Documentation checklist for each release

- [ ] Skill count is the same in the README, `docs/`, and `install.sh`
- [ ] Every link in the README works
- [ ] Every command in the docs matches the code
- [ ] The README still answers the five questions that GitHub lists:
      what the project does, why it is useful, how to start, where to get
      help, and who maintains it
- [ ] The README is far below the 500 KiB limit that GitHub renders

## Account name in links

The README and the pages in `docs/` link to `https://github.com/cpele/nd-skills`.
If the fork moves to another account, replace `cpele` in these links.

```bash
grep -rn 'github.com/cpele/' README.md
grep -rn 'github.com/cpele/' .
```

Run the second command in the `docs/` folder.

## Sharing back

This fork has no plan to offer a pull request to upstream. If that
changes, send the documentation as a separate pull request. Skill changes
belong in upstream, with the upstream author's agreement.
