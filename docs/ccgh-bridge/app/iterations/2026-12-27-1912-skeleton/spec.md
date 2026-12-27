---
title: Skeleton
status: shipped
depends_on: []
impacts: []
validated_by: tropi83
validated_at: 2026-12-27T19:15:10.679Z
launched_by: tropi83
launched_at: 2026-12-27T19:28:47.116Z
launched_tasks:
  - tasks/01-greet-the-reader.md
  - tasks/02-configure-the-checks.md
---

# Skeleton

## Problem

The repository was started by `ccgh init` and holds no product. `ccgh validate` warns that nobody has
chosen its checks.

## Goals

- `hello.txt` exists at the root and greets its reader.
- `ccgh.json` has a `check` key, and `ccgh validate` no longer warns.

## Non-goals

- Any code, language or package: this repository is a trial.

## Contract

- `hello.txt` holds one line, `Hello, reader.`
- `check` in `ccgh.json` is `["git --version"]`, a command present everywhere and without effect.

## Failure modes

A failing check refuses the commit locally and fails `validate` on the pull request.

## Risks

`git --version` proves that the checks run, and nothing about the content.

## Open questions

None blocking.
