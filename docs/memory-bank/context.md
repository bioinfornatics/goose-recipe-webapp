# Context

Last updated: 2026-01-30 15:11:00

## Current focus (plan)
Plan README publication and acceptance criteria while keeping the Memory Bank as the retrieval-first index.

## What is true now
- Memory Bank core files exist: `docs/memory-bank/{brief,product,context,architecture,tech,map}.md`.
- A README draft exists at `docs/memory-archive/README.draft.md` and is intended to be promoted to repo-root `README.md` only after explicit approval.
- `docs/memory-bank/map.md` must be the entrypoint and must link to the README draft and key recipes.
- `docs/memory-bank/tasks.md` is not present in this repo currently; this slice does **not** create it (deliverable restriction).

## Plan (phases, status, acceptance checks)
- **Research (done)**
  - Reviewed Memory Bank docs + README draft + orchestrator/subrecipe inventory.
  - Acceptance check: all referenced paths exist and are readable.

- **Plan (done / this change)**
  - Update Memory Bank (brief/product/context/map) to encode: publication rule, user journeys, and index questions.
  - Update README draft to be publish-ready and accurate against recipe YAML headers.
  - Acceptance checks:
    - README draft includes a publication checklist + accurate recipe inventory
    - map.md links to README draft + orchestrator + subrecipes
    - no repo-root README changes

- **Implement (remaining; requires approval)**
  - Copy/trim `docs/memory-archive/README.draft.md` → repo-root `README.md` (only after explicit approval).
  - Update map.md pointer to highlight the published README and keep draft as historical reference.
  - Acceptance checks:
    - root README exists and matches approved draft
    - Memory Bank map points to the published README

## Next steps
1) Fix strict YAML parsing issues (indentation only) in:
   - `recipes/subrecipes/webapp-role-cloud_engineer.yaml`
   - `recipes/subrecipes/webapp-role-qa.yaml`
   Then run the YAML verification commands in `docs/memory-bank/tech.md`.
2) Decide whether to promote the README draft into repo-root `README.md` now or keep iterating on the draft.
3) Decide whether to add `docs/memory-bank/tasks.md`/`board.md` as a lightweight gate tracker (allowed by orchestrator, but not part of this slice).
