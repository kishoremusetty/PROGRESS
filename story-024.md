# STORY-024 — Entity Search & Multi-Hop Graph Exploration

> **Prerequisite:** STORY-023 passes; existing `GraphRAGRetriever` tests pass.
>
> **Preservation gate:** Do not modify principal agents, A2A contracts, MPAC, arbitration algorithms, ontology, schema models, or Neo4j schema as part of this story.

---

## 🎯 What You Are Building

Expand graph question answering beyond a single entity neighborhood. Existing `GraphRAGRetriever.retrieve()` extracts one entity and calls `neighborhood()`, while `neighborhood()` already applies a Top-K cap and returns conflicts/provenance. Add bounded multi-hop exploration and entity search without replacing current methods.

| Field | Details |
|---|---|
| **Story** | STORY-024 |
| **Story Points** | 8 |
| **Priority** | P0 |
| **Sprint** | 7 |
| **Dependencies** | STORY-023 passes; existing `GraphRAGRetriever` tests pass. |

---

## 📂 Files You Will Create / Modify

### Create

- `src/analyst/graph_tools.py` or `src/graphrag/explorer.py` (choose one canonical location; do not duplicate).
- `tests/test_graph_exploration.py`

### Modify only if required

- `src/graphrag/retriever.py` — add methods only; preserve existing public methods and response model.
- `src/analyst/chat_orchestrator.py` — route graph exploration intent.

**Important:** The coding agent must inspect the actual repository signatures and tests before changing an existing file. Do not create a duplicate implementation if an equivalent helper already exists.

---

## 🧠 Key Concepts (Read First)

- Multi-hop traversal follows actual relationship direction.
- Relationship allowlists prevent accidental traversal through irrelevant metadata edges.
- Maximum hop count is bounded.
- Top-K expansion prevents high-degree malware supernodes from producing huge result sets.
- Return paths and edge types, not only a flat list of nodes.
- Include provenance where available and avoid presenting ungrounded edges.

---

## 🛠️ Step-by-Step Implementation

### Step 1 — Inspect current retriever

Read `_ENTITY_SPECS`, `_neighborhood_cypher()`, `GraphRAGRetriever.neighborhood()`, and the current `AnalystAnswer` model.

### Step 2 — Define exploration request/result

Support start entity type/value, allowed relationship types, direction, max hops, and per-hop limit. Return nodes, typed edges, paths, provenance, and truncation metadata.

### Step 3 — Implement entity search

Use the existing entity specifications and parameterized lookup. Preserve case/normalization rules by entity type.

### Step 4 — Implement bounded traversal

Use explicit relationship allowlists and a maximum hop count. Use stratified limits per hop or a safe Cypher traversal strategy supported by the deployed Neo4j version.

### Step 5 — Prevent explosion and duplicates

Deduplicate nodes by stable identity, edges by relationship identity, and cap each expansion. Report when results were truncated.

### Step 6 — Preserve current GraphRAG API

Do not change semantics of `retrieve()`, `neighborhood()`, `list_conflicts()`, or `provenance()`. Add new methods or a separate explorer adapter.

### Step 7 — Integrate with chatbot

Map graph-exploration intent to this tool. Keep ordinary entity lookup and graph-wide analytics on their own tools.

---

## 🧪 Tests to Write

- Direct entity lookup.
- One-hop and multi-hop paths.
- Incoming/outgoing direction.
- Disallowed relationship types are excluded.
- Max-hop boundary enforced.
- High-degree node returns bounded results and truncation flag.
- Cycles and duplicate paths handled.
- Provenance remains attached where available.
- Existing retriever tests remain green.

---

## ⛔ GATE — Run and Verify

```bash
PYTHONPATH=. ./venv/bin/pytest tests/test_graph_exploration.py tests/test_graphrag_retriever.py -q
PYTHONPATH=. ./venv/bin/pytest -q
```

**Pass condition:** Story-specific tests and the full regression suite pass. Record the actual test counts; do not copy historical counts from older sprint documents.

---

## ✅ Checklist Before Moving to the Next Story

- [ ] Existing retriever contract preserved.
- [ ] Multi-hop paths include edge types.
- [ ] Direction and hop count tested.
- [ ] Supernode bounds tested.
- [ ] Duplicate/cycle handling tested.
- [ ] Full suite passes.

---

## ⚠️ Common Mistakes

| Mistake | Fix |
|---|---|
| Unbounded variable-length Cypher | Enforce max hops and per-hop limits. |
| Returning only nodes | Return relationship edges and path context. |
| Traversing provenance edges as infrastructure | Use an explicit relationship allowlist per query intent. |
| Replacing `AnalystAnswer` fields | Add optional fields or use a separate result model. |

---

## 🤖 Vibe-Coding Prompt

```text
Implement STORY-024 — Entity Search & Multi-Hop Graph Exploration.

First inspect the current repository and the exact existing classes, methods, Pydantic models, API contracts, Neo4j schema, and tests referenced by this story. Do not guess signatures.

Follow the story's files, steps, tests, acceptance criteria, and preservation rules. Prefer additive modules and backward-compatible adapters. Do not modify principal agents, A2A, MPAC, arbitration, ontology, schema, or graph schema.

First return an inspection report and implementation plan. Wait for my approval before editing. After approval, implement only this story, add tests, run story-specific and full regression tests, inspect git diff, and report every changed file and any remaining risk. Do not start the next story.
```
