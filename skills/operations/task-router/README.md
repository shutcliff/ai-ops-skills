# task-router

**What it does:** picks the Claude model and effort level for each piece of work Claude hands off, so cheap work (finding, listing, sorting) runs on a cheap model and judgment (design, review, anything costly to get wrong) gets the strong one. It also caps how many helpers run at once and re-runs only what failed.

**Who runs it:** anyone who asks Claude to split work across helpers (subagents), fan out research, or process a batch, and wants it to cost less.

**What it produces:** no file. Claude names a model and effort on every helper it starts, and tells you in one line if this conversation itself should switch model.

## How it starts

Model-invoked: Claude starts it on its own when you mention cost, tokens, speed, usage limits, "which model" or "fan out", or before it starts helpers or new sessions.

## Before you start

- **Requires Claude Code** for the full effect: only there can Claude set a model per helper. Check with `claude --version`; version 2.1.292 or newer lets it set effort per helper too. Update with `claude update`. In claude.ai and Cowork it still applies the two-pass rule, in smaller batches it does itself.
- Nothing else to install.

## Your own rules

Put your team's rules in a file called `house-rules.md` in the skill's `references` folder (for example "at most 3 helpers at once"). They win over the skill's defaults. The file is yours: plugin updates do not touch it if you copied the skill; with the plugin install, keep the file in a copy of the skill instead.

## First thing to type

"Classify these 200 support tickets as billing or technical; use a cheap pass first."

## What a good result looks like

Claude plans a first pass on Haiku at low effort that labels every ticket yes, no or unclear, then a second pass on a stronger model for the unclear ones plus a 10% spot check. Every helper has its model named. At most 5 run at once unless you approve more.

## Check it works

The proof cases are in `evaluations/tests.md` and the dated runs in `evaluations/runs.md`.

## When something looks wrong

| What you see | What it means | What to do |
|---|---|---|
| Every helper runs on the same model | `CLAUDE_CODE_SUBAGENT_MODEL_FORCE` or an agent file sets it | See `references/claude-code.md`, then unset it |
| The effort you set is ignored | `CLAUDE_CODE_EFFORT_LEVEL` is set | Unset it, or accept it |
| Costs jumped mid-conversation | The model was switched; each model has its own cache | Pick the model at the start of a task |
| A model name or price looks out of date | Models change faster than this skill | Check the "Last checked" date in `SKILL.md` and open an issue |

**Who to ask:** the repository's maintainer, through an issue on the repository.
