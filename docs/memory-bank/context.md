# Context

Last updated: 2026-01-30 14:41:00

## Purpose (facts)
This repository defines a "webapp factory" workflow as Goose recipes. The orchestrator recipe (`recipes/webapp-factory-orchestrator.yaml`) coordinates specialized subagent recipes under `recipes/subrecipes/`.

## In-scope (facts)
- Maintaining the orchestrator + subrecipe YAMLs
- Maintaining the repo-tracked Memory Bank under `docs/memory-bank/` as a derived index of the recipes

## Out-of-scope (facts)
- Implementing any generated web application runtime

## Current state (facts)
- Orchestrator enforces an RPI workflow (research → plan → implement → iterate) with explicit gate tasks intended to be enforced via Beads dependencies.
- Orchestrator output scope is limited to Memory Bank docs: `docs/memory-bank/{brief,product,context,architecture,tech,map}.md` (optional `{board,tasks}.md`).

## Noted recipe formatting issues (facts)
- `recipes/subrecipes/webapp-role-cloud_engineer.yaml` and `recipes/subrecipes/webapp-role-qa.yaml` contain indentation that is not valid YAML for their current structure (they may fail strict YAML parsers).
