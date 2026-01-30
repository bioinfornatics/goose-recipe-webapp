# Context

Last updated: 2026-01-30 14:56:00

## Next steps

1) Fix YAML parse errors by correcting indentation (no semantic changes) in:
   - `recipes/subrecipes/webapp-role-cloud_engineer.yaml` (`parameters:` list + `default: |` blocks)
   - `recipes/subrecipes/webapp-role-qa.yaml` (`extensions:` list indentation + `available_tools` list nesting)
2) Verify YAML validity for all recipes (see `docs/memory-bank/tech.md`).
3) Once YAML is valid, regenerate/re-index Memory Bank content that depends on loading these subrecipes.
