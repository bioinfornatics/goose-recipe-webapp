# Product

## Primary users
- **Recipe authors / maintainers** who want a repeatable orchestrator + subagent workflow.
- **Developers** running Goose Desktop sessions to scaffold/iterate on a webapp.

## User journeys
1. **Run the orchestrator session**
   - User opens Goose Desktop, selects `recipes/webapp-factory-orchestrator.yaml`, and starts a session.
   - Orchestrator reads the memory bank, clarifies the goal, and proceeds through RPI.

2. **Delegate specialized work to subrecipes**
   - Orchestrator spawns subagents for bounded tasks (PM/FE/BE/QA) using `recipes/subrecipes/*.yaml`.
   - Subagents return structured updates (paths touched, blockers, TODO deltas).

3. **Evolve documentation without destabilizing the repo**
   - User edits the draft README in `docs/memory-archive/README.draft.md`.
   - Root `README.md` remains unchanged until the draft is reviewed/approved.

## Boundaries
In scope:
- Documentation describing recipes, workflow, and contribution norms.

Out of scope:
- Implementing the actual web application features.
- Changing orchestrator logic or adding new subagents.
