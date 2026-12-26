# STORY-022 — IOC Extraction, Validation & Normalization

> **Prerequisite:** STORY-021 passes; inspect existing regexes in `src/graphrag/retriever.py` before implementation.
>
> **Preservation gate:** Do not modify principal agents, A2A contracts, MPAC, arbitration algorithms, ontology, schema models, or Neo4j schema as part of this story.

---

## 🎯 What You Are Building

Create a reusable IOC parser for IPv4, domain, URL, MD5, SHA1, and SHA256. The existing GraphRAG retriever already contains extraction regexes and logic. Reuse or centralize these carefully; do not introduce a second inconsistent parser.

| Field | Details |
|---|---|
| **Story** | STORY-022 |
| **Story Points** | 5 |
| **Priority** | P0 |
| **Sprint** | 6 |
| **Dependencies** | STORY-021 passes; inspect existing regexes in `src/graphrag/retriever.py` before implementation. |

---

## 📂 Files You Will Create / Modify

### Create

- `src/analyst/ioc_parser.py`
- `tests/test_ioc_parser.py`

### Modify only if required

- `src/graphrag/retriever.py` — only if shared regexes are extracted into a neutral utility and compatibility is preserved.
- `src/analyst/intent_router.py` — consume parser output.

**Important:** The coding agent must inspect the actual repository signatures and tests before changing an existing file. Do not create a duplicate implementation if an equivalent helper already exists.

---

## 🧠 Key Concepts (Read First)

- Candidate extraction and validation are separate.
- Preserve original input and normalized value.
- URLs contain hostnames; do not accidentally return both as separate IOCs unless the use case explicitly wants nested extraction.
- Domain validation must avoid treating ordinary words and email fragments as domains.
- Multiple indicators must be deduplicated without losing source spans.
- IPv6 support is not part of this story unless separately approved.

---

## 🛠️ Step-by-Step Implementation

### Step 1 — Inventory current extraction behavior

Read `_IPV4`, `_URL`, `_SHA256`, `_SHA1`, `_MD5`, `_DOMAIN`, and `GraphRAGRetriever.extract_entity()`.

### Step 2 — Define parser output

Return a list of typed IOC candidates with `ioc_type`, `original_value`, `normalized_value`, and optional start/end offsets.

### Step 3 — Reuse current patterns

Move patterns only if doing so will not break imports or tests. Otherwise import shared patterns from the existing module temporarily and plan a later refactor.

### Step 4 — Validate candidates

Use standard-library IP address validation for IPv4; validate hash lengths/hex characters; validate domain and URL structure. Normalize case where appropriate, but preserve original value.

### Step 5 — Handle duplicates and nested URL hostnames

Deduplicate exact normalized IOC/type pairs. Define whether a URL's hostname is also emitted; default to URL-only unless the caller requests host extraction.

### Step 6 — Integrate with intent routing

Pass parser results to the router as context, not as the sole determinant of intent.

---

## 🧪 Tests to Write

- Valid IPv4 and invalid IPv4 cases.
- URL extraction and punctuation trimming.
- Domain extraction without ordinary-word false positives.
- MD5/SHA1/SHA256 valid and invalid lengths.
- Multiple IOC extraction.
- Duplicate suppression.
- URL hostname behavior.
- Existing GraphRAG extraction tests remain green.

---

## ⛔ GATE — Run and Verify

```bash
PYTHONPATH=. ./venv/bin/pytest tests/test_ioc_parser.py tests/test_graphrag_retriever.py -q
PYTHONPATH=. ./venv/bin/pytest -q
```

**Pass condition:** Story-specific tests and the full regression suite pass. Record the actual test counts; do not copy historical counts from older sprint documents.

---

## ✅ Checklist Before Moving to the Next Story

- [ ] Existing regex behavior inspected.
- [ ] Parser output is typed.
- [ ] Validation is separate from extraction.
- [ ] Multiple IOCs and duplicates tested.
- [ ] Existing retriever behavior preserved.
- [ ] Full suite passes.

---

## ⚠️ Common Mistakes

| Mistake | Fix |
|---|---|
| Regex-only validation of IPv4 | Use `ipaddress.ip_address()` after extraction. |
| Treating URL host as a second IOC unintentionally | Define explicit nested extraction behavior. |
| Lowercasing original value | Keep original and normalized values separately. |
| Breaking private regex imports | Preserve compatibility or migrate imports with tests. |

---

## 🤖 Vibe-Coding Prompt

```text
Implement STORY-022 — IOC Extraction, Validation & Normalization.

First inspect the current repository and the exact existing classes, methods, Pydantic models, API contracts, Neo4j schema, and tests referenced by this story. Do not guess signatures.

Follow the story's files, steps, tests, acceptance criteria, and preservation rules. Prefer additive modules and backward-compatible adapters. Do not modify principal agents, A2A, MPAC, arbitration, ontology, schema, or graph schema.

First return an inspection report and implementation plan. Wait for my approval before editing. After approval, implement only this story, add tests, run story-specific and full regression tests, inspect git diff, and report every changed file and any remaining risk. Do not start the next story.
```
