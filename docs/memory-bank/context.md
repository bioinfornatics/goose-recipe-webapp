# Context

## Now

- Last updated: 2026-01-30T15:16:16+01:00
- Gate status: Plan Approved (G-P)
- Implementation is unblocked.

## Whats true (facts)

- Orchestrator: recipes/webapp-factory-orchestrator.yaml
- Subrecipes: recipes/subrecipes/*.yaml
- README content exists as a publish-ready draft: docs/memory-archive/README.draft.md
- Strict YAML parsing currently fails for:
  - recipes/subrecipes/webapp-role-cloud_engineer.yaml
  - recipes/subrecipes/webapp-role-qa.yaml

## Next (Implementation)

1) Fix the two YAML files so all subrecipes are strict-parser valid.
2) Publish repo-root README.md from the approved draft.
3) Run verification (YAML parse checks + pointer/link checks) and record results.
