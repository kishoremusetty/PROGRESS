# STORY-029 — Session-Based Conversation Memory

> **Prerequisite:** STORY-020 and STORY-028 interfaces are stable.
>
> **Preservation gate:** Do not modify principal agents, A2A contracts, MPAC, arbitration algorithms, ontology, schema models, or Neo4j schema as part of this story.

---

## 🎯 What You Are Building

Use the existing `session_id` in `ChatRequest` to support follow-up questions. The route currently accepts `session_id` but does not use it. Implement a session-store abstraction with an in-memory test adapter and a Redis adapter. Session memory stores only conversation context needed to resolve references; it is not a substitute for Neo4j facts.

| Field | Details |
|---|---|
| **Story** | STORY-029 |
| **Story Points** | 5 |
| **Priority** | P1 |
| **Sprint** | 8 |
| **Dependencies** | STORY-020 and STORY-028 interfaces are stable. |

---

## 📂 Files You Will Create / Modify

### Create

- `src/analyst/session_manager.py`
- `tests/test_chat_sessions.py`
- Optional `src/analyst/session_store.py` if separation is useful.

### Modify only if required

- `src/api/analyst_routes.py` — pass session ID/context through orchestrator while preserving request schema.
- `src/api/main.py` — initialize Redis adapter optionally and provide safe fallback only if explicitly configured.
- `src/analyst/chat_orchestrator.py` — load/update bounded context.

**Important:** The coding agent must inspect the actual repository signatures and tests before changing an existing file. Do not create a duplicate implementation if an equivalent helper already exists.

---

## 🧠 Key Concepts (Read First)

- Session isolation: one session cannot read another.
- TTL: sessions expire.
- Bounded history: avoid unbounded prompt growth.
- Context stores referenced IOC, investigation ID, intent, and recent turns.
- Graph facts must be re-retrieved from Neo4j; memory may not be treated as authoritative current intelligence.
- Redis is optional for local tests; in-memory store supports unit tests.

---

## 🛠️ Step-by-Step Implementation

### Step 1 — Define session contract

Create methods such as `get_context(session_id)`, `append_turn(session_id, turn)`, `update_entities(session_id, entities)`, and `clear_session(session_id)`. Use typed models.

### Step 2 — Implement in-memory store

Use it for deterministic unit tests. Ensure session data is isolated.

### Step 3 — Implement Redis store

Inspect current Redis dependency/configuration used by `SemanticLockManager`; do not assume its connection can be reused directly. Use a separate namespaced key prefix and TTL.

### Step 4 — Integrate API session ID

Pass `ChatRequest.session_id` to the orchestrator. Do not change its default or remove the field.

### Step 5 — Resolve follow-up references

Resolve “it”, “that IP”, “the previous claim”, and similar references from recent session context. If more than one candidate exists, ask the analyst to clarify.

### Step 6 — Re-retrieve facts

When a follow-up asks for graph facts, use stored entity/claim IDs as pointers and query Neo4j again.

### Step 7 — Test isolation, TTL, size, and failures

Test Redis unavailable behavior according to configuration policy; never silently mix two users' contexts.

---

## 🧪 Tests to Write

- Same session retains relevant entity context.
- Different sessions are isolated.
- Expired sessions return empty context.
- History length/token budget is bounded.
- Follow-up entity reference is resolved.
- Ambiguous reference asks clarification.
- Graph facts are re-queried.
- Redis adapter tests use a mock/fake; no live Redis required for unit tests.

---

## ⛔ GATE — Run and Verify

```bash
PYTHONPATH=. ./venv/bin/pytest tests/test_chat_sessions.py -q
PYTHONPATH=. ./venv/bin/pytest -q
```

**Pass condition:** Story-specific tests and the full regression suite pass. Record the actual test counts; do not copy historical counts from older sprint documents.

---

## ✅ Checklist Before Moving to the Next Story

- [ ] Session interface defined.
- [ ] In-memory test adapter exists.
- [ ] Redis adapter uses TTL and namespace.
- [ ] API passes session ID.
- [ ] Isolation tested.
- [ ] Facts are re-retrieved from Neo4j.
- [ ] Full suite passes.

---

## ⚠️ Common Mistakes

| Mistake | Fix |
|---|---|
| Treating chat history as the source of truth | Store references; query Neo4j for current facts. |
| One global default session for all users | Require caller/session isolation at the application boundary. |
| Unbounded history | Apply turn and token limits. |
| Redis failure leaks another session | Fail closed or use isolated in-memory fallback only under explicit local-dev configuration. |

---

## 🤖 Vibe-Coding Prompt

```text
Implement STORY-029 — Session-Based Conversation Memory.

First inspect the current repository and the exact existing classes, methods, Pydantic models, API contracts, Neo4j schema, and tests referenced by this story. Do not guess signatures.

Follow the story's files, steps, tests, acceptance criteria, and preservation rules. Prefer additive modules and backward-compatible adapters. Do not modify principal agents, A2A, MPAC, arbitration, ontology, schema, or graph schema.

First return an inspection report and implementation plan. Wait for my approval before editing. After approval, implement only this story, add tests, run story-specific and full regression tests, inspect git diff, and report every changed file and any remaining risk. Do not start the next story.
```
