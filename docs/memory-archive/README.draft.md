# Goose Recipe Webapp — README (Draft)

## Purpose
This repository contains **Goose session recipes** and **subrecipes** for generating and iterating on a small web application using the **orchestrator → subagents** pattern.

The main goal is to provide:
- A reusable orchestration recipe (`recipes/webapp-factory-orchestrator.yaml`) that drives end-to-end work.
- A library of focused subrecipes (`recipes/subrecipes/*.yaml`) that the orchestrator can delegate to based on the current phase and task.
- A lightweight “memory bank” documentation structure (`docs/memory-bank/`) that supports the RPI workflow and helps keep sessions consistent.

## What’s in this repo
### Session recipes vs. subrecipes
- **Session recipe**: The top-level recipe you select/run in Goose Desktop. It sets the objective, operating constraints, and how work is broken down.
  - In this repo: **`recipes/webapp-factory-orchestrator.yaml`**.
- **Subrecipe**: A specialized recipe invoked by the orchestrator for a specific role (e.g., PM, FE, BE, QA) or a specific kind of work.
  - In this repo: `recipes/subrecipes/webapp-app-creation.yaml`, `recipes/subrecipes/webapp-memory_banker.yaml`, `recipes/subrecipes/webapp-role-architect.yaml`, `recipes/subrecipes/webapp-role-backend.yaml`, `recipes/subrecipes/webapp-role-cloud_engineer.yaml`, `recipes/subrecipes/webapp-role-frontend.yaml`, `recipes/subrecipes/webapp-role-pm.yaml`, `recipes/subrecipes/webapp-role-qa.yaml`, `recipes/subrecipes/webapp-role-ux.yaml`.

### How the orchestrator delegates to subagents
The orchestrator recipe establishes a single “driver” agent that:
1. Reads the current **memory bank** state (brief/product/context/map).
2. Splits work into bounded tasks (often aligned to RPI phases).
3. Spawns **subagents** with tight scope and explicit deliverables.
4. Integrates results back into the shared repo artifacts.

Subagents should:
- Operate independently within their assigned scope.
- Report results in a structured way (paths touched, blockers, TODO deltas).
- Avoid modifying out-of-scope files.

## Running in Goose Desktop (high-level)
1. Open Goose Desktop → **Recipes**.
2. Add this repository as a recipe source (exact mechanism varies by Goose Desktop version).
3. Choose **`webapp-factory-orchestrator.yaml`**.
4. Start a session. The orchestrator will guide the workflow and may spawn subagents for specialized tasks.

## RPI workflow expectations (phases & gates)
This repo follows a simplified **RPI** (Research → Plan → Implement) loop.

### Research
Expected outputs:
- Clarified scope and non-goals
- User stories and testable acceptance criteria
- Risks/assumptions

Gate: **Research complete**
- Stories + acceptance criteria are sufficiently testable

### Plan
Expected outputs:
- A concrete doc structure (PRD outline / implementation plan) that engineers can execute

Gate: **Plan approved**
- No ambiguities that block engineering

### Implement
Expected outputs:
- Changes committed in small, reviewable chunks
- Each MVP feature maps to acceptance criteria

Gate: **Implementation verified**
- The repo includes acceptance criteria per MVP feature (typically in `docs/memory-bank/brief.md` or a PRD)

## Contribution workflow
- Use **dedicated feature branches** for each unit of work (example: `feature/<short-name>`).
- Keep changes scoped to the subagent’s assignment.
- Prefer small commits with descriptive messages.
- Avoid editing repo-root `README.md` unless explicitly instructed; use `docs/memory-archive/README.draft.md` for evolving documentation.

## Upstream docs
- [Goose docs – Session recipes](https://block.github.io/goose/docs/guides/recipes/session-recipes)
- [Goose docs – Recipe reference](https://block.github.io/goose/docs/guides/recipes/recipe-reference)
- [Goose docs – Subagents](https://block.github.io/goose/docs/guides/subagents)
- [Goose (Block) – GitHub](https://github.com/block/goose)

## Appendix: local recipe inventory
### Orchestrator
- Path: `recipes/webapp-factory-orchestrator.yaml`
- Detected description: (not found)

### Subrecipes
- **recipes/subrecipes/webapp-app-creation.yaml**
  - (no description found)
- **recipes/subrecipes/webapp-memory_banker.yaml**
  - (no description found)
- **recipes/subrecipes/webapp-role-architect.yaml**
  - (no description found)
- **recipes/subrecipes/webapp-role-backend.yaml**
  - (no description found)
- **recipes/subrecipes/webapp-role-cloud_engineer.yaml**
  - (no description found)
- **recipes/subrecipes/webapp-role-frontend.yaml**
  - (no description found)
- **recipes/subrecipes/webapp-role-pm.yaml**
  - (no description found)
- **recipes/subrecipes/webapp-role-qa.yaml**
  - (no description found)
- **recipes/subrecipes/webapp-role-ux.yaml**
  - (no description found)
