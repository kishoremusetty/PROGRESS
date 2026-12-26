# STORY-028 — Evidence-Grounded Response & Project Documentation Retrieval

> **Prerequisite:** STORY-023 through STORY-027 pass or their required interfaces are stable.
>
> **Preservation gate:** Do not modify principal agents, A2A contracts, MPAC, arbitration algorithms, ontology, schema models, or Neo4j schema as part of this story.

---

## 🎯 What You Are Building

Create a response layer that explains structured graph/investigation results and a separate retrieval path for ProGRESS project documentation. The current copilot has a static `_PROJECT_KNOWLEDGE_BASE` in `src/analyst/copilot.py`; migrate/extend this capability through document retrieval without deleting the current knowledge until parity tests pass.

| Field | Details |
|---|---|
| **Story** | STORY-028 |
| **Story Points** | 5 |
| **Priority** | P1 |
| **Sprint** | 8 |
| **Dependencies** | STORY-023 through STORY-027 pass or their required interfaces are stable. |

---

## 📂 Files You Will Create / Modify

### Create

- `src/analyst/response_generator.py`
- `src/analyst/document_retriever.py`
- `tests/test_grounded_response.py`
- `tests/test_project_document_retriever.py`

### Modify only if required

- `src/analyst/copilot.py` — retain existing synthesis path until new response layer is verified; later delegate through an adapter.
- `src/analyst/chat_orchestrator.py` — route project-knowledge intent and synthesis.
- Documentation index/config only if needed; do not index `.env`, secrets, runtime logs, or arbitrary user data.

**Important:** The coding agent must inspect the actual repository signatures and tests before changing an existing file. Do not create a duplicate implementation if an equivalent helper already exists.

---

## 🧠 Key Concepts (Read First)

- CTI evidence retrieval and project-document retrieval are separate knowledge domains.
- The answer generator explains tool outputs; it does not invent missing records.
- Distinguish stored graph facts, external CTI evidence, arbitration decisions, and LLM explanation.
- Project documentation answers should cite file/section references.
- No document retrieval result should be represented as live Neo4j data.

---

## 🛠️ Step-by-Step Implementation

### Step 1 — Define evidence envelope

Create a typed input containing original question, normalized intent, tool results, source/evidence references, conflict/decision records, and conversation context.

### Step 2 — Implement grounded synthesis

Prompt the configured existing LLM provider with only the retrieved evidence and strict instructions to state when data is absent. Preserve evidence IDs and source names in the answer.

### Step 3 — Add project-document retrieval

Index approved project documentation such as `README.md`, `prd.md`, `RUNTIME.md`, `autonomoustechspec.md`, and relevant story/spec files. Exclude secrets and generated runtime data.

### Step 4 — Preserve source references

Return document path and section/line metadata where available. For graph results, preserve claim/evidence IDs and source feed.

### Step 5 — Migrate static architecture knowledge safely

Compare current `_PROJECT_KNOWLEDGE_BASE` coverage with retrieved documentation. Keep existing fallback until tests show the document retriever can answer the same core architecture questions.

### Step 6 — Integrate intent-specific response paths

Project questions use document retrieval. Graph questions use graph results. CTI investigations use persisted findings. The response generator must know which source type it is explaining.

---

## 🧪 Tests to Write

- Answer with supplied evidence only.
- Empty evidence yields a clear “not found in available data” response.
- Contradictory claims are presented with conflict context.
- Project-document answer includes file/section reference.
- CTI and project knowledge sources are distinguishable.
- Secret files are excluded from indexing.
- Existing copilot synthesis tests remain green.

---

## ⛔ GATE — Run and Verify

```bash
PYTHONPATH=. ./venv/bin/pytest tests/test_grounded_response.py tests/test_project_document_retriever.py tests/test_analyst_copilot.py -q
PYTHONPATH=. ./venv/bin/pytest -q
```

**Pass condition:** Story-specific tests and the full regression suite pass. Record the actual test counts; do not copy historical counts from older sprint documents.

---

## ✅ Checklist Before Moving to the Next Story

- [ ] Typed evidence envelope defined.
- [ ] Grounding rules tested.
- [ ] Project docs indexed separately.
- [ ] Document references returned.
- [ ] Static knowledge base not removed prematurely.
- [ ] Full suite passes.

---

## ⚠️ Common Mistakes

| Mistake | Fix |
|---|---|
| Mixing project docs with CTI evidence | Keep retrieval sources and citations typed. |
| Letting LLM fill missing facts | Require explicit unknown/no-result language. |
| Deleting static project knowledge immediately | Migrate with parity tests first. |
| Indexing `.env` or logs | Use an explicit document allowlist. |

---

## 🤖 Vibe-Coding Prompt

```text
Implement STORY-028 — Evidence-Grounded Response & Project Documentation Retrieval.

First inspect the current repository and the exact existing classes, methods, Pydantic models, API contracts, Neo4j schema, and tests referenced by this story. Do not guess signatures.

Follow the story's files, steps, tests, acceptance criteria, and preservation rules. Prefer additive modules and backward-compatible adapters. Do not modify principal agents, A2A, MPAC, arbitration, ontology, schema, or graph schema.

First return an inspection report and implementation plan. Wait for my approval before editing. After approval, implement only this story, add tests, run story-specific and full regression tests, inspect git diff, and report every changed file and any remaining risk. Do not start the next story.
```
