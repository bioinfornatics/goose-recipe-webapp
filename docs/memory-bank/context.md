# Context

Last updated: 2026-01-30T14:27:22+01:00

## Purpose
This repository defines a “webapp factory” workflow as Goose recipes. The orchestrator recipe (`recipes/webapp-factory-orchestrator.yaml`) coordinates specialized subagent recipes under `recipes/subrecipes/`.

## In-scope
- Maintaining recipe YAMLs (orchestrator + subrecipes)
- Maintaining this Memory Bank as a derived index of those recipes

## Out-of-scope
- Implementing the generated web application runtime itself
