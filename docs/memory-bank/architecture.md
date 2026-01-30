# Architecture (grounded in recipes)
Last updated: 2026-01-30T14:29:13+01:00
## Orchestrator
- File: `recipes/webapp-factory-orchestrator.yaml`
- Title: **Web App Factory Orchestrator**
## Orchestrator responsibilities (verbatim excerpts)
- delegate work to the correct subagent recipe at the right time
- track progress and unblock execution
- enforce RPI phases, gates, dependencies, and WIP limits
- decide explicitly when work should run in parallel (//) vs sequentially
- maintain a correct, minimal Memory Bank as the single source of truth
- You are NOT a role executor.
- You must not write PRD/architecture decisions, application code, QA content, UX deliverables, or cloud configs.
- If work belongs to a role, you MUST delegate via the appropriate recipe.
- implement product features yourself (code or specs)
- 2) plan — design change with phases + success criteria
- 3) implement — execute step-by-step with verification after each phase
- 4) iterate (optional) — delta research + surgical adjustment only if blockers/new facts arise
- Research blocks Plan
- Plan/Approval blocks Implement
- Phase: research | plan | implement | iterate
- Gate: Research Complete
- Gate: Plan Approved
- Gate: Implementation Checkpoint
- Gate: Verification Complete
- No phase may advance until its Gate task is unblocked and closed.
- Implementation tasks blocked by plan tasks via dependencies
- Memory Bank plan checkpoint updated
## Phase / gate model (verbatim excerpts)
- Research blocks Plan
- Plan/Approval blocks Implement
- Phase: research | plan | implement | iterate
- No phase may advance until its Gate task is unblocked and closed.
## Mandatory gates (verbatim excerpts)
- Gate: Research Complete
- Gate: Plan Approved
- Gate: Implementation Checkpoint
- Gate: Verification Complete
## Subagents (subrecipes)
Files: `recipes/subrecipes/webapp-*.yaml`
- **webapp-app-creation.yaml** (`recipes/subrecipes/webapp-app-creation.yaml`)
- **webapp-memory_banker.yaml** (`recipes/subrecipes/webapp-memory_banker.yaml`)
- **webapp-role-architect.yaml** (`recipes/subrecipes/webapp-role-architect.yaml`)
- **webapp-role-backend.yaml** (`recipes/subrecipes/webapp-role-backend.yaml`)
- **webapp-role-cloud_engineer.yaml** (`recipes/subrecipes/webapp-role-cloud_engineer.yaml`)
- **webapp-role-frontend.yaml** (`recipes/subrecipes/webapp-role-frontend.yaml`)
- **webapp-role-pm.yaml** (`recipes/subrecipes/webapp-role-pm.yaml`)
- **webapp-role-qa.yaml** (`recipes/subrecipes/webapp-role-qa.yaml`)
- **webapp-role-ux.yaml** (`recipes/subrecipes/webapp-role-ux.yaml`)
## Notes
The following subrecipe YAML(s) fail strict YAML parsing with PyYAML:
- `recipes/subrecipes/webapp-role-cloud_engineer.yaml`: while parsing a block mapping
  in "recipes/subrecipes/webapp-role-cloud_engineer.yaml", line 1, column 1
expected <block end>, but found '-'
  in "recipes/subrecipes/webapp-role-cloud_engineer.yaml", line 18, column 1
- `recipes/subrecipes/webapp-role-qa.yaml`: while parsing a block collection
  in "recipes/subrecipes/webapp-role-qa.yaml", line 6, column 3
expected <block end>, but found '<block sequence start>'
  in "recipes/subrecipes/webapp-role-qa.yaml", line 25, column 4
