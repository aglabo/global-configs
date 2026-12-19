---
title: "global-configs v0.0.2 Release Note"
description: "Release Note: v0.0.2"
version: "0.0.2"
date: "2026-12-19"
summary:
  - "arbitre config added alongside the jactionlint config"
  - "Reusable workflows updated to aglabo/ci-platform v0.9.4"
  - "global-config.json renamed to meta.json"
breaking: false
---

<!-- textlint-disable
  ja-technical-writing/sentence-length,
  ja-technical-writing/max-comma,
  -->

## global-configs v0.0.2 - 2026-12-19

v0.0.2 is a maintenance release.
It adds an arbitre configuration, updates the CI reusable workflows,
and tidies the project metadata, secret scanning, and documentation settings.

## Highlights

### arbitre configuration

- Add `arbitre.yaml`, based on `jactionlint.yaml`
- Keep `jactionlint.yaml` for jactionlint support

### CI workflows

- Bump the `aglabo/ci-platform` reusable workflows from v0.9.3 to v0.9.4

## Other Changes

- Rename `global-config.json` to `meta.json`
- Set `minVersion` in `betterleaks.toml` to `2.0.0` and remove `betterleaksMinVersion`
- Exclude the English documents `README.md` and `.github/SECURITY.md` from textlint
- Fix the language link order and wording in `README.ja.md`

## Migration

If you refer to `global-config.json`, change the reference to `meta.json`.
`betterleaks.toml` now declares `2.0.0` as its minimum version, so check the betterleaks version you use.
