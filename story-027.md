# STORY-027 — Existing IOC Check & CTI Investigation Adapter

> **Prerequisite:** Sprint 7 Exit Gate passes. Existing workflow and investigator tests pass.
>
> **Preservation gate:** Do not modify principal agents, A2A contracts, MPAC, arbitration algorithms, ontology, schema models, or Neo4j schema as part of this story.

---

## 🎯 What You Are Building

Connect chat-based IOC requests to the existing CTI investigation runtime. First query Neo4j for existing intelligence. If adequate current intelligence exists, return it; if absent or stale, offer or perform investigation according to explicit user intent. When investigation is required, call the existing `run_agent()` or `AutonomousCTIInvestigator` entry point through a thin adapter. Choose the correct existing runtime path after inspecting its actual contract; do not execute both paths for the same request.

| Field | Details |
|---|---|
| **Story** | STORY-027 |
| **Story Points** | 8 |
| **Priority** | P1 |
| **Sprint** | 8 |
| **Dependencies** | Sprint 7 Exit Gate passes. Existing workflow and investigator tests pass. |

---

## 📂 Files You Will Create / Modify

### Create

- `src/analyst/investigation_service.py`
- `tests/test_chat_investigation_service.py`

### Modify only if required

- `src/analyst/chat_orchestrator.py` — dispatch `cti_investigation`.
- `src/api/main.py` — inject existing Neo4j client and lock manager through application state.
- Existing workflow/investigator files should be read-only for this story unless a separately approved compatibility issue requires a minimal fix.

**Important:** The coding agent must inspect the actual repository signatures and tests before changing an existing file. Do not create a duplicate implementation if an equivalent helper already exists.

---

## 🧠 Key Concepts (Read First)

- Existing intelligence and new investigation are different actions.
- Absence from the local graph/feed snapshots does not prove an IOC is benign.
- Staleness requires an actual timestamp/freshness policy; do not invent a threshold.
- `run_agent()` is principal-specific; one invocation must not be assumed to run all principals.
- The adapter coordinates principal executions using current public interfaces.
- Existing A2A/MPAC may already happen inside the chosen entry point; do not duplicate verification or coordination.
- Persisted graph results must be re-read after the investigation completes.

---

## 🛠️ Step-by-Step Implementation

### Step 1 — Inspect existing runtime paths

Read `src/agents/workflow.py`, `src/agents/investigator.py`, `src/api/main.py`, `RUNTIME.md`, and relevant tests. Document exact signatures and identify which runtime path the current API uses for each protocol.

### Step 2 — Define investigation request/result contracts

Include request ID, IOC type/value, protocol, selected principals, status per principal, aggregate status, and final graph retrieval reference.

### Step 3 — Implement existing-IOC check

Use the existing GraphRAG/entity lookup or a schema-verified query. Return existing claims, evidence timestamps, source records, and conflicts. Define freshness only from available timestamps and a configurable policy.

### Step 4 — Build the adapter

Call the chosen existing public workflow interface. Coordinate each required principal call using existing interfaces. Do not copy agent internals or bypass MCP/A2A/MPAC.

### Step 5 — Handle partial outcomes

If one source fails while others succeed, preserve per-principal status. Do not report total success when the run is partial or failed.

### Step 6 — Re-query Neo4j after completion

Retrieve the final entity neighborhood, claims, evidence, conflicts, and decisions from persisted graph state. Do not generate the report from pre-commit input alone.

### Step 7 — Integrate explicit refresh behavior

Existing IOC questions should not always trigger duplicate investigation. Support explicit “refresh/reinvestigate” intent and an appropriate confirmation policy for expensive operations.

---

## 🧪 Tests to Write

- Existing IOC returns stored intelligence without duplicate agent execution when refresh is not requested.
- New IOC dispatches to the correct existing runtime.
- Each principal status is recorded.
- A2A/MPAC are not invoked twice.
- Partial failure is represented accurately.
- Final report data is fetched from Neo4j after execution.
- Unknown IOC is not described as safe/benign.
- Existing agent workflow and investigator tests remain green.

---

## ⛔ GATE — Run and Verify

```bash
PYTHONPATH=. ./venv/bin/pytest tests/test_chat_investigation_service.py tests/test_agent_workflow.py tests/test_investigator.py tests/test_api_endpoints.py -q
PYTHONPATH=. ./venv/bin/pytest -q
```

**Pass condition:** Story-specific tests and the full regression suite pass. Record the actual test counts; do not copy historical counts from older sprint documents.

---

## ✅ Checklist Before Moving to the Next Story

- [ ] Runtime entry points inspected.
- [ ] Existing graph check happens first.
- [ ] Refresh semantics explicit.
- [ ] Principal executions tracked independently.
- [ ] A2A/MPAC not duplicated.
- [ ] Final graph state re-read.
- [ ] No agent internals rewritten.
- [ ] Full suite passes.

---

## ⚠️ Common Mistakes

| Mistake | Fix |
|---|---|
| Calling `run_agent()` once and assuming all principals ran | Coordinate principal-specific calls explicitly. |
| Running both investigator and workflow for one IOC | Choose one correct existing path per protocol. |
| Reinvestigating every known IOC | Check existing data and respect refresh intent. |
| Treating missing IOC as benign | Say no matching evidence was found in available data. |
| Reporting success before Neo4j confirms persistence | Re-query final graph state. |

---

## 🤖 Vibe-Coding Prompt

```text
Implement STORY-027 — Existing IOC Check & CTI Investigation Adapter.

First inspect the current repository and the exact existing classes, methods, Pydantic models, API contracts, Neo4j schema, and tests referenced by this story. Do not guess signatures.

Follow the story's files, steps, tests, acceptance criteria, and preservation rules. Prefer additive modules and backward-compatible adapters. Do not modify principal agents, A2A, MPAC, arbitration, ontology, schema, or graph schema.

First return an inspection report and implementation plan. Wait for my approval before editing. After approval, implement only this story, add tests, run story-specific and full regression tests, inspect git diff, and report every changed file and any remaining risk. Do not start the next story.
```
