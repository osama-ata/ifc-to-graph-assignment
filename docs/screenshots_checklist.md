# Screenshot Checklist for Submission

Capture these screenshots and include them in your final report package:

## A. Transformation Evidence

1. IFC import execution in terminal:
   - Command: .venv/Scripts/python.exe run_assignment.py
   - Include lines showing import stats and query export summary

2. Neo4j graph overview:
   - Show Project, Element, Structure, PropertySet, Material nodes

3. Label counts query output in Neo4j Browser:
   - MATCH (n) RETURN labels(n), count(*)

## B. Query Evidence

1. Query q03 result table visible in Neo4j Browser or CSV viewer
2. Query q04 result table visible in Neo4j Browser or CSV viewer
3. Query q06 aggregate table visible in CSV viewer
4. Query q07 duplicate groups visible in CSV viewer

## C. Export Evidence

1. docs/results folder in file explorer showing all CSV outputs
2. docs/results/manifest.md opened in editor

## D. Documentation Evidence

1. docs/assignment_solution.md opened in editor
2. docs/query_explanations.md opened in editor
3. docs/results_interpretation.md opened in editor

## Optional high-value evidence

1. One screenshot of src/cypher_queries folder showing q01..q08 files
2. One screenshot of run_assignment.py main workflow block
