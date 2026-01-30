# Architecture (grounded in recipes)

Last updated: 2026-01-30 14:41:00

## Orchestrator (facts)
- File: `recipes/webapp-factory-orchestrator.yaml`
- Title: "Web App Factory Orchestrator"
- Description (scope): "Scope: Memory Bank deliverables only"; output limited to `docs/memory-bank/{brief,product,context,architecture,tech,map}.md` (optional `{board,tasks}.md`).

### Orchestrator responsibilities (facts; from instructions)
- Delegate work to the correct subagent recipe at the right time
- Track progress and unblock execution
- Enforce RPI phases, gates, dependencies, and WIP limits
- Decide explicitly when work should run in parallel (//) vs sequentially
- Maintain a correct, minimal Memory Bank as the single source of truth
- Non-goals include: not implementing product features/specs/code; not inventing requirements; not bypassing gates/dependencies

### Phase / gate model (facts; from instructions)
- Canonical workflow: research → plan → implement → iterate (optional)
- Dependencies: Research blocks Plan; Plan/Approval blocks Implement; Verification blocks Close
- Gates are modeled as explicit Beads tasks: "Gate: Research Complete", "Gate: Plan Approved", "Gate: Implementation Checkpoint", "Gate: Verification Complete"
- WIP limit: max 2 "in_progress" tasks per owner recipe

### How orchestrator references subrecipes (facts)
The orchestrator declares these sub_recipes (name → path):
- Memory Banker → `./subrecipes/webapp-memory_banker.yaml`
- WebApp creator → `./subrecipes/webapp-app-creation.yaml`
- PM → `./subrecipes/webapp-role-pm.yaml`
- Architect → `./subrecipes/webapp-role-architect.yaml`
- Frontend → `./subrecipes/webapp-role-frontend.yaml`
- Backend → `./subrecipes/webapp-role-backend.yaml`
- QA → `./subrecipes/webapp-role-qa.yaml`
- UX → `./subrecipes/webapp-role-ux.yaml`
- Cloud Engineer → `./subrecipes/webapp-role-cloud_engineer.yaml`

## Plan (YAML validity)

Two subrecipe files currently fail strict YAML parsing due to indentation errors, which breaks any tooling that loads them:

- `recipes/subrecipes/webapp-role-cloud_engineer.yaml`
- `recipes/subrecipes/webapp-role-qa.yaml`

Minimal fix strategy (structure-preserving):

1) **Normalize indentation** so list items and child keys are nested correctly (no key/field changes).
   - Cloud Engineer: make `parameters:` a proper list of parameter objects; ensure multi-line `default: |` blocks are indented under `default`.
   - QA: align all items under `extensions:` to the same indentation level; ensure `available_tools` is an indented YAML list under its parent key.
2) **Verify YAML validity** for all recipe YAMLs (commands in `docs/memory-bank/tech.md`).
3) After YAML is valid, re-run any recipe indexing / Memory Bank generation that parses these files.

## Subrecipes index (facts)
- **webapp-app-creation.yaml** — "App — Repo Creation & Bootstrap (Polyglot)".
  - Purpose: capture/normalize app context and bootstrap a new application repository; initializes Memory Bank via Memory Banker.
  - Inputs (parameters): app_name (required), app_one_liner (required), mvp_features (required), target_users (optional), constraints (optional), repo_root (optional), bootstrap_strategy (optional), boilerplate_source (optional), language/toolchain selections (optional).
  - Outputs (as stated): writes `APP_CONTEXT.md`; bootstraps repo; writes README/STATUS; may initialize/update Memory Bank.

- **webapp-memory_banker.yaml** — "Webapp Memory Banker (Repo-tracked Memory Bank)".
  - Purpose: create/update only `docs/memory-bank/{brief,product,context,architecture,tech,map}.md` (optional `{board,tasks}.md`) and maintain archive pointers in `docs/memory-archive/`.
  - Inputs (parameters): repo_root, memory_bank_dir, archive_dir, update_mode, enforce_size_checks, board/workflows toggles and filenames, size_limits.
  - Outputs (as stated): updates Memory Bank files; replaces `context.md` (not append); updates `map.md`; maintains `board.md`/`tasks.md` when enabled.

- **webapp-role-pm.yaml** — "PM — PRD & Acceptance Criteria".
  - Purpose: produce `PRD.md` with measurable acceptance criteria.
  - Outputs (Output Contract): `PRD.md` content; ends with "PM Sign-off: READY".

- **webapp-role-architect.yaml** — "Architect — Contracts-first Architecture".
  - Purpose: produce contracts-first specs so FE/BE/QA can work in parallel.
  - Outputs (Output Contract): `ARCHITECTURE.md` content; ends with "Architect Sign-off: READY".

- **webapp-role-frontend.yaml** — "Frontend — Contracts-first UI Implementation".
  - Purpose: consume API contracts to build a Next.js UI (mocks first → integration).
  - Outputs (Output Contract): `UI_SPEC.md` and `FE_NOTES.md`; ends with "Frontend Sign-off: READY".

- **webapp-role-backend.yaml** — "Backend — Contracts-first API + Prisma".
  - Purpose: implement Next.js APIs + Prisma schema/migrations against ARCHITECTURE.md contracts.
  - Outputs (Output Contract): `BE_NOTES.md` and `SECURITY_NOTES.md`; ends with "Backend Sign-off: READY".

- **webapp-role-qa.yaml** — "QA — Contracts-first Test Plan + Verification".
  - Purpose: produce a contracts-first test plan; start from PRD acceptance criteria and API contracts.
  - Outputs (Output Contract): `QA_NOTES.md` (and optional `TEST_MATRIX.md`); ends with "QA Sign-off: READY".
  - Note (facts): the file currently has inconsistent indentation inside `extensions:` (may fail strict YAML parsing).

- **webapp-role-ux.yaml** — "UX — Executable UX Spec (Flows + IA + Copy + A11y)".
  - Purpose: produce engineering/QA-executable UX specification from repo artifacts / Memory Bank.
  - Inputs (parameters): figma_context (optional), regulated_context (optional), deliverables_mode (optional).
  - Outputs (Output Contract): `UX_SPEC.md`, `USER_FLOWS.md`, `IA.md`, `COPY_DECK.md`, `A11Y_NOTES.md`; ends with "UX Sign-off: READY".

- **webapp-role-cloud_engineer.yaml** — "Cloud Engineer / DevOps — Azure + GCP (Terraform/OpenTofu + Terragrunt + CI/CD + Compliance)".
  - Purpose: audit infra, design IaC + CI/CD with security scanning under SOC2/GAMP/GxP expectations.
  - Inputs (parameters): engagement_mode, target_clouds, repo_context, current_infra_context, compliance_scope, constraints.
  - Outputs (Output Contract): IAAC_PLAN.md, PIPELINES_PLAN.md, COMPLIANCE_NOTES.md, SECURITY_NOTES.md; ends with "DevOps Sign-off: READY".
  - Note (facts): the `parameters:` section indentation is inconsistent (may fail strict YAML parsing).

# Architecture (grounded in recipes)

Last updated: 2026-01-30 14:41:00

## Orchestrator (facts)
- File: `recipes/webapp-factory-orchestrator.yaml`
- Title: "Web App Factory Orchestrator"
- Description (scope): "Scope: Memory Bank deliverables only"; output limited to `docs/memory-bank/{brief,product,context,architecture,tech,map}.md` (optional `{board,tasks}.md`).

### Orchestrator responsibilities (facts; from instructions)
- Delegate work to the correct subagent recipe at the right time
- Track progress and unblock execution
- Enforce RPI phases, gates, dependencies, and WIP limits
- Decide explicitly when work should run in parallel (//) vs sequentially
- Maintain a correct, minimal Memory Bank as the single source of truth
- Non-goals include: not implementing product features/specs/code; not inventing requirements; not bypassing gates/dependencies

### Phase / gate model (facts; from instructions)
- Canonical workflow: research → plan → implement → iterate (optional)
- Dependencies: Research blocks Plan; Plan/Approval blocks Implement; Verification blocks Close
- Gates are modeled as explicit Beads tasks: "Gate: Research Complete", "Gate: Plan Approved", "Gate: Implementation Checkpoint", "Gate: Verification Complete"
- WIP limit: max 2 "in_progress" tasks per owner recipe

### How orchestrator references subrecipes (facts)
The orchestrator declares these sub_recipes (name → path):
- Memory Banker → `./subrecipes/webapp-memory_banker.yaml`
- WebApp creator → `./subrecipes/webapp-app-creation.yaml`
- PM → `./subrecipes/webapp-role-pm.yaml`
- Architect → `./subrecipes/webapp-role-architect.yaml`
- Frontend → `./subrecipes/webapp-role-frontend.yaml`
- Backend → `./subrecipes/webapp-role-backend.yaml`
- QA → `./subrecipes/webapp-role-qa.yaml`
- UX → `./subrecipes/webapp-role-ux.yaml`
- Cloud Engineer → `./subrecipes/webapp-role-cloud_engineer.yaml`

## Subrecipes index (facts)
- **webapp-app-creation.yaml** — "App — Repo Creation & Bootstrap (Polyglot)".
  - Purpose: capture/normalize app context and bootstrap a new application repository; initializes Memory Bank via Memory Banker.
  - Inputs (parameters): app_name (required), app_one_liner (required), mvp_features (required), target_users (optional), constraints (optional), repo_root (optional), bootstrap_strategy (optional), boilerplate_source (optional), language/toolchain selections (optional).
  - Outputs (as stated): writes `APP_CONTEXT.md`; bootstraps repo; writes README/STATUS; may initialize/update Memory Bank.

- **webapp-memory_banker.yaml** — "Webapp Memory Banker (Repo-tracked Memory Bank)".
  - Purpose: create/update only `docs/memory-bank/{brief,product,context,architecture,tech,map}.md` (optional `{board,tasks}.md`) and maintain archive pointers in `docs/memory-archive/`.
  - Inputs (parameters): repo_root, memory_bank_dir, archive_dir, update_mode, enforce_size_checks, board/workflows toggles and filenames, size_limits.
  - Outputs (as stated): updates Memory Bank files; replaces `context.md` (not append); updates `map.md`; maintains `board.md`/`tasks.md` when enabled.

- **webapp-role-pm.yaml** — "PM — PRD & Acceptance Criteria".
  - Purpose: produce `PRD.md` with measurable acceptance criteria.
  - Outputs (Output Contract): `PRD.md` content; ends with "PM Sign-off: READY".

- **webapp-role-architect.yaml** — "Architect — Contracts-first Architecture".
  - Purpose: produce contracts-first specs so FE/BE/QA can work in parallel.
  - Outputs (Output Contract): `ARCHITECTURE.md` content; ends with "Architect Sign-off: READY".

- **webapp-role-frontend.yaml** — "Frontend — Contracts-first UI Implementation".
  - Purpose: consume API contracts to build a Next.js UI (mocks first → integration).
  - Outputs (Output Contract): `UI_SPEC.md` and `FE_NOTES.md`; ends with "Frontend Sign-off: READY".

- **webapp-role-backend.yaml** — "Backend — Contracts-first API + Prisma".
  - Purpose: implement Next.js APIs + Prisma schema/migrations against ARCHITECTURE.md contracts.
  - Outputs (Output Contract): `BE_NOTES.md` and `SECURITY_NOTES.md`; ends with "Backend Sign-off: READY".

- **webapp-role-qa.yaml** — "QA — Contracts-first Test Plan + Verification".
  - Purpose: produce a contracts-first test plan; start from PRD acceptance criteria and API contracts.
  - Outputs (Output Contract): `QA_NOTES.md` (and optional `TEST_MATRIX.md`); ends with "QA Sign-off: READY".
  - Note (facts): the file currently has inconsistent indentation inside `extensions:` (may fail strict YAML parsing).

- **webapp-role-ux.yaml** — "UX — Executable UX Spec (Flows + IA + Copy + A11y)".
  - Purpose: produce engineering/QA-executable UX specification from repo artifacts / Memory Bank.
  - Inputs (parameters): figma_context (optional), regulated_context (optional), deliverables_mode (optional).
  - Outputs (Output Contract): `UX_SPEC.md`, `USER_FLOWS.md`, `IA.md`, `COPY_DECK.md`, `A11Y_NOTES.md`; ends with "UX Sign-off: READY".

- **webapp-role-cloud_engineer.yaml** — "Cloud Engineer / DevOps — Azure + GCP (Terraform/OpenTofu + Terragrunt + CI/CD + Compliance)".
  - Purpose: audit infra, design IaC + CI/CD with security scanning under SOC2/GAMP/GxP expectations.
  - Inputs (parameters): engagement_mode, target_clouds, repo_context, current_infra_context, compliance_scope, constraints.
  - Outputs (Output Contract): IAAC_PLAN.md, PIPELINES_PLAN.md, COMPLIANCE_NOTES.md, SECURITY_NOTES.md; ends with "DevOps Sign-off: READY".
  - Note (facts): the `parameters:` section indentation is inconsistent (may fail strict YAML parsing).
