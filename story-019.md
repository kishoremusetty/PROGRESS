# STORY-019 — Analyst Chat Reliability & Failure Semantics

> **Prerequisite:** Current Sprint 5 code and a recorded full-suite baseline.
>
> **Preservation gate:** Do not modify principal agents, A2A contracts, MPAC, arbitration algorithms, ontology, schema models, or Neo4j schema as part of this story.

---

## 🎯 What You Are Building

Make the existing analyst chat endpoint report real backend outcomes reliably. The current route in `src/api/analyst_routes.py` constructs `AnalystCopilot` per request and converts exceptions into HTTP 500 responses. The UI in `copilot.html` has a 15-second abort timeout and a keyword-based fallback response. This story establishes observable, honest failure behavior without prematurely removing the fallback.

| Field | Details |
|---|---|
| **Story** | STORY-019 |
| **Story Points** | 5 |
| **Priority** | P0 |
| **Sprint** | 6 |
| **Dependencies** | Current Sprint 5 code and a recorded full-suite baseline. |

---

## 📂 Files You Will Create / Modify

### Create

- `tests/test_chat_reliability.py`
- Optional `docs/chatbot-upgrade-baseline.md`

### Modify only if required

- `src/api/analyst_routes.py` — only for safe error/status mapping if tests require it.
- `copilot.html` — only if a minimal error-state correction is necessary; full fallback removal belongs to STORY-030.
- `src/api/main.py` — only if service readiness must be exposed safely.

**Important:** The coding agent must inspect the actual repository signatures and tests before changing an existing file. Do not create a duplicate implementation if an equivalent helper already exists.

---

## 🧠 Key Concepts (Read First)

- HTTP 200 means a request was processed, not that the answer is necessarily correct.
- Distinguish service unavailable, invalid request, LLM generation failure, Cypher validation rejection, Neo4j query failure, and legitimate empty results.
- Do not leak exception internals, secrets, database credentials, or provider responses to the browser.
- Preserve the existing `ChatResponse` fields and current route path.
- Record baseline failures separately from regressions.

---

## 🛠️ Step-by-Step Implementation

### Step 1 — Capture the baseline

```bash
git status --short
git rev-parse HEAD
PYTHONPATH=. ./venv/bin/pytest -q
```

Record commit, Python version, command, pass/fail/skip counts, and known failures.

### Step 2 — Trace the request

Follow `POST /api/v1/analyst/chat` in `src/api/analyst_routes.py` into `AnalystCopilot.chat()` in `src/analyst/copilot.py`. Trace LLM invocation, Cypher generation, validation, Neo4j execution, GraphRAG fallback, and synthesis.

### Step 3 — Define failure categories

Create internal error categories or typed outcomes. Keep the public response backward compatible. Use HTTP 503 only when the service is genuinely unavailable; use 4xx for invalid input; use a controlled 5xx for unexpected failures.

### Step 4 — Add structured logging

Log request correlation ID, stage, duration, and safe error category. Never log API keys or full secrets. Avoid logging sensitive full IOC values unless the project's logging policy permits it.

### Step 5 — Verify timeout behavior

Inspect the frontend's 15-second timeout and actual backend latency. Choose a configurable timeout appropriate to observed behavior. Ensure aborted requests do not trigger fabricated fallback answers.

### Step 6 — Keep UI fallback until backend is verified

Do not remove the fallback in this story. Add an explicit error display path and document the condition under which fallback will later be removed in STORY-030.

---

## 🧪 Tests to Write

- Valid chat request reaches the existing copilot.
- Missing/uninitialized Neo4j state returns a controlled service error.
- LLM provider failure is observable and not misrepresented as a valid graph answer.
- Cypher validation failure is observable.
- Empty query results are distinct from execution failures.
- Response shape remains compatible with existing frontend/tests.
- Logs do not contain secrets.

---

## ⛔ GATE — Run and Verify

```bash
PYTHONPATH=. ./venv/bin/pytest tests/test_chat_reliability.py tests/test_analyst_copilot.py tests/test_api_endpoints.py -q
PYTHONPATH=. ./venv/bin/pytest -q
```

**Pass condition:** Story-specific tests and the full regression suite pass. Record the actual test counts; do not copy historical counts from older sprint documents.

---

## ✅ Checklist Before Moving to the Next Story

- [ ] Baseline recorded.
- [ ] Failure categories are explicit.
- [ ] Existing response fields remain available.
- [ ] No exception secrets are returned to the client.
- [ ] No local fake answer is treated as a backend success.
- [ ] Full regression suite passes.

---

## ⚠️ Common Mistakes

| Mistake | Fix |
|---|---|
| Removing the UI fallback immediately | Keep it until the real backend path is verified in STORY-030. |
| Returning HTTP 200 with a generic fallback after Cypher generation fails | Represent generation failure explicitly. |
| Returning raw exception text | Log details server-side; return safe client-facing errors. |
| Changing `ChatResponse` fields incompatibly | Add optional fields only and preserve existing names. |
| Assuming every empty result is an error | A legitimate no-match result is different from a failed query. |

---

## 🤖 Vibe-Coding Prompt

```text
Implement STORY-019 — Analyst Chat Reliability & Failure Semantics.

First inspect the current repository and the exact existing classes, methods, Pydantic models, API contracts, Neo4j schema, and tests referenced by this story. Do not guess signatures.

Follow the story's files, steps, tests, acceptance criteria, and preservation rules. Prefer additive modules and backward-compatible adapters. Do not modify principal agents, A2A, MPAC, arbitration, ontology, schema, or graph schema.

First return an inspection report and implementation plan. Wait for my approval before editing. After approval, implement only this story, add tests, run story-specific and full regression tests, inspect git diff, and report every changed file and any remaining risk. Do not start the next story.
```
