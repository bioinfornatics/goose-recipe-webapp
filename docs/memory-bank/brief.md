# Brief

## Goal
Plan and document a publish-ready repository README **without changing repo-root README.md yet**, while keeping **docs/memory-bank/** as the retrieval-first index for all ongoing work.

## Constraints
- **Memory Bank is the index**: the authoritative entrypoint is `docs/memory-bank/map.md` and it must link to deeper docs (including archive docs) rather than duplicating them.
- **README publication rule**: the canonical README content lives at `docs/memory-archive/README.draft.md` until explicitly approved to promote to repo-root `README.md`.
- **Deliverables are restricted** to the files listed in this task (no recipe YAML changes; no app code).

## Success criteria (verifiable)
- `docs/memory-archive/README.draft.md` is publish-ready and includes:
  - repo purpose
  - how to run the orchestrator session recipe in Goose Desktop (high-level)
  - what “session recipe” vs “subrecipe” means
  - how orchestrator → subagents delegation works
  - RPI phases + gates + expected outputs
  - contribution workflow
  - links to upstream Goose documentation
  - a recipe inventory with each recipe’s title + short description
  - a **README publication checklist** (draft → root README)
- Memory Bank files updated (only):
  - `docs/memory-bank/brief.md`
  - `docs/memory-bank/product.md`
  - `docs/memory-bank/context.md`
  - `docs/memory-bank/map.md`
- `docs/memory-bank/map.md` links to:
  - `docs/memory-archive/README.draft.md`
  - `recipes/webapp-factory-orchestrator.yaml`
  - `recipes/subrecipes/*.yaml`
- No changes to repo-root `README.md`.
