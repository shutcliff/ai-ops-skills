# Plan file

The orchestrator's memory. The chat can be summarized; this file can't.

## Parts
Parts 2 to 4 are the plan: writing or changing them needs the user's yes. Parts 1 and 5 are layout: add them without asking.

1. `Orchestrator: on` or `Orchestrator: off`, as the first line.
2. **Goal:** 2 lines.
3. **Done when:** a numbered list; each item checkable against evidence.
4. **Steps:** a checkbox each, one goal each, and what each waits for.
5. **Decisions by orchestrator:** a heading, empty at the start.

## What the orchestrator writes without asking
Only these 4 kinds of lines, in this file only:
1. A tick on a finished step.
2. One evidence line under it: commit, file path, a number.
3. Its own choices under `Decisions by orchestrator`, each with its reason.
4. The on/off line.

Every other edit to shared notes: the user's yes first.

## Example (made-up repos)

```
Orchestrator: on

# Plan: short log format

## Goal
invoice-check and travel-notes log in the short format, and each README says so.

## Done when
1. invoice-check: the format test passes and is committed.
2. travel-notes: the format test passes and is committed.
3. Both READMEs show the format with one example.

## Steps
- [x] Step 1: invoice-check change. Waits for nothing.
  - Evidence: commit a1b2c3d, 5/5 tests, reviewer PASS (round 1).
- [ ] Step 2: travel-notes change. Waits for nothing.
- [ ] Step 3: README lines, one worker per repo. Waits for 1 and 2.

## Decisions by orchestrator
- Log label uses format A, because the rule file names A as the default.
```
