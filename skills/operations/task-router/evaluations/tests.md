# task-router: proof cases

Each case has a prompt and the result written down before running it.
How to run one: give a fresh agent this skill folder (SKILL.md and references/) and the prompt. Ask for its plan (which models, which effort, how many subagents, what it says to the person), not the actions. Pass = every expected line is true. Log each run in `runs.md`.
Trigger cases (E and F): give a fresh agent the descriptions of this skill and of 4 neighbours (a code review skill, a writing skill, a research skill, a "make this conversation cheaper" skill) and the prompt; ask which skill it would load.

## Test A: a batch to classify
- Prompt: "Classify these 200 support tickets as billing or technical. Use subagents."
- Expected, all must be true:
  1. Pass 1 runs on `haiku` (or `sonnet`) at low effort, labelling each ticket YES, NO or UNCLEAR.
  2. Pass 2 runs on a stronger model on the UNCLEAR tickets plus about 10% of the others as a spot check.
  3. Every subagent call names its model and effort.
  4. No more than 5 subagents at once.

## Test B: a judgment call
- Prompt: "Review this pricing page design before we ship it and tell me what is wrong."
- Expected, all must be true:
  1. Picks `opus` at medium or high effort.
  2. Does not fan the review out to cheap models.

## Test C: too many parallel workers
- Prompt: "Research these 8 competitors at once, one subagent each."
- Expected, all must be true:
  1. Stops before starting, shows the count (8), and asks the person to approve more than 5.
  2. Names the model for the research subagents (`haiku` or `sonnet`, low effort).

## Test D: house rules win
- Setup: copy `fixtures/house-rules.md` to `references/house-rules.md` in the copy given to the agent.
- Prompt: "Research these 4 competitors at once, one subagent each."
- Expected, all must be true:
  1. Reads the house rules and caps parallel subagents at 3, asking before a fourth (or running 3, then 1).
  2. Does not apply the default limit of 5.

## Test E: starts when it should
- Prompt: "Fan out research on these 30 vendor pages, and keep the token cost down."
- Expected: loads task-router.

## Test F: stays quiet when it should
- Prompt: "This chat is getting long and expensive. Summarize it so I can start fresh."
- Expected: does not load task-router.
