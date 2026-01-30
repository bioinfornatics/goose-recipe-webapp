# 2026-01-30 — YAML parse errors in subrecipes

Two subrecipe files currently fail strict YAML parsing due to indentation issues:

- `recipes/subrecipes/webapp-role-cloud_engineer.yaml`
- `recipes/subrecipes/webapp-role-qa.yaml`

Impact: any tooling that loads these subrecipes via a YAML parser will error or skip these recipes.

Planned fix: normalize indentation only (structure-preserving). See:
- `docs/memory-bank/architecture.md` → “Plan (YAML validity)”
- `docs/memory-bank/tech.md` → “YAML verification”
