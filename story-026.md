# STORY-026 — Safe Natural-Language Graph Query Execution

> **Prerequisite:** STORY-023 and STORY-024 pass; current `CypherValidator` tests pass.
>
> **Preservation gate:** Do not modify principal agents, A2A contracts, MPAC, arbitration algorithms, ontology, schema models, or Neo4j schema as part of this story.

---

## 🎯 What You Are Building

Allow the chatbot to answer supported natural-language graph questions using the existing `CypherGenerator` and `CypherValidator`, while making generation failures explicit and execution safe. The current generator returns a generic node-distribution query after retries fail; that fallback can look like a successful answer to an unrelated question. This story corrects that semantic problem.

| Field | Details |
|---|---|
| **Story** | STORY-026 |
| **Story Points** | 5 |
| **Priority** | P0 |
| **Sprint** | 7 |
| **Dependencies** | STORY-023 and STORY-024 pass; current `CypherValidator` tests pass. |

---

## 📂 Files You Will Create / Modify

### Create

- `tests/test_safe_graph_query.py`
- Optional typed status model in `src/analyst/cypher_generator.py` only if needed.

### Modify only if required

- `src/analyst/cypher_generator.py` — add explicit generation status/error outcome; preserve existing fields and call compatibility.
- `src/analyst/ast_validator.py` — only if validator gaps are demonstrated by tests.
- `src/analyst/chat_orchestrator.py` — invoke safe query service.

**Important:** The coding agent must inspect the actual repository signatures and tests before changing an existing file. Do not create a duplicate implementation if an equivalent helper already exists.

---

## 🧠 Key Concepts (Read First)

- Generated Cypher is untrusted until validated.
- Read-only allowlisting is stronger than checking for a few forbidden keywords.
- User values must be passed as parameters.
- Query result size, execution time, and traversal depth must be bounded.
- A generation failure must not execute a generic unrelated query.
- The Neo4j client is an internal service; never expose arbitrary `client.run(cypher)` as an LLM-callable tool.

---

## 🛠️ Step-by-Step Implementation

### Step 1 — Inspect generator and validator

Read `GeneratedCypher`, `CypherGenerator.generate()`, `CypherValidator.validate()`, and all existing tests.

### Step 2 — Define explicit outcome

Represent success, validation rejection, provider failure, and retry exhaustion separately. Preserve current result fields so existing consumers are not broken.

### Step 3 — Remove misleading success fallback

When generation retries fail, return a typed failure or raise a documented domain exception. Do not run the generic distribution query as if it answered the user's question. If a generic graph summary is desired, expose it as the separate deterministic STORY-023 tool.

### Step 4 — Strengthen execution boundary

Validate query read-only status, schema allowlist, parameter use, limits, and timeout. Do not allow schema writes, APOC procedures, arbitrary procedure calls, or multi-statement execution.

### Step 5 — Execute only validated queries

The execution service accepts a validated query object, not raw LLM text. Pass parameters separately.

### Step 6 — Add negative tests

Test write query rejection, unsafe procedure rejection, invalid label/relationship, timeout, empty result, provider failure, and exhausted retries.

---

## 🧪 Tests to Write

- Valid read-only query executes.
- CREATE/MERGE/DELETE/SET/REMOVE/LOAD CSV and unsafe procedures are rejected according to validator policy.
- Invalid schema references are rejected.
- Parameters are passed separately.
- Result limits and timeouts apply.
- Retry exhaustion is an explicit failure.
- No unrelated fallback query executes.
- Existing generator/validator tests pass.

---

## ⛔ GATE — Run and Verify

```bash
PYTHONPATH=. ./venv/bin/pytest tests/test_safe_graph_query.py tests/test_ast_validator.py tests/test_analyst_copilot.py -q
PYTHONPATH=. ./venv/bin/pytest -q
```

**Pass condition:** Story-specific tests and the full regression suite pass. Record the actual test counts; do not copy historical counts from older sprint documents.

---

## ✅ Checklist Before Moving to the Next Story

- [ ] Generation status explicit.
- [ ] Misleading generic fallback removed from the failure path.
- [ ] Read-only validation enforced.
- [ ] Parameterized execution used.
- [ ] Time/result bounds tested.
- [ ] Existing generator API compatibility retained.
- [ ] Full suite passes.

---

## ⚠️ Common Mistakes

| Mistake | Fix |
|---|---|
| Returning generic graph distribution after unrelated generation failure | Return a failure outcome; use analytics tools for summary questions. |
| Blocking only `DELETE` and `CREATE` | Use AST/schema validation and an explicit read-only policy. |
| Letting LLM pass arbitrary query to Neo4j | LLM selects a tool; trusted service validates and executes. |
| Breaking old `GeneratedCypher` consumers | Add fields with defaults or a compatibility adapter. |

---

## 🤖 Vibe-Coding Prompt

```text
Implement STORY-026 — Safe Natural-Language Graph Query Execution.

First inspect the current repository and the exact existing classes, methods, Pydantic models, API contracts, Neo4j schema, and tests referenced by this story. Do not guess signatures.

Follow the story's files, steps, tests, acceptance criteria, and preservation rules. Prefer additive modules and backward-compatible adapters. Do not modify principal agents, A2A, MPAC, arbitration, ontology, schema, or graph schema.

First return an inspection report and implementation plan. Wait for my approval before editing. After approval, implement only this story, add tests, run story-specific and full regression tests, inspect git diff, and report every changed file and any remaining risk. Do not start the next story.
```
