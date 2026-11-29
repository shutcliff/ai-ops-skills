# 0004. One source, copies elsewhere

Date: 2026-11-29. Status: accepted.

## Context

Some skills here are also used inside the owner's employer, through an internal company plugin. Editing a skill in two places makes the versions drift. Making the company plugin the source would tie this public repo to one employer, and the owner would lose the source on leaving. Keeping two independent versions breaks the rule of one source for every skill.

## Decision

- This repo is the source of every skill in it. Every change lands here first.
- A company plugin holds a **copy**, made by a copy step, never edited by hand. The copy does not name its source: nothing in it points to this repo. Which version it holds is recorded only by the copy step, on the owner's side. The copy's own readme names the owner as the person to ask and says changes go through them.
- Anything specific to one company stays out of the skill. It goes into the copy step's private files (company fields, readme, house rules), or into the setup answers each person keeps in their own `CLAUDE.md`.
- If the owner leaves, the company's copy becomes the company's own: a named second owner there edits it in place and stops copying from this repo. The MIT license already allows this.

## Consequences

- The company is covered without depending on the owner's personal repo.
- Each copy step is one more thing to run after a release.
- Nobody at the company can tell from the copy where it came from, so the owner's readme line is the only pointer to who maintains it. The copy step also checks, before each save, that nobody edited the copy by hand.
- The second owner for a company copy is named in that company, not here.
