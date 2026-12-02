# Briefs

Two kinds: the worker brief and the reviewer brief. Keep each under 250 words. Link files instead of pasting them.

## Worker brief
Every worker gets these 4 parts, in this order.

1. **Goal:** the one thing that changes or gets answered, and why, in two lines.
2. **Where:** for a repo change, the repo path (inside the setup's repos folder), the files, and where the repo change rule lives (a link, never a copy). For research or analysis, the sources to read.
3. **Done looks like:** a numbered list the worker can check itself, taken from the plan's Done-when items.
4. **Do not touch:** other repos, files with someone else's uncommitted changes, shared notes, frozen work, real names in commits.

Close with one line for the kind of work:
- Repo change: "Follow the repo change rule linked above. Report the commit hash and test results, then stop."
- Research or analysis: "Cite a source for every claim. Mark gaps as gaps. Report the answer, then stop."
- Draft: "Save it at <path>. Report the path, then stop."

A worker session that must wait for another step gets one more line at the very end: "Wait. Reply only 'Waiting.' and end your turn. Start when the orchestrator sends 'Start now.'" Subagent workers need no waiting line: start them when their step unblocks.

## Reviewer brief
A fresh subagent, never the worker that made the result.

1. **Step goal and the Done-when items it touches,** copied from the plan file.
2. **The real result:** the commit and the command to run its tests, the file path, or the sources. Never the worker's summary.
3. **Check:** each item, pass or fail, with the evidence. For research, check every claim against its source.
4. **Report:** "PASS" or "FAIL", then one line per failed item: what fails and the exact evidence. Suggest no fixes beyond that; the orchestrator decides.

## Example worker brief (made-up repo and people)

> **Goal:** invoice-check writes its daily log line in the new short format, so the weekly summary can read it. The format changed on 3 Mar.
>
> **Where:** `<repos folder>/invoice-check`: `scripts/log_line.py` and its test `tests/test_log_line.py`. The format rule: `docs/rules/log-format.md`, section "Log line". The repo change rule: the link from the setup section.
>
> **Done looks like:**
> 1. A new test with the example from the rule fails before the change and passes after.
> 2. All existing tests pass.
> 3. One commit: `log-line: short format from the 3 Mar rule`.
> 4. Your report: the commit hash, tests passed out of total, and anything you couldn't do.
>
> **Do not touch:** any other repo; `config/` (Dana has uncommitted changes there); the shared notes; no real customer names in tests.
>
> Follow the repo change rule linked above. Report the commit hash and test results, then stop.
