# Changelog

The upstream notes come from the upstream README and from the Git
history of the base commit of this fork. This fork changes
documentation only.

## This fork

### Unreleased

- Rewrote the README for developers who use Claude Code or Codex. It
  follows the GitHub guidance for README files.
- Added this documentation folder, `docs/`.
- Moved the "What's New" notes, the ambient signals section, and the
  audit pointer out of the README. They now live here and in
  [For Host Developers](for-host-developers.md).
- Skills, templates, installer, and checks are unchanged.

## Upstream

The upstream repository has release tags `v2.0.0` and `v2.1.0`. Its
README also lists v2.2.0, but the repository has no tag for it at the
base commit of this fork.

### v2.2.0 (2026-10-28)

- Companion pack: `autism-layer` (literal reading, scripts,
  invitations), `biz-weekly-review` (coach-style week review),
  `nd-interrupt-budget` (silent by default, a nudge budget the person
  sets), `nd-inbox-digest` (at most three literal actions, read-only).
- Ambient signals section: what a host must supply for turn-count
  triggers, and the working-memory schema gap.

The Git date is the date of the commits that added these items.

### v2.1.0

- Adds the manual `nd` router for one-command access to the pack.
  The Git history dates the router to 2026-07-22.

### v2.0.0

- Six new skills: routing, functional minimums, decomposition, goal
  persistence, environmental scaffolding, and emotion regulation.
- Fixes derived from conversation review: constraint loss, premature
  stopping, false completion, and needless questions.
- Synchronized always-on instructions for Claude Code and Codex, with the
  text around the block kept.
- Redacted conversation-audit tooling and deterministic behavior
  regression cases. The audit report is dated 2026-07-21.

### Later commits

- 2026-08-02: task decomposition made restart-safe.
- 2026-12-10: a practical skill example added to the README.
