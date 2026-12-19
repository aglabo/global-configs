---
title: "CHANGELOG"
description: "ChangeLog: 0.0.2"
version: "0.0.2"
date: "2026-12-19"
summary:
  - "0.0.2: Add the arbitre config, rename the project metadata file to meta.json, and update CI to aglabo/ci-platform v0.9.4"
---

<!-- textlint-disable
  ja-technical-writing/sentence-length,
  ja-technical-writing/max-comma,
  -->
<!-- markdownlint-disable line-length -->

## CHANGELOG

## 0.0.2 - 2026-12-19

### Documentation

- Fix the language link order and wording in `README.ja.md`.

### CI

- Bump the `aglabo/ci-platform` reusable workflows from v0.9.3 to v0.9.4.

### Config

- Add `arbitre.yaml`, based on `jactionlint.yaml`, and keep `jactionlint.yaml` for jactionlint support.
- Rename `global-config.json` to `meta.json`.
- Set `minVersion` in `betterleaks.toml` to `2.0.0` and remove `betterleaksMinVersion`.
- Exclude the English documents `README.md` and `.github/SECURITY.md` from textlint in `.textlintignore`.

## 0.0.1 - 2026-12-08

### Features

- Add `dprint.jsonc` with a global setup (line width 120, indent width 2, LF) and version-pinned plugins for typescript, json, markdown, yaml, toml, and shfmt.
- Add `ls-lint.yaml` for file and directory naming checks, and `shellcheckrc` with the root rc files now tracked (#3).
- Add `scripts/prepare-commit-msg.sh` and the `commit-message-generator` agent, which generates Conventional Commits messages from staged diffs.
- Add `configs/cliff.toml` for git-cliff, `global-config.json`, and `.claude/settings.json`.

### Documentation

- Add the shared cSpell configuration `cspell.config.json` with the `user.dic` and `textlint.dic` dictionaries (including `jactionlint` and `MSYS`) (#2).

### CI

- Bump the `aglabo/ci-platform` reusable workflows from v0.4.0 (SHA-pinned) to v0.9.3.
- Switch the secret scan caller from `ru-scan-betterleaks.yml` to `ru-scan-secrets.yml` and rename the job to `scan-secrets`.
- Add the `actions-lock` job to `ci-workflows-qa.yml` and the generated `.github/workflows/actions.lock`.

### Config

- Add `lefthook.yml` with `pre-commit` (betterleaks, secretlint, `gh actions-lock` in parallel), `prepare-commit-msg` (betterleaks, secretlint, `prepare-commit-msg.sh`), and `commit-msg` (commitlint, secretlint) hooks.
- Update `commitlint.config.mjs`: move `build` and `style` to custom commit types and keep `revert` as a base type.
- Update `ghalint.yaml` and `jactionlint.yaml`: exclude the ci-platform reusable workflows from SHA pinning with a wildcard, disable online checks, enable `unpinned-uses` (hash-pin and ref-pin) at warn level, enable the `actions-lock` rule at error level, and lower `max-run-lines` from 120 to 100.
- Unify the textlint `no-mix-dearu-desumasu` setting in block form, and exclude generated Beads files in `.textlintignore`.
- Tidy the headers, `src` paths, and copyright notices of markdownlint and betterleaks.
- Reorganize `.editorconfig` (ASCII section separators, wider temp and `.local` exclusions, shfmt `function_next_line` false, document settings for md, mdx, and txt).
- Reorganize `.gitignore`: add Beads and Dolt exclusions, and track TOML files under `configs/` and the cSpell dictionary directory.

### Removed

- Delete `secretlint.config.yaml`.
