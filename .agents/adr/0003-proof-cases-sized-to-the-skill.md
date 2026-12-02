# 0003. Proof cases sized to the skill

Date: 2026-11-29. Status: accepted.

## Context

The promotion gate asked for at least 3 proof cases, and the readiness audit's merge gate asked for more: a runner (CI or a pre-merge command) and 3 passing runs per case. For a skill that is only instructions, a runner means building test code around a text file, and 3 runs per case triples the cost of every change. Matt Pocock's `skills` repo, which this repo's structure follows (decision 0001), has no behaviour tests at all. The rule also lived in two places, `CLAUDE.md` and the audit, which could drift apart.

## Decision

- The proof rule lives in the readiness audit only. `CLAUDE.md` points to it.
- An **instructions-only skill** (no scripts, and its own steps write nothing to a real system) needs at least 3 proof cases and one dated pass per case in its run log, `evaluations/runs.md`, on or after the skill's last change. No runner, no 3-runs rule.
- A skill with code, or one that writes to real systems, keeps the full rule: a runner and 3 passes per case.
- Proof cases stay. We keep them, unlike Matt's repo, because a written-down expected result has caught real problems in dry runs that reading the skill did not.

## Consequences

- Publishing an instructions-only skill takes one hand run per case after the last edit, recorded in one line each.
- A pass from before the last edit no longer counts, so the run log has to be refreshed after each change.
- The audit's proof check now has two paths, and its own proof cases cover both.
