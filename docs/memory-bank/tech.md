# Tech

## Repo type (facts)
- Documentation + Goose recipe YAMLs (not an application runtime).

## Key paths
- Orchestrator: `recipes/webapp-factory-orchestrator.yaml`
- Subrecipes: `recipes/subrecipes/webapp-*.yaml`
- Memory Bank: `docs/memory-bank/`

## Useful commands
- List recipes: `find recipes -maxdepth 5 -type f`
- View orchestrator: `sed -n '1,220p' recipes/webapp-factory-orchestrator.yaml`
- View a subrecipe: `sed -n '1,220p' recipes/subrecipes/webapp-role-architect.yaml`
