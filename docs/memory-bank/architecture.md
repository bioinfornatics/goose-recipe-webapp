# Architecture

## Repo layout

- recipes/: Goose recipe YAMLs (orchestrator + subrecipes)
- docs/memory-bank/: concise canonical docs + index (single source of truth)
- docs/memory-archive/: upstream docs snapshots + long-form notes

## Execution model (to be grounded in Research)

- Orchestrator recipe delegates work to role subagent recipes.
- Work follows RPI phases with explicit gates and WIP limits.
