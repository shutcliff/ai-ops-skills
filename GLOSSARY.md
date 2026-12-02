# Glossary

- **Skill:** a folder with a `SKILL.md` that teaches Claude one job.
- **User-invoked:** a skill only you start, by typing `/` and its name.
- **Model-invoked:** a skill Claude starts on its own when your request matches its description.
- **Bucket:** a folder under `skills/` that groups skills by job and maturity.
- **Promoted:** in `operations/` or `productivity/`, so the plugin ships it.
- **Promotion gate:** the checks an item passes before it is promoted (see `CLAUDE.md`).
- **Readiness audit:** the `agent-readiness-audit` skill's pass or fail check against the Agent Readiness Standard.
- **Proof case:** one real input paired with the result someone wrote down before running it. Kept in the skill's `evaluations/` folder. _Avoid:_ test, eval, recorded run.
- **Instructions-only skill:** a skill with no scripts whose own steps write nothing to a real system. Its proof is a dated pass for every proof case, not an automatic runner.
- **Run log:** the dated list of proof case runs and their results, in a skill's `evaluations/`.
- **Source:** the one place a skill is edited. For every skill here, this repo.
- **Copy:** a skill placed in another plugin from the source by a copy step. It does not name the source; the copy step records the version. _Avoid:_ fork, mirror.
- **Scrub check:** a search for employer, colleague and client names that must return nothing.
- **Leading words:** a short phrase repeated in a skill so the agent adopts the behaviour it names.
- **No-op:** text in a skill that changes nothing when deleted.
