# Claude Code: what decides a subagent's model and effort

Source: code.claude.com/docs/en/sub-agents and model-config, checked 2026-11-02.

## Model, first match wins
1. The Agent tool's `model` value (`haiku`, `sonnet`, `opus`, `fable`).
2. The agent file's `model` field (`inherit` means the main model).
3. `CLAUDE_CODE_SUBAGENT_MODEL`.
4. The main session's model.

- `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1` (v2.1.257+) forces one model on every subagent and ignores the choices above. If it is set, tell the person.
- Built-in Explore and Plan run on the main model (Explore uses `opus` when the main model is Fable). `CLAUDE_CODE_SUBAGENT_MODEL` alone does not change them: pass `model` on the call.

## Effort, first match wins
1. `CLAUDE_CODE_EFFORT_LEVEL`. If set, it overrides your per-call choice: tell the person.
2. The Agent tool's `effort` value (needs v2.1.292+).
3. The agent file's `effort` field.
4. `CLAUDE_CODE_SUBAGENT_EFFORT` (v2.1.316+), the default for subagents.

Default effort in Claude Code is `medium` on Opus, Sonnet and Haiku 5.5. The API's default for Sonnet 5.5 is `high`.

## Cache
Each model has its own cache. A subagent never reads the parent's cache. Changing effort keeps the cache on the 5.5 models and Fable 5.1 with an API key or subscription. On Bedrock, Google or a gateway, an effort change also drops it.
