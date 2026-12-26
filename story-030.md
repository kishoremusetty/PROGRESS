# STORY-030 — Unified Analyst Frontend & End-to-End Acceptance

> **Prerequisite:** STORY-019 through STORY-029 pass; backend routes and response models are stable.
>
> **Preservation gate:** Do not modify principal agents, A2A contracts, MPAC, arbitration algorithms, ontology, schema models, or Neo4j schema as part of this story.

---

## 🎯 What You Are Building

Complete the existing `copilot.html` experience for CTI investigation, graph intelligence, dispute analysis, project knowledge, and conversational follow-ups. The existing page already calls the analyst endpoint and has suggested prompts/graph integration. This story updates the current interface instead of replacing it.

| Field | Details |
|---|---|
| **Story** | STORY-030 |
| **Story Points** | 5 |
| **Priority** | P1 |
| **Sprint** | 8 |
| **Dependencies** | STORY-019 through STORY-029 pass; backend routes and response models are stable. |

---

## 📂 Files You Will Create / Modify

### Create

- `tests/test_chat_frontend_contract.py` (if the project has a JS test harness; otherwise document manual browser tests).
- `docs/chatbot-acceptance-test.md`

### Modify only if required

- `copilot.html` — primary frontend file.
- `src/api/analyst_routes.py` — only if new response fields are needed; keep old fields.
- `src/api/main.py` — no route removal.

**Important:** The coding agent must inspect the actual repository signatures and tests before changing an existing file. Do not create a duplicate implementation if an equivalent helper already exists.

---

## 🧠 Key Concepts (Read First)

- One chat interface serves all intents.
- Show intent/execution stage where backend provides it.
- Show loading, timeout, service error, and no-results states distinctly.
- Display sources, claim IDs, evidence, conflicts, and graph highlights when present.
- Never invent an answer in the browser.
- Preserve suggested prompts and existing graph visualizer integration.
- Sanitize rendered Markdown/HTML to prevent XSS.

---

## 🛠️ Step-by-Step Implementation

### Step 1 — Inspect current frontend

Read `copilot.html` around `sendMessage()`, API URL selection, timeout/abort logic, `displayAnswer()`, fallback response block, and graph highlighting.

### Step 2 — Map backend response fields

Use existing `ChatResponse` fields first. Add optional fields only when backend implementation has stable contracts. Do not make the UI depend on fields not returned by the API.

### Step 3 — Add status presentation

Display routing/processing status only when the backend reports it. Distinguish investigation progress from a simple graph query.

### Step 4 — Add evidence and graph result presentation

Render provenance, conflict details, and highlight nodes from structured response data. Preserve existing graph visualizer behavior.

### Step 5 — Remove hardcoded fallback

Only now remove the keyword-based local response engine. On API failure, show a retryable error message and retain the user's question.

### Step 6 — Fix timeout behavior

Make timeout configurable and consistent with observed backend latency. Use AbortController correctly and do not display a fake answer after abort.

### Step 7 — Manual end-to-end acceptance

Run against a test/staging Neo4j database. Verify each scenario in the acceptance matrix below.

---

## 🧪 Tests to Write

- Chat request reaches backend.
- Backend 4xx/5xx shown as error, not answer.
- Timeout shown as timeout.
- No hardcoded keyword answer remains.
- CTI investigation result is displayed.
- Graph-wide analytics result is displayed.
- Multi-hop graph paths are displayed.
- Conflict/provenance is displayed.
- Project documentation answer shows document reference.
- Follow-up question retains session context.
- Suggested prompts and graph links still work.
- Markdown rendering is safe.

---

## ⛔ GATE — Run and Verify

```bash
PYTHONPATH=. ./venv/bin/pytest tests/test_api_endpoints.py tests/test_analyst_copilot.py -q
PYTHONPATH=. ./venv/bin/pytest -q
git diff --check
```

**Pass condition:** Story-specific tests and the full regression suite pass. Record the actual test counts; do not copy historical counts from older sprint documents.

---

## ✅ Checklist Before Moving to the Next Story

- [ ] Existing UI inspected.
- [ ] Existing routes and prompts preserved.
- [ ] API errors visible.
- [ ] Hardcoded fallback removed after backend verification.
- [ ] Evidence/provenance visible.
- [ ] Graph visualization integration preserved.
- [ ] XSS-safe rendering checked.
- [ ] Manual acceptance matrix completed.
- [ ] Full suite passes.

---

## ⚠️ Common Mistakes

| Mistake | Fix |
|---|---|
| Removing fallback before backend is stable | Make this the final UI step. |
| Rendering raw LLM HTML | Sanitize and use safe Markdown rendering. |
| Showing progress the backend does not report | Only display actual status events/fields. |
| Breaking graph visualizer | Test highlight-node and graph-link behavior. |
| Treating timeout as a valid empty result | Show a timeout/error state. |

---

## 🤖 Vibe-Coding Prompt

```text
Implement STORY-030 — Unified Analyst Frontend & End-to-End Acceptance.

First inspect the current repository and the exact existing classes, methods, Pydantic models, API contracts, Neo4j schema, and tests referenced by this story. Do not guess signatures.

Follow the story's files, steps, tests, acceptance criteria, and preservation rules. Prefer additive modules and backward-compatible adapters. Do not modify principal agents, A2A, MPAC, arbitration, ontology, schema, or graph schema.

First return an inspection report and implementation plan. Wait for my approval before editing. After approval, implement only this story, add tests, run story-specific and full regression tests, inspect git diff, and report every changed file and any remaining risk. Do not start the next story.
```
