# Goose Recipe Webapp

This repository is a **recipe pack** for [Goose](https://github.com/block/goose): a top-level **orchestrator session recipe** plus a set of role-focused **subrecipes** for building/iterating on a small web app using an *orchestrator → subagents* workflow.

It also includes a repo-tracked **Memory Bank** (retrieval-first documentation) that sessions use as shared state across runs.

## Start here

1) Read the index: **`docs/memory-bank/map.md`** (what to open first, where things live).
2) In **Goose Desktop**, add this repo as a recipe source.
3) Start a session with: **`recipes/webapp-factory-orchestrator.yaml`**.
   - The orchestrator reads the Memory Bank and may spawn subagents from **`recipes/subrecipes/*.yaml`**.

## Repo structure

- **`recipes/`** — session recipe(s)
- **`recipes/subrecipes/`** — role/utility subrecipes (PM/Architect/FE/BE/QA/UX/DevOps, etc.)
- **`docs/memory-bank/`** — autoloaded, repo-tracked index + source of truth for sessions
- **`docs/memory-archive/`** — deeper, lazy-loaded references
- **`APP_CONTEXT.md`** — additional repo context consumed by recipes

## Orchestrator + subagents (high-level)

- The **orchestrator** is the single “driver” agent for a session: it reads the Memory Bank, breaks work into bounded tasks, spawns subagents, then integrates results back into repo artifacts.
- **Subagents** should stay within their assigned scope, touch only the files they’re responsible for, and report back with **paths changed**, **blockers**, and **TODO/status updates**.

## RPI phases & gates

Work is organized as: **Research → Plan → Implement**.

- **Research gate:** stories + acceptance criteria are testable
- **Plan gate:** no ambiguities that block engineering
- **Implementation verified gate:** delivered changes map back to acceptance criteria

## Contribution workflow

- Create feature branches (e.g., `feature/<short-name>`).
- Keep changes small, scoped, and reviewable.
- Prefer descriptive commit messages (docs vs. recipe vs. code changes).

## More docs

- Memory Bank index: **`docs/memory-bank/map.md`**
- Historical README source: **`docs/memory-archive/README.draft.md`**
- Upstream docs:
  - https://block.github.io/goose/docs/guides/recipes/session-recipes
  - https://block.github.io/goose/docs/guides/recipes/recipe-reference
  - https://block.github.io/goose/docs/guides/subagents
