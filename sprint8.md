# SPRINT 8: CTI Chat Integration, Memory, Grounded Responses & Frontend
## Complete Step-by-Step Execution Guide

| Field | Details |
|---|---|
| **Sprint** | Sprint 8 |
| **Total Story Points** | **23 points** (8 + 5 + 5 + 5) |
| **Stories Included** | `STORY-027`, `STORY-028`, `STORY-029`, `STORY-030` |
| **Sprint Goal** | Connect chat to the existing investigation workflow, add isolated session memory, ground responses in retrieved evidence, and finish the analyst UI. |
| **Estimated Time** | ~22–30 focused engineering hours. |
| **Prerequisite** | Sprint 7 Exit Gate passes. |
| **Master Spec Ref** | Existing `RUNTIME.md`, `prd.md`, `src/agents/workflow.py`, `src/agents/investigator.py`, `src/api/main.py`, and current frontend. |
| **Story Documents** | `story-027.md` through `story-030.md` |

---

## Section 0 — Pre-Flight Checks

```bash
git status --short
PYTHONPATH=. ./venv/bin/pytest -q
```

Inspect the actual public signatures of `run_agent()` and `AutonomousCTIInvestigator` before choosing the integration path. Do not run both paths for one IOC unless the existing runtime explicitly requires it.

## STORY-027 — Existing IOC Check & CTI Investigation Adapter

**Points: 8 | Priority: P1**

See `story-027.md`.

The chatbot checks the graph first, then either returns existing intelligence, asks whether the analyst wants a refresh, or invokes the existing investigation entry point through a thin adapter. The adapter coordinates the required principal calls using existing public interfaces. It must not rewrite agent internals or duplicate A2A/MPAC.

### Gate

```bash
PYTHONPATH=. ./venv/bin/pytest tests/test_chat_investigation_service.py tests/test_agent_workflow.py tests/test_investigator.py -q
PYTHONPATH=. ./venv/bin/pytest -q
```

## STORY-028 — Evidence-Grounded Response & Project Documentation Retrieval

**Points: 5 | Priority: P1**

See `story-028.md`.

The response layer receives typed results from graph tools, investigation, conflicts, provenance, or project-document retrieval. It must distinguish graph facts, external source evidence, stored arbitration decisions, and explanatory text. Project documentation retrieval is kept separate from live CTI retrieval.

### Gate

```bash
PYTHONPATH=. ./venv/bin/pytest tests/test_grounded_response.py tests/test_project_document_retriever.py -q
PYTHONPATH=. ./venv/bin/pytest -q
```

## STORY-029 — Session-Based Conversation Memory

**Points: 5 | Priority: P1**

See `story-029.md`.

Implement a session-store interface first. Use an in-memory test adapter and Redis-backed production adapter. The API's existing `session_id` must be used, with session isolation, TTL, bounded history, and no cross-session leakage.

### Gate

```bash
PYTHONPATH=. ./venv/bin/pytest tests/test_chat_sessions.py -q
PYTHONPATH=. ./venv/bin/pytest -q
```

## STORY-030 — Unified Analyst Frontend & End-to-End Acceptance

**Points: 5 | Priority: P1**

See `story-030.md`.

Update `copilot.html` only after backend paths are verified. Remove keyword-based local fallback responses, display errors honestly, show execution progress and render evidence/provenance and graph data. Preserve existing visualizer integration and suggested prompts.

### Gate

```bash
PYTHONPATH=. ./venv/bin/pytest tests/test_api_endpoints.py tests/test_analyst_copilot.py -q
PYTHONPATH=. ./venv/bin/pytest -q
git diff --check
```

Run manual acceptance scenarios against a test Neo4j database and mocked external CTI providers. Never use destructive tests against the production graph.

---

## Sprint 8 Exit Gate

- [ ] Existing IOC lookup works before a new investigation is started.
- [ ] New IOC investigation calls existing workflow interfaces.
- [ ] A2A and MPAC remain unchanged and are covered by regression tests.
- [ ] Final report is built from post-investigation graph state.
- [ ] Graph and project-document answers are distinguishable.
- [ ] Every factual answer has a traceable result/evidence source.
- [ ] Session memory is isolated and expires.
- [ ] Frontend no longer invents a response when the API fails.
- [ ] Existing UI functions and endpoints remain available.
- [ ] Full test suite passes.
- [ ] All diffs reviewed and committed.

**Chatbot upgrade completion requires all three sprint gates to pass.**
