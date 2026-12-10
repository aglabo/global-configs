---
title: "global-configs v0.0.1 Release Note"
description: "Release Note: v0.0.1"
version: "0.0.1"
date: "2026-12-08"
summary:
  - "Shared global configs for linters, formatters, git hooks, and spell checking"
  - "Reusable workflows migrated to aglabo/ci-platform v0.9.3, with a new actions-lock job"
  - "Commit-message generation, lefthook hooks, commitlint, and secret scanning set up"
breaking: false
---

<!-- textlint-disable
  ja-technical-writing/sentence-length,
  ja-technical-writing/max-comma,
  -->

## global-configs v0.0.1 - 2026-12-08

v0.0.1 is the first tagged release.
It provides shared configuration for formatting, linting, spell checking, git hooks,
commit messages, and CI workflow quality checks.

## Highlights

### Formatter and linter configuration

- Add `dprint.jsonc` with line width 120, indent width 2, and LF line endings
  - Version-pinned plugins for typescript, json, markdown, yaml, toml, and shfmt
- Add `ls-lint.yaml` for file and directory naming checks
- Add `shellcheckrc` and track the root rc files
- Unify the textlint `no-mix-dearu-desumasu` setting in block form
- Tidy the headers and `src` paths of markdownlint and betterleaks

### Git hooks with lefthook

- `pre-commit`: run betterleaks, secretlint on staged files, and `gh actions-lock` in parallel
- `prepare-commit-msg`: run betterleaks, secretlint, and `scripts/prepare-commit-msg.sh` in order
- `commit-msg`: run commitlint and secretlint on `COMMIT_EDITMSG` in parallel
- commitlint now treats `build` and `style` as custom types and keeps `revert` as a base type

### Commit-message generation

- Add `scripts/prepare-commit-msg.sh` for the `prepare-commit-msg` hook
- Add the `commit-message-generator` agent, which writes Conventional Commits messages from staged diffs
- Add `.claude/settings.json` for Claude Code

### CI workflows

- Bump the `aglabo/ci-platform` reusable workflows from v0.4.0 (SHA-pinned) to v0.9.3
- Switch secret scanning from `ru-scan-betterleaks.yml` to `ru-scan-secrets.yml`
- Add an `actions-lock` job and the generated `.github/workflows/actions.lock`
- ghalint and jactionlint:
  - Exclude ci-platform reusable workflows from SHA pinning with a wildcard
  - Disable online checks
  - Set `unpinned-uses` to warn and the `actions-lock` rule to error
  - Lower `max-run-lines` from 120 to 100

### Spell checking

- Add `cspell.config.json` with the shared `user.dic` and `textlint.dic` dictionaries
- Register terms such as `jactionlint` and `MSYS`

## Other Changes

- Add `configs/cliff.toml` for git-cliff and `global-config.json`
- Reorganize `.editorconfig` and `.gitignore`
  - Add Beads and Dolt exclusions
  - Track TOML files under `configs/` and the cSpell dictionary directory
- Delete `secretlint.config.yaml`

## Migration

No migration is required for this release.
If you rely on `secretlint.config.yaml`, note that it has been removed from this repository.
