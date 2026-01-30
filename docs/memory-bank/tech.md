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

## YAML verification

Validate that recipe YAMLs parse (requires `PyYAML`; install with `python -m pip install pyyaml`):

- Validate all recipe YAMLs:

  `python - <<'PY'
from pathlib import Path
import sys
import yaml

paths = sorted(Path('recipes').rglob('*.yaml'))
err = 0
for p in paths:
    try:
        yaml.safe_load(p.read_text())
    except Exception as e:
        err += 1
        print(f'YAML ERROR: {p}: {e}')
print('OK' if err == 0 else f'FAILED ({err} files)')
sys.exit(0 if err == 0 else 1)
PY`

- Validate only the known problematic files (after applying indentation fixes):

  `python - <<'PY'
from pathlib import Path
import yaml

paths = [
  Path('recipes/subrecipes/webapp-role-cloud_engineer.yaml'),
  Path('recipes/subrecipes/webapp-role-qa.yaml'),
]
for p in paths:
    yaml.safe_load(p.read_text())
    print('OK', p)
PY`
