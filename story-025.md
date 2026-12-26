# STORY-025 — Conflict & Provenance Intelligence Tools

> **Prerequisite:** STORY-024 passes; inspect current conflict and provenance queries.
>
> **Preservation gate:** Do not modify principal agents, A2A contracts, MPAC, arbitration algorithms, ontology, schema models, or Neo4j schema as part of this story.

---

## 🎯 What You Are Building

Expose conflict and provenance retrieval as chatbot tools. The existing `GraphRAGRetriever` already provides `list_conflicts(status, limit)` and `provenance(claim_id)`, and the runtime has conflict/provenance API endpoints. Reuse these implementations rather than duplicating their Cypher.

| Field | Details |
|---|---|
| **Story** | STORY-025 |
| **Story Points** | 5 |
| **Priority** | P0 |
| **Sprint** | 7 |
| **Dependencies** | STORY-024 passes; inspect current conflict and provenance queries. |

---

## 📂 Files You Will Create / Modify

### Create

- `src/analyst/provenance_tools.py` (or extend `graph_tools.py`; select one canonical module).
- `tests/test_graph_provenance_tools.py`

### Modify only if required

- `src/graphrag/retriever.py` — only for additive fields or missing query cases, after verifying actual relationship names.
- `src/analyst/chat_orchestrator.py` — register tools and route dispute-analysis intent.

**Important:** The coding agent must inspect the actual repository signatures and tests before changing an existing file. Do not create a duplicate implementation if an equivalent helper already exists.

---

## 🧠 Key Concepts (Read First)

- A conflict is not necessarily unresolved; determine status from stored decisions using existing semantics.
- A claim may have multiple evidence records or principals.
- Distinguish accepted/rejected claims from conflict status.
- Provenance relationships in the repository include `ASSERTED`, `GROUNDED_IN`, `HAS_DECISION`, and other schema-defined relationships; verify exact direction before writing Cypher.
- Never infer an arbitration reason if no decision reason is stored.

---

## 🛠️ Step-by-Step Implementation

### Step 1 — Inspect existing implementation

Read `GraphRAGRetriever.list_conflicts()`, `GraphRAGRetriever.provenance()`, `/api/v1/conflicts`, and `/api/v1/provenance/{claim_id}`.

### Step 2 — Define structured outputs

Return conflict ID/status, affected entity, claim references, decisions, and evidence references only when present.

### Step 3 — Reuse existing retriever methods

Do not copy the current conflict/provenance Cypher into a second independent implementation. Wrap the retriever or move shared query logic only with compatibility tests.

### Step 4 — Add question-oriented tools

Support active conflicts, resolved conflicts, claim provenance, and explanation of a stored decision.

### Step 5 — Connect dispute-analysis intent

Route questions such as “why was this claim rejected?” to conflict/provenance tools. If claim or conflict ID is missing, resolve from referenced entity or ask a clarification.

### Step 6 — Ensure traceability

Every answer statement about a decision must be linked to a returned decision/claim/evidence record.

---

## 🧪 Tests to Write

- Active and resolved conflicts filtered correctly.
- Missing conflict/claim returns an explicit not-found result.
- Evidence and asserting principal are included when stored.
- Decision reason is not invented when absent.
- Multiple claims and evidence records are handled.
- Existing `/api/v1/conflicts` and provenance endpoint tests pass.

---

## ⛔ GATE — Run and Verify

```bash
PYTHONPATH=. ./venv/bin/pytest tests/test_graph_provenance_tools.py tests/test_graphrag_retriever.py tests/test_api_endpoints.py -q
PYTHONPATH=. ./venv/bin/pytest -q
```

**Pass condition:** Story-specific tests and the full regression suite pass. Record the actual test counts; do not copy historical counts from older sprint documents.

---

## ✅ Checklist Before Moving to the Next Story

- [ ] Existing retriever methods reused.
- [ ] Relationship directions verified.
- [ ] Conflict state and claim acceptance distinguished.
- [ ] Missing provenance handled.
- [ ] All claims in an answer are traceable.
- [ ] Full suite passes.

---

## ⚠️ Common Mistakes

| Mistake | Fix |
|---|---|
| Treating all conflicts as active | Use existing decision/status semantics. |
| Inventing decision rationale | Return only stored reason and supporting evidence. |
| Duplicating conflict Cypher | Reuse retriever methods. |
| Confusing source agent and source feed | Display the exact stored principal/source fields separately. |

---

## 🤖 Vibe-Coding Prompt

```text
Implement STORY-025 — Conflict & Provenance Intelligence Tools.

First inspect the current repository and the exact existing classes, methods, Pydantic models, API contracts, Neo4j schema, and tests referenced by this story. Do not guess signatures.

Follow the story's files, steps, tests, acceptance criteria, and preservation rules. Prefer additive modules and backward-compatible adapters. Do not modify principal agents, A2A, MPAC, arbitration, ontology, schema, or graph schema.

First return an inspection report and implementation plan. Wait for my approval before editing. After approval, implement only this story, add tests, run story-specific and full regression tests, inspect git diff, and report every changed file and any remaining risk. Do not start the next story.
```
