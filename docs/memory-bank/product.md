# Product

## Primary users
- **Recipe authors / maintainers** who need a repeatable orchestrator → subagent workflow with clear documentation boundaries.
- **Developers** running Goose Desktop sessions to scaffold/iterate on a webapp.

## User journeys
1. **Discover the repo and learn how to run it**
   - User opens the Memory Bank map (`docs/memory-bank/map.md`) and jumps to the publish-ready README draft for the narrative overview.

2. **Run the orchestrator session**
   - User selects `recipes/webapp-factory-orchestrator.yaml` in Goose Desktop and starts a session.
   - Orchestrator uses the Memory Bank as the source of truth and coordinates work through RPI phases/gates.

3. **Delegate specialized work to subrecipes**
   - Orchestrator spawns role subagents from `recipes/subrecipes/*.yaml` (PM/Architect/FE/BE/QA/UX/DevOps) with explicit deliverables.
   - Subagents report back: paths touched, blockers, and suggested TODO updates.

4. **Publish README when approved**
   - Maintainer reviews `docs/memory-archive/README.draft.md`.
   - On approval, they copy/trim it into repo-root `README.md` and update the Memory Bank map to point to the published README (draft remains as history).

## What questions the Memory Bank index should answer
- “What is the correct entrypoint for understanding this repo?”
- “Which recipe do I run in Goose Desktop?”
- “What subrecipes exist and what does each do?”
- “What are the rules for what files can be changed in a session?”
- “Where is the current README content and what is the publication process?”

## Boundaries
In scope:
- Documentation describing recipes, workflow, and README publication rules.

Out of scope:
- Changing recipe YAML behavior or fixing parsing issues in this slice.
- Implementing any web application features.
