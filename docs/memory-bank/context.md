### /home/jmercier/codes/goose-recipe-webapp/docs/memory-bank/context.md
```markdown
1: # Context
2: 
3: ## Now
4: 
5: - Last updated: 2026-01-30T15:16:16+01:00
6: - Gate status: Plan Approved (G-P)
7: - Implementation is unblocked.
8: 
9: ## Whats true (facts)
10: 
11: - Orchestrator: recipes/webapp-factory-orchestrator.yaml
12: - Subrecipes: recipes/subrecipes/*.yaml
13: - README content exists as a publish-ready draft: docs/memory-archive/README.draft.md
14: - Strict YAML parsing currently fails for:
15:   - recipes/subrecipes/webapp-role-cloud_engineer.yaml
16:   - recipes/subrecipes/webapp-role-qa.yaml
17: 
18: ## Next (Implementation)
19: 
20: 1) Fix the two YAML files so all subrecipes are strict-parser valid.
21: 2) Publish repo-root README.md from the approved draft.
22: 3) Run verification (YAML parse checks + pointer/link checks) and record results.
```


## 2026-01-30 — YAML strict-parse fix
- Fixed indentation-only YAML issues in QA + Cloud Engineer subrecipes.
- Verified: PyYAML safe_load passes for all recipes/**/*.yaml.
