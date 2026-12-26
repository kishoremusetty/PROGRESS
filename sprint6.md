# SPRINT 6: Chatbot Foundation, Orchestration & Intent Understanding
## Complete Step-by-Step Execution Guide

| Field | Details |
|---|---|
| **Sprint** | Sprint 6 |
| **Total Story Points** | **20 points** (4 stories × 5 points) |
| **Stories Included** | `STORY-019`, `STORY-020`, `STORY-021`, `STORY-022` |
| **Sprint Goal** | Stabilize the current analyst chat path, introduce an additive orchestrator, and reliably identify user intent and IOCs. |
| **Estimated Time** | ~16–22 focused engineering hours; adjust after repository inspection. |
| **Prerequisite** | Existing Sprint 1–5 implementation is available. Clean Git working tree or all current changes committed/stashed. |
| **Master Spec Ref** | Existing `prd.md`, `autonomoustechspec.md`, `RUNTIME.md`, and current analyst source. |
| **Story Documents** | `story-019.md` through `story-022.md` |

---

## HOW TO USE THIS GUIDE

Every story has:

- WHY & architectural constraints.
- Exact repository files to inspect/create/change.
- Step-by-step implementation.
- Story-specific tests.
- A `⛔ GATE` that must pass before continuing.
- A checklist and common mistakes.

**Sequential testing rule:** Do not start the next story until the current story-specific tests and full regression suite pass.

## Section 0 — Pre-Flight Checks

### Check 0.1 — Confirm repository root

```bash
pwd
git status --short
git branch --show-current
```

Must be at the root containing `src/`, `tests/`, `copilot.html`, and `requirements.txt`.

### Check 0.2 — Create feature branch

```bash
git switch -c feature/progress-chatbot-v2
```

If the branch already exists, switch to it instead of creating it again.

### Check 0.3 — Capture baseline commit and tests

```bash
git rev-parse HEAD
PYTHONPATH=. ./venv/bin/pytest -q
```

Record the exact baseline commit and exact pass/fail/skip count in `docs/chatbot-upgrade-baseline.md` or the sprint execution notes. Do not assume an expected test count from an older sprint document.

### Check 0.4 — Inspect current chatbot implementation

```bash
sed -n '1,260p' src/api/analyst_routes.py
sed -n '1,300p' src/analyst/copilot.py
sed -n '1,240p' src/api/main.py
sed -n '1,240p' src/analyst/cypher_generator.py
```

Also inspect the relevant tests before editing.

### Check 0.5 — Confirm no protected component is in the planned diff

Protected by default:

```text
src/agents/
src/a2a/
src/coordination/
src/irs/
src/ontology/
src/schemas/
src/mcp/
src/mcp_servers/
```

A story may read these modules and call their public interfaces. It must not modify them unless a separate, explicitly approved compatibility defect is demonstrated.

---

## STORY-019 — Analyst Chat Reliability & Failure Semantics

**Points: 5 | Priority: P0**

See `story-019.md` for the complete implementation guide.

### Sprint task sequence

1. Trace the existing `/api/v1/analyst/chat` request from FastAPI route to `AnalystCopilot.chat()`.
2. Identify current initialization, timeout, and exception behavior.
3. Add clear service-readiness and error semantics without changing the response contract unexpectedly.
4. Make the UI show a visible backend error instead of silently presenting a fabricated local answer.
5. Preserve the frontend fallback until backend verification is complete; remove it only in the dedicated UI story after tests prove the API path works.

### Gate

```bash
PYTHONPATH=. ./venv/bin/pytest tests/test_analyst_copilot.py tests/test_api_endpoints.py -q
PYTHONPATH=. ./venv/bin/pytest -q
git diff --check
```

All tests must pass, or any pre-existing baseline failures must be unchanged and documented.

---

## STORY-020 — Backward-Compatible Chat Orchestrator

**Points: 5 | Priority: P0**

See `story-020.md`.

### Sprint task sequence

1. Inspect `AnalystCopilot` constructor and `chat()` signature.
2. Add `src/analyst/chat_orchestrator.py`.
3. Initially delegate to the existing copilot; do not duplicate classification, Cypher generation, validation, retrieval, or synthesis.
4. Add a typed orchestration result or return the existing `CopilotResponse` through a thin adapter.
5. Initialize/reuse the orchestrator through FastAPI application state using the existing lifespan pattern.
6. Update the existing chat route minimally and preserve response fields.

### Gate

```bash
PYTHONPATH=. ./venv/bin/pytest tests/test_analyst_copilot.py tests/test_api_endpoints.py -q
PYTHONPATH=. ./venv/bin/pytest -q
```

---

## STORY-021 — Hybrid Intent Router

**Points: 5 | Priority: P0**

See `story-021.md`.

### Sprint task sequence

1. Inspect the existing `IntentClassification` model and `CypherGenerator.classify_intent()`.
2. Define a normalized router result without deleting the existing intent model.
3. Support: `cti_investigation`, `graph_query`, `graph_exploration`, `dispute_analysis`, `project_knowledge`, and `conversation`.
4. Use deterministic signals for clear IOCs and obvious commands; use the configured LLM for ambiguous natural-language intent.
5. Add confidence, clarification, and reason fields.
6. Keep existing intent modes mappable during migration.

### Gate

```bash
PYTHONPATH=. ./venv/bin/pytest tests/test_chat_intent_router.py tests/test_analyst_copilot.py -q
PYTHONPATH=. ./venv/bin/pytest -q
```

---

## STORY-022 — IOC Extraction, Validation & Normalization

**Points: 5 | Priority: P0**

See `story-022.md`.

### Sprint task sequence

1. Inspect the existing IOC regular expressions in `src/graphrag/retriever.py`.
2. Extract reusable parsing into an additive module `src/analyst/ioc_parser.py`; avoid maintaining conflicting duplicate regexes.
3. Support IPv4, domain, URL, MD5, SHA1, and SHA256.
4. Return typed IOC candidates with original value, normalized value, and source span where feasible.
5. Validate candidates; avoid extracting a URL's hostname twice unless the parser contract explicitly asks for both.
6. Support multiple indicators in one user message.

### Gate

```bash
PYTHONPATH=. ./venv/bin/pytest tests/test_ioc_parser.py -q
PYTHONPATH=. ./venv/bin/pytest -q
```

---

## Sprint 6 Exit Gate

All of the following must be true:

- [ ] Baseline test result is recorded.
- [ ] US-019 reliability tests pass.
- [ ] US-020 orchestrator delegates to existing copilot behavior.
- [ ] US-021 intent routes are deterministic/testable.
- [ ] US-022 IOC extraction is validated and deduplicated.
- [ ] Full test suite passes with no new regression.
- [ ] Protected directories have no unintended modifications.
- [ ] Git diff reviewed and story commits created.

**Do not start Sprint 7 until this gate passes.**
