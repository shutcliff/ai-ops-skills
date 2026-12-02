# orchestrate

**What it does:** turns a Claude session into the orchestrator of a whole written plan. It hands each goal to its own worker (a session or a helper subagent), has a separate reviewer check every result, records progress in the plan file, and stays on until every "Done when" item has evidence. You hear one line per finished step and only the decisions that are yours.

**Who runs it:** anyone with a plan of several steps, often across several repos, who wants Claude to run it to the end without checking in at every step.

**What it produces:** the work each step asks for (commits, files, answers), plus a plan file that shows each finished step with its evidence and the choices Claude made on its own. At the end, one final report.

## How it starts

User-invoked: type `/orchestrate` and name your plan file. Claude never starts it on its own.

## Before you start

- **Requires** Claude Code. Check with `claude --version`; update with `claude update`.
- **Sessions mode (best) requires** the Claude desktop app, in its Code tab. There Claude can start and message other sessions, up to 4 working at once. To check: open the Code tab and ask Claude "can you start a new session?". If it can, you are in sessions mode.
- **Subagents mode:** any other Claude Code. Fewer workers run at once, and each returns its result to the main session. Everything else works the same.
- **A plan file** (for example `plan.md`) with a goal, a "Done when" list and steps. No file yet: Claude writes one from your request and asks for one yes (see `references/plan-file.md`).
- **First run:** Claude asks 2 questions (which folder holds your repos, and which rule or skill to follow when changing a repo) and saves the answers in an "Orchestrate setup" section of your CLAUDE.md. Later runs skip this.
- **Optional:** the `task-router` skill picks the model and effort for each worker. Without it, Claude uses a cheaper model for reading and a stronger one for review.

## First thing to type

"/orchestrate plan.md"

## What a good result looks like

Claude writes "Orchestrator: on" at the top of the plan file and starts the first workers. You get short lines such as "Step 2 done: travel-notes, commit a1b2c3d, 5/5 tests." It asks you only when the plan is silent on something that matters, when an action needs your own yes, or when one goal fails review 3 times. It finishes with one report and writes "Orchestrator: off". A commit counts as built, not shipped or adopted.

## Check it works

The proof cases are in `evaluations/tests.md` and the dated runs in `evaluations/runs.md`.

## When something looks wrong

| What you see | What it means | What to do |
|---|---|---|
| "Step N is ready. Say go to start it." | The app starts new sessions only in a turn you began | Say "go" |
| "Paused by the app at step N." | The app stopped waking Claude after many turns without you | Say "go" to continue |
| Workers run one at a time and return to the main chat | Session tools are missing, so it runs in subagents mode | Use the desktop app's Code tab for sessions mode |
| A worker asks you to approve something Claude already approved | Approvals are per session | Give your yes in that worker's own session |
| It asks the 2 setup questions again | The "Orchestrate setup" section is missing or was moved | Put the section back in your project's CLAUDE.md |

**Who to ask:** the repository's maintainer, through an issue on the repository.
