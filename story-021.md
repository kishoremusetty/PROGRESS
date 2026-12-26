# STORY-021 — Hybrid Intent Router

> **Prerequisite:** STORY-020 passes.
>
> **Preservation gate:** Do not modify principal agents, A2A contracts, MPAC, arbitration algorithms, ontology, schema models, or Neo4j schema as part of this story.

---

## 🎯 What You Are Building

Add a normalized routing layer for the six chatbot intents: CTI investigation, graph query, graph exploration, dispute analysis, project knowledge, and conversation. The repository already has `IntentClassification` and `CypherGenerator.classify_intent()` with existing modes (`entity_deep_dive`, `multi_hop`, `dispute_audit`, `landscape`, `project_architecture`). Map these modes instead of deleting or replacing them.

| Field | Details |
|---|---|
| **Story** | STORY-021 |
| **Story Points** | 5 |
| **Priority** | P0 |
| **Sprint** | 6 |
| **Dependencies** | STORY-020 passes. |

---

## 📂 Files You Will Create / Modify

### Create

- `src/analyst/intent_router.py`
- `tests/test_chat_intent_router.py`

### Modify only if required

- `src/analyst/cypher_generator.py` — avoid changing existing classifier unless a compatibility adapter cannot map its output.
- `src/analyst/chat_orchestrator.py` — call router before selecting a capability, behind a feature flag during rollout.

**Important:** The coding agent must inspect the actual repository signatures and tests before changing an existing file. Do not create a duplicate implementation if an equivalent helper already exists.

---

## 🧠 Key Concepts (Read First)

- Intent is the requested operation, not simply the presence of an IOC.
- An IOC in a question can be a graph lookup, investigation request, or dispute query depending on wording.
- Use deterministic rules for unambiguous cases and existing LLM classification for ambiguous natural language.
- A normalized intent model should include intent, confidence, extracted entities, clarification flag, and reason.
- Preserve old intent mode strings at the API boundary if clients depend on them.

---

## 🛠️ Step-by-Step Implementation

### Step 1 — Inspect existing intent model

Read `IntentClassification` and current classifier prompt. List all current modes and current tests.

### Step 2 — Define normalized intent model

Create a Pydantic model and enum in the new router module. Include a mapping table from existing modes to normalized intents.

### Step 3 — Add deterministic routing hints

Use IOC parser results (STORY-022 may be implemented immediately after this story) and wording cues. Do not route every message containing an IP to investigation: “what do we know about this IP?” can be a graph query.

### Step 4 — Use the existing LLM classifier as fallback

Call `CypherGenerator.classify_intent()` through its current contract for ambiguous questions. Convert the result to normalized intent. Do not create another LLM client.

### Step 5 — Add confidence and clarification

Low-confidence or ambiguous requests should return a clarification-needed result rather than launching an investigation or executing an arbitrary graph query.

### Step 6 — Integrate behind a feature flag

Keep the old route behavior available until routing tests demonstrate parity for existing prompts.

---

## 🧪 Tests to Write

- Each of six intents has deterministic test cases.
- Existing five modes map correctly.
- IOC presence alone does not force CTI investigation.
- Ambiguous questions request clarification.
- LLM classification failure is controlled.
- No new API key or second LLM factory is introduced.

---

## ⛔ GATE — Run and Verify

```bash
PYTHONPATH=. ./venv/bin/pytest tests/test_chat_intent_router.py tests/test_analyst_copilot.py -q
PYTHONPATH=. ./venv/bin/pytest -q
```

**Pass condition:** Story-specific tests and the full regression suite pass. Record the actual test counts; do not copy historical counts from older sprint documents.

---

## ✅ Checklist Before Moving to the Next Story

- [ ] Existing intent model inspected.
- [ ] New normalized model created.
- [ ] Existing modes mapped.
- [ ] Ambiguous intent handled.
- [ ] Tests cover IOC and non-IOC questions.
- [ ] Full suite passes.

---

## ⚠️ Common Mistakes

| Mistake | Fix |
|---|---|
| Treating every IOC as a request to investigate | Interpret the whole question and context. |
| Replacing old intent values | Add a compatibility mapping. |
| Calling a new LLM provider directly | Reuse `get_chat_llm` / existing classifier. |
| Making routing depend only on keywords | Use structured classification and confidence. |

---

## 🤖 Vibe-Coding Prompt

```text
Implement STORY-021 — Hybrid Intent Router.

First inspect the current repository and the exact existing classes, methods, Pydantic models, API contracts, Neo4j schema, and tests referenced by this story. Do not guess signatures.

Follow the story's files, steps, tests, acceptance criteria, and preservation rules. Prefer additive modules and backward-compatible adapters. Do not modify principal agents, A2A, MPAC, arbitration, ontology, schema, or graph schema.

First return an inspection report and implementation plan. Wait for my approval before editing. After approval, implement only this story, add tests, run story-specific and full regression tests, inspect git diff, and report every changed file and any remaining risk. Do not start the next story.
```
