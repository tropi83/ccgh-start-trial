---
title: Copied task
status: active
depends_on: []
impacts: []
validated_by: tropi83
validated_at: 2026-12-29T13:46:03.325Z
launched_by: tropi83
launched_at: 2026-12-29T13:47:11.540Z
launched_tasks:
  - tasks/01-say-goodbye.md
---

# Copied task

## Problem

A person can open an issue that carries the mark of a task before the bridge opens its own. The bridge then followed
theirs.

## Goals

- The launch creates the issue of the task, and writes its number in the task.
- The issue the person wrote keeps its body and gets no comment.
- The run names it.

## Non-goals

- Merging anything: the trial ends once the launch has been read.

## Contract

- The workflows of this branch point at the code under test.
- One task, `01-say-goodbye.md`, and one issue written by hand that ends with its mark.

## Failure modes

- The bridge follows the other issue: its body changes, and the task receives its number.

## Risks

- The person is the owner of the repository and not a stranger. The bridge only looks at whether it opened the issue.

## Open questions

None blocking.
