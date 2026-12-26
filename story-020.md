# STORY-020 — Backward-Compatible Chat Orchestrator

> **Prerequisite:** STORY-019 passes.
>
> **Preservation gate:** Do not modify principal agents, A2A contracts, MPAC, arbitration algorithms, ontology, schema models, or Neo4j schema as part of this story.

---

## 🎯 What You Are Building

Introduce one stable entry point for new chatbot capabilities while reusing the existing `AnalystCopilot`. The current copilot already performs intent classification, Cypher generation, AST validation, Neo4j execution, provenance/conflict hydration, synthesis, and a GraphRAG fallback. This story must delegate to that implementation rather than duplicate it.

| Field | Details |
|---|---|
| **Story** | STORY-020 |
| **Story Points** | 5 |
| **Priority** | P0 |
| **Sprint** | 6 |
| **Dependencies** | STORY-019 passes. |

---

## 📂 Files You Will Create / Modify

### Create

- `src/analyst/chat_orchestrator.py`
- `tests/test_chat_orchestrator.py`

### Modify only if required

- `src/api/analyst_routes.py` — replace per-request construction with application-state service access after lifecycle wiring is verified.
- `src/api/main.py` — initialize orchestrator in existing FastAPI lifespan after Neo4j client initialization.

**Important:** The coding agent must inspect the actual repository signatures and tests before changing an existing file. Do not create a duplicate implementation if an equivalent helper already exists.

---

## 🧠 Key Concepts (Read First)

- Orchestrator: application service that selects a capability and delegates work.
- Adapter: thin wrapper around an existing implementation; it should not reimplement that implementation.
- Application lifespan: place long-lived services on `app.state` and clean them up if they own resources.
- Backward compatibility: existing endpoint path and response fields continue working.
- Do not assume `AnalystCopilot` is stateless or stateful; inspect it and test concurrent request behavior before sharing one instance.

---

## 🛠️ Step-by-Step Implementation

### Step 1 — Inspect existing interfaces

Read `AnalystCopilot.__init__`, `AnalystCopilot.chat`, `CopilotResponse`, current route models, and FastAPI lifespan. Record exact signatures.

### Step 2 — Define the orchestrator contract

Create `ChatOrchestrator` with an injected Neo4j client and existing copilot (or a factory if per-request instances are required for safety). Expose an async `chat()` method. Return the existing `CopilotResponse` or a typed wrapper that preserves every field.

### Step 3 — Delegate first, extend later

The first implementation must call `AnalystCopilot.chat()` and return its result. Do not move Cypher generation or answer synthesis into the orchestrator.

### Step 4 — Wire through FastAPI lifespan

Initialize the orchestrator in the existing `lifespan()` in `src/api/main.py`, after `neo4j_client` is available. Keep the existing Neo4j and lock-manager state intact. Add cleanup only for resources owned by the orchestrator.

### Step 5 — Update the route minimally

Have `/api/v1/analyst/chat` retrieve the orchestrator from `req.app.state`. Preserve request/response schemas and suggested-prompt route.

### Step 6 — Verify concurrency and lifecycle

Test startup, shutdown, missing state, multiple requests, and exception behavior. If sharing a copilot instance introduces mutable state or concurrency risk, use a safe factory rather than forcing singleton behavior.

---

## 🧪 Tests to Write

- Orchestrator delegates to existing copilot.
- Output fields match existing `CopilotResponse`.
- Existing `/api/v1/analyst/chat` route remains.
- Service is initialized during lifespan.
- Missing orchestrator state returns controlled 503.
- Multiple requests do not leak state.
- No new duplicate LLM/Cypher pipeline.

---

## ⛔ GATE — Run and Verify

```bash
PYTHONPATH=. ./venv/bin/pytest tests/test_chat_orchestrator.py tests/test_analyst_copilot.py tests/test_api_endpoints.py -q
PYTHONPATH=. ./venv/bin/pytest -q
```

**Pass condition:** Story-specific tests and the full regression suite pass. Record the actual test counts; do not copy historical counts from older sprint documents.

---

## ✅ Checklist Before Moving to the Next Story

- [ ] `chat_orchestrator.py` is additive.
- [ ] Existing copilot is reused.
- [ ] Route path and response fields are preserved.
- [ ] Lifespan wiring is tested.
- [ ] Concurrent calls are safe.
- [ ] Full suite passes.

---

## ⚠️ Common Mistakes

| Mistake | Fix |
|---|---|
| Rewriting `AnalystCopilot` inside the orchestrator | Delegate to it. |
| Blindly sharing a mutable service instance | Inspect state and test concurrency; use a factory if needed. |
| Initializing before Neo4j is ready | Wire after the existing client initialization step. |
| Replacing the route response model | Preserve the existing contract. |

---

## 🤖 Vibe-Coding Prompt

```text
Implement STORY-020 — Backward-Compatible Chat Orchestrator.

First inspect the current repository and the exact existing classes, methods, Pydantic models, API contracts, Neo4j schema, and tests referenced by this story. Do not guess signatures.

Follow the story's files, steps, tests, acceptance criteria, and preservation rules. Prefer additive modules and backward-compatible adapters. Do not modify principal agents, A2A, MPAC, arbitration, ontology, schema, or graph schema.

First return an inspection report and implementation plan. Wait for my approval before editing. After approval, implement only this story, add tests, run story-specific and full regression tests, inspect git diff, and report every changed file and any remaining risk. Do not start the next story.
```
