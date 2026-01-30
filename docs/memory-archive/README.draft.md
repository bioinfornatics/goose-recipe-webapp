# Goose Recipe Webapp — README (Draft)

## Purpose
This repository contains **Goose session recipes** and **subrecipes** for generating and iterating on a small web application using the **orchestrator → subagents** pattern.

It provides:
- A reusable orchestration recipe (`recipes/webapp-factory-orchestrator.yaml`) that drives end-to-end work.
- A library of focused subrecipes (`recipes/subrecipes/*.yaml`) that the orchestrator can delegate to by phase and role.
- A lightweight, repo-tracked **Memory Bank** (`docs/memory-bank/`) that acts as the retrieval-first index and shared source of truth between sessions.

## Quickstart (high-level)
1. Open **Goose Desktop** → **Recipes** and add this repo as a recipe source (mechanism varies by version).
2. Select **`recipes/webapp-factory-orchestrator.yaml`** and start a session.
3. The orchestrator will read the Memory Bank and may spawn subagents from `recipes/subrecipes/*.yaml`.

## Repo layout
- `recipes/` — session recipe(s)
- `recipes/subrecipes/` — role-focused and utility subrecipes
- `docs/memory-bank/` — autoloaded, **index + source of truth** for sessions
- `docs/memory-archive/` — deeper, lazy-loaded references (including this draft)

## Session recipes vs. subrecipes
- **Session recipe**: the top-level recipe you select/run in Goose Desktop. It sets objective, constraints, and coordination rules.
  - In this repo: **`recipes/webapp-factory-orchestrator.yaml`**.
- **Subrecipe**: a specialized recipe invoked by the orchestrator for a specific role (PM/FE/BE/QA/UX/DevOps) or a specific kind of work (e.g., Memory Bank updates).
  - In this repo: `recipes/subrecipes/*.yaml`.

## How the orchestrator delegates to subagents
The orchestrator establishes a single “driver” agent that:
1. Reads the current **Memory Bank** state (brief/product/context/map).
2. Splits work into bounded tasks aligned to RPI phases.
3. Spawns **subagents** with tight scope and explicit deliverables.
4. Integrates results back into repo artifacts (and updates the Memory Bank).

Subagents should:
- Operate independently within assigned scope.
- Report results in a structured way (paths touched, blockers, TODO deltas).
- Avoid modifying out-of-scope files.

## RPI workflow expectations (phases & gates)
This repo follows a simplified **RPI** loop: **Research → Plan → Implement** (optional Iterate).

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
- The repo includes acceptance criteria per MVP feature (typically in a PRD)

## Contribution workflow
- Use dedicated feature branches (e.g., `feature/<short-name>`).
- Keep changes scoped to the subagent’s assignment.
- Prefer small commits with descriptive messages.

## README publication policy (draft → root)
This file is the **canonical README content** until explicitly approved to promote to repo-root `README.md`.

Publication checklist:
- [ ] Draft is accurate against current recipe YAML headers (titles/descriptions/paths)
- [ ] Draft includes Quickstart, workflow, and boundaries
- [ ] Maintainer approval recorded (issue/PR comment is fine)
- [ ] Copy/trim into repo-root `README.md`
- [ ] Update `docs/memory-bank/map.md` to highlight the published README
- [ ] Keep this draft as historical reference (do not delete)

## Upstream docs
- https://block.github.io/goose/docs/guides/recipes/session-recipes
- https://block.github.io/goose/docs/guides/recipes/recipe-reference
- https://block.github.io/goose/docs/guides/subagents
- https://github.com/block/goose

## Appendix: local recipe inventory (from repo)

### Orchestrator
- **`recipes/webapp-factory-orchestrator.yaml`** — *Web App Factory Orchestrator*
  - Coordinates role recipes using repo artifacts (e.g., `APP_CONTEXT.md`) and the Memory Bank as the source of truth.
  - Output scope: Memory Bank deliverables only (`docs/memory-bank/{brief,product,context,architecture,tech,map}.md`, optional `{board,tasks}.md`).

### Subrecipes
- **`recipes/subrecipes/webapp-app-creation.yaml`** — *App — Repo Creation & Bootstrap (Polyglot)*
  - Captures/normalizes product context and bootstraps a new application repository; initializes the Memory Bank via the Memory Banker subrecipe.

- **`recipes/subrecipes/webapp-memory_banker.yaml`** — *Webapp Memory Banker (Repo-tracked Memory Bank)*
  - Creates/updates only Memory Bank docs and maintains deep references in `docs/memory-archive/`.

- **`recipes/subrecipes/webapp-role-pm.yaml`** — *PM — PRD & Acceptance Criteria*
  - Produces `PRD.md` with measurable acceptance criteria.

- **`recipes/subrecipes/webapp-role-architect.yaml`** — *Architect — Contracts-first Architecture*
  - Produces `ARCHITECTURE.md` with contracts-first API specs to unblock FE/BE/QA.

- **`recipes/subrecipes/webapp-role-frontend.yaml`** — *Frontend — Contracts-first UI Implementation*
  - Builds a Next.js UI from contracts (mocks first → integration); produces `UI_SPEC.md` and notes.

- **`recipes/subrecipes/webapp-role-backend.yaml`** — *Backend — Contracts-first API + Prisma*
  - Implements Next.js APIs + Prisma schema/migrations against `ARCHITECTURE.md`; produces `BE_NOTES.md` and `SECURITY_NOTES.md`.

- **`recipes/subrecipes/webapp-role-qa.yaml`** — *QA — Contracts-first Test Plan + Verification*
  - Produces `QA_NOTES.md` and a contracts-first test plan based on PRD + API contracts.

- **`recipes/subrecipes/webapp-role-ux.yaml`** — *UX — Executable UX Spec (Flows + IA + Copy + A11y)*
  - Produces engineering/QA-executable UX artifacts (flows, IA, copy, a11y) from repo artifacts and Memory Bank.

- **`recipes/subrecipes/webapp-role-cloud_engineer.yaml`** — *Cloud Engineer / DevOps — Azure + GCP (Terraform/OpenTofu + Terragrunt + CI/CD + Compliance)*
  - Audits infra and produces IaC + CI/CD + compliance/security plans under SOC2/GAMP/GxP expectations.
