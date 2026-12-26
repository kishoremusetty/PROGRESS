# STORY-023 — Deterministic Graph Analytics Tools

> **Prerequisite:** Sprint 6 Exit Gate passes.
>
> **Preservation gate:** Do not modify principal agents, A2A contracts, MPAC, arbitration algorithms, ontology, schema models, or Neo4j schema as part of this story.

---

## 🎯 What You Are Building

Provide predefined, parameterized, read-only Neo4j tools for graph-wide questions. The existing retriever focuses on entity neighborhoods, while `src/api/main.py` already has graph endpoints and a live graph route. Add deterministic analytics for graph counts and supported aggregations; do not make up relationships or assumptions about labels.

| Field | Details |
|---|---|
| **Story** | STORY-023 |
| **Story Points** | 5 |
| **Priority** | P0 |
| **Sprint** | 7 |
| **Dependencies** | Sprint 6 Exit Gate passes. |

---

## 📂 Files You Will Create / Modify

### Create

- `src/analyst/graph_analytics.py`
- `tests/test_graph_analytics.py`

### Modify only if required

- `src/analyst/chat_orchestrator.py` — route graph analytics intent to this service.
- `src/api/main.py` or `src/api/analyst_routes.py` — only if a dedicated API endpoint is needed; prefer orchestrator tool calls initially.

**Important:** The coding agent must inspect the actual repository signatures and tests before changing an existing file. Do not create a duplicate implementation if an equivalent helper already exists.

---

## 🧠 Key Concepts (Read First)

- Counts by label can double-count a node if nodes have multiple labels.
- A unique node count and a per-label distribution are different metrics.
- Source distribution is valid only if source metadata is stored in queryable nodes/relationships.
- “Malware with most C2 infrastructure” requires a verified relationship direction and label mapping.
- Use query parameters; never interpolate user values into Cypher.
- Add query timeouts and result limits where supported by the Neo4j client.

---

## 🛠️ Step-by-Step Implementation

### Step 1 — Inspect schema

Read `src/schemas/models.py`, `src/db/neo4j_client.py`, `autonomoustechspec.md`, and existing Cypher in `src/graphrag/retriever.py`. Record actual labels, relationship types, and property names.

### Step 2 — Define analytics result models

Create structured results for total nodes, total relationships, per-label counts, and named rankings. Include query metadata and a result timestamp where appropriate.

### Step 3 — Implement graph statistics

Use read-only Cypher. Return total distinct nodes and relationships separately from per-label distributions.

### Step 4 — Implement source distribution only when schema supports it

Inspect provenance/evidence structure. Count by actual source property and clearly define whether counting evidence records, claims, or principals.

### Step 5 — Implement supported rankings

For each ranking, document the exact graph pattern and what is counted. Do not call every infrastructure edge a C2 relationship.

### Step 6 — Integrate with orchestrator

Register typed graph tools. The LLM may select a tool, but Python/Cypher performs the calculation.

### Step 7 — Test with fixtures/mocks

Test empty graph, multi-label nodes, missing source fields, ties, and result limits.

---

## 🧪 Tests to Write

- Total node and relationship counts are distinct.
- Per-label distribution is clearly named.
- Source distribution counts the intended record type.
- Malware infrastructure ranking uses correct existing relationship semantics.
- Empty graph returns zero/empty values.
- User input is never interpolated into Cypher.
- Queries are read-only.

---

## ⛔ GATE — Run and Verify

```bash
PYTHONPATH=. ./venv/bin/pytest tests/test_graph_analytics.py -q
PYTHONPATH=. ./venv/bin/pytest -q
```

**Pass condition:** Story-specific tests and the full regression suite pass. Record the actual test counts; do not copy historical counts from older sprint documents.

---

## ✅ Checklist Before Moving to the Next Story

- [ ] Existing schema inspected.
- [ ] Query semantics documented.
- [ ] Read-only parameterized Cypher used.
- [ ] Counts and rankings tested.
- [ ] Empty graph tested.
- [ ] Full suite passes.

---

## ⚠️ Common Mistakes

| Mistake | Fix |
|---|---|
| Summing label counts and calling it total nodes | Use `count(DISTINCT n)` for total nodes. |
| Assuming source property names | Inspect existing Evidence/Claim schema. |
| Ranking by all relationships | Restrict to the intended relationship types. |
| Returning unbounded graph data | Add limits and bounded aggregation. |

---

## 🤖 Vibe-Coding Prompt

```text
Implement STORY-023 — Deterministic Graph Analytics Tools.

First inspect the current repository and the exact existing classes, methods, Pydantic models, API contracts, Neo4j schema, and tests referenced by this story. Do not guess signatures.

Follow the story's files, steps, tests, acceptance criteria, and preservation rules. Prefer additive modules and backward-compatible adapters. Do not modify principal agents, A2A, MPAC, arbitration, ontology, schema, or graph schema.

First return an inspection report and implementation plan. Wait for my approval before editing. After approval, implement only this story, add tests, run story-specific and full regression tests, inspect git diff, and report every changed file and any remaining risk. Do not start the next story.
```
