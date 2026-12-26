# SPRINT 7: Knowledge Graph Intelligence & Safe Query Execution
## Complete Step-by-Step Execution Guide

| Field | Details |
|---|---|
| **Sprint** | Sprint 7 |
| **Total Story Points** | **23 points** (5 + 8 + 5 + 5) |
| **Stories Included** | `STORY-023`, `STORY-024`, `STORY-025`, `STORY-026` |
| **Sprint Goal** | Make the chatbot answer graph-wide, entity, relationship, conflict, and provenance questions using actual Neo4j data. |
| **Estimated Time** | ~20–28 focused engineering hours. |
| **Prerequisite** | Sprint 6 Exit Gate passes. |
| **Master Spec Ref** | Existing `prd.md`, `autonomoustechspec.md`, `src/graphrag/retriever.py`, `src/analyst/ast_validator.py`, and current Neo4j schema. |
| **Story Documents** | `story-023.md` through `story-026.md` |

---

## Section 0 — Pre-Flight Checks

```bash
git status --short
PYTHONPATH=. ./venv/bin/pytest -q
```

Record the current commit and test count. Inspect the actual Neo4j labels and relationship types from the existing schema/spec before writing queries.

**Schema rule:** No new labels or relationship types are introduced in this sprint. Every query must use the existing schema.

## STORY-023 — Deterministic Graph Analytics Tools

**Points: 5 | Priority: P0**

See `story-023.md`.

Build predefined read-only graph tools for:

- Node and relationship counts.
- Counts by existing node label.
- Source/feed distribution where the existing graph records support it.
- Active/resolved conflict counts.
- Malware/infrastructure rankings only where the schema supports the relationship semantics.

Do not sum per-label counts and call that a unique-node count when nodes can carry multiple labels.

### Gate

```bash
PYTHONPATH=. ./venv/bin/pytest tests/test_graph_analytics.py -q
PYTHONPATH=. ./venv/bin/pytest -q
```

## STORY-024 — Entity Search & Multi-Hop Graph Exploration

**Points: 8 | Priority: P0**

See `story-024.md`.

Extend `GraphRAGRetriever` through additive methods or a separate service adapter. Preserve current `retrieve()`, `neighborhood()`, `list_conflicts()`, and `provenance()` behavior.

Support bounded traversal, relationship allowlists, direction preservation, duplicate suppression, and provenance hydration.

### Gate

```bash
PYTHONPATH=. ./venv/bin/pytest tests/test_graphrag_retriever.py tests/test_graph_exploration.py -q
PYTHONPATH=. ./venv/bin/pytest -q
```

## STORY-025 — Conflict & Provenance Query Tools

**Points: 5 | Priority: P0**

See `story-025.md`.

Reuse existing retriever methods and the existing provenance model. Provide structured outputs that include claim ID, source principal, evidence references, decision/verdict, conflict status, and reason only when those values actually exist.

### Gate

```bash
PYTHONPATH=. ./venv/bin/pytest tests/test_graph_provenance_tools.py tests/test_graphrag_retriever.py -q
PYTHONPATH=. ./venv/bin/pytest -q
```

## STORY-026 — Safe Natural-Language Graph Query Execution

**Points: 5 | Priority: P0**

See `story-026.md`.

Reuse `CypherGenerator` and `CypherValidator`. Add explicit generation status so a failed generation attempt cannot be mistaken for a valid generic answer. Execute only validated, read-only queries with bounded results and timeouts.

Do not expose `Neo4jClient.run()` as an unrestricted LLM tool.

### Gate

```bash
PYTHONPATH=. ./venv/bin/pytest tests/test_cypher_generator.py tests/test_ast_validator.py tests/test_safe_graph_query.py -q
PYTHONPATH=. ./venv/bin/pytest -q
```

---

## Sprint 7 Exit Gate

- [ ] Graph analytics return actual database-derived results.
- [ ] Entity search reuses the existing schema and retriever.
- [ ] Multi-hop traversal is bounded and relationship-aware.
- [ ] Conflict and provenance responses use actual graph records.
- [ ] Generated Cypher is validated and read-only.
- [ ] Cypher generation failure is represented as failure, not a generic successful answer.
- [ ] Existing GraphRAG tests remain green.
- [ ] Full test suite passes.
- [ ] No schema, agent, A2A, MPAC, or arbitration changes.
- [ ] Git diff reviewed.

**Do not start Sprint 8 until this gate passes.**
