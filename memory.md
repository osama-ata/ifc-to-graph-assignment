---
canonical: https://github.com/osama-ata/ifc-to-graph-assignment/blob/main/memory.md
---

# Repository Memory

## Purpose

This repo implements IFC to Neo4j transformation and assignment-grade data quality analysis for M7U4.

## Key Workflow

1. Start Neo4j container:
   - docker compose up -d
2. Run full assignment workflow:
   - .venv/Scripts/python.exe run_assignment.py
3. Outputs are generated in:
   - docs/results

## Important Paths

- Transformation code: src/element_filter.py, src/neo4j_store.py
- Query loader: src/query_loader.py
- Assignment queries: src/cypher_queries/q01...q08
- Quality rules config: config/quality_rules.json
- Assignment docs: docs/assignment_solution.md, docs/query_explanations.md, docs/results_interpretation.md

## Neo4j Notes

- Connection uses .env values (NEO4J_URI, NEO4J_USERNAME, NEO4J_PASSWORD).
- run_assignment.py defaults to clear_db=True when import is enabled.

## Caveats

- Duplicate detections in q07 are candidate issues and may include valid repeated type/reference values.
- q04 checks number-like keys from available structure properties; absence may reflect schema mapping choices.
