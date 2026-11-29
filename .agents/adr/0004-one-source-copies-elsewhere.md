# 0004. One source, copies elsewhere

Date: 2026-11-29. Status: accepted.

## Context

Some skills here are also used inside the owner's employer, through an internal company plugin. Editing a skill in two places makes the versions drift. Making the company plugin the source would tie this public repo to one employer, and the owner would lose the source on leaving. Keeping two independent versions breaks the rule of one source for every skill.

## Decision

- This repo is the source of every skill in it. Every change lands here first.
- A company plugin holds a **copy**, made by a copy step, never edited by hand. The copy carries a short note: where it came from, which version, and what to do if the owner leaves.
- Anything specific to one company stays out of the skill. It goes into the setup answers each person keeps in their own `CLAUDE.md`.
- If the owner leaves, the company's copy becomes the company's own: a named second owner there edits it in place and stops copying from this repo. The MIT license already allows this.

## Consequences

- The company is covered without depending on the owner's personal repo.
- Each copy step is one more thing to run after a release.
- The second owner for a company copy is named in that company, not here.
