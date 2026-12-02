# operations

Running operations with AI.

## User-invoked

- [orchestrate](./orchestrate/SKILL.md): runs a whole written plan through workers and a separate reviewer, until every Done-when item has evidence. Guide: [README](./orchestrate/README.md)

## Model-invoked

- [agent-readiness-audit](./agent-readiness-audit/SKILL.md): a pass or fail report on whether an agent, skill or plugin is ready for someone other than its builder. Guide: [README](./agent-readiness-audit/README.md)
- [agent-readiness-fix](./agent-readiness-fix/SKILL.md): applies an audit's fix plan, structure directly and each behaviour change after your yes, then tests it. Guide: [README](./agent-readiness-fix/README.md)
- [task-router](./task-router/SKILL.md): picks the model and effort for each helper Claude starts, so cheap work runs on cheap models and judgment gets the strong one. Guide: [README](./task-router/README.md)
