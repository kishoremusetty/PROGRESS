# ProGRESS Chatbot Upgrade — Story & Sprint Pack

## Purpose

This pack defines an additive implementation plan for upgrading the existing ProGRESS analyst chatbot. It follows the structure and execution style of the supplied `STORY-008 – MCP Tool Adapters` guide: prerequisites, purpose, files, concepts, implementation steps, tests, gates, checklists, and common mistakes.

The existing repository already contains a working set of components that must be reused:

- `src/analyst/copilot.py` — `AnalystCopilot`, `CopilotResponse`, intent → Cypher → Neo4j → provenance → synthesis flow.
- `src/analyst/cypher_generator.py` — intent classification and NL-to-Cypher generation.
- `src/analyst/ast_validator.py` — Cypher validation.
- `src/graphrag/retriever.py` — entity extraction, neighborhood retrieval, conflict listing, and provenance lookup.
- `src/api/analyst_routes.py` — `/api/v1/analyst/chat`, suggested prompts, and live graph route.
- `src/api/main.py` — FastAPI lifespan, Neo4j/lock-manager initialization, agent endpoints, GraphRAG endpoints, and router mounting.
- `src/agents/workflow.py` and `src/agents/investigator.py` — existing investigation entry points.
- Existing A2A, MCP, MPAC, arbitration, ontology, schema, and Neo4j components.

## Important findings from the current repository

1. `AnalystCopilot.chat()` already classifies intent, generates Cypher, validates it, queries Neo4j, hydrates provenance/conflicts, synthesizes an answer, and has a GraphRAG fallback. Do not build a second copilot pipeline.
2. `analyst_chat()` currently constructs `AnalystCopilot` for each request. The `session_id` is accepted by `ChatRequest` but is not currently used for conversational memory.
3. `GraphRAGRetriever` supports entity extraction, neighborhood retrieval, `list_conflicts()`, and `provenance()`. Its natural-language `retrieve()` path requires an extractable entity; it is not a general graph analytics engine.
4. `src/api/main.py` already exposes graph query, neighborhood, conflicts, provenance, agent processing, and live graph endpoints. Reuse these capabilities where appropriate.
5. `copilot.html` contains a 15-second request timeout and a local keyword-based fallback response path. Remove that fallback only after backend reliability is proven.
6. `CypherGenerator.generate()` currently returns a generic graph-distribution Cypher fallback after generation retries fail. The chatbot must distinguish generation failure from a valid answer to the user's question.

## Non-negotiable preservation rules

- Do not rewrite principal CTI agents.
- Do not alter A2A message contracts or peer-verification behavior.
- Do not change MPAC, lock management, Bayesian arbitration, or conflict-resolution algorithms.
- Do not change existing Neo4j labels, relationship types, or schema.
- Do not remove or rename existing API endpoints or response fields.
- Do not replace `AnalystCopilot` or `GraphRAGRetriever`; extend them through adapters or additive methods.
- Do not allow unrestricted LLM-generated Cypher to execute.
- Do not claim that an investigation succeeded until the existing workflow reports its result and the final graph state has been checked.
- Do not commit API keys, `.env`, generated data, or local database credentials.

## Story numbering

The repository already uses `STORY-001` through `STORY-018`. This chatbot upgrade continues with `STORY-019` through `STORY-030`.

## Sprint overview

| Sprint | Goal | Stories | Points |
|---|---|---|---:|
| Sprint 6 | Stabilize and orchestrate the chatbot; add deterministic intent and IOC parsing | 019–022 | 20 |
| Sprint 7 | Build general Knowledge Graph intelligence with safe query execution | 023–026 | 23 |
| Sprint 8 | Integrate CTI investigation, session memory, grounded responses, and UI | 027–030 | 23 |
| **Total** | **Chatbot upgrade** | **12 stories** | **66** |

Story points are planning estimates, not measured delivery guarantees. The existing repository's test count is not assumed; Sprint 6 records the actual baseline and every later gate requires the complete suite to remain green.

## How to use this pack with a vibe-coding agent

For each story:

1. Open the repository at its root.
2. Create/use the dedicated branch `feature/progress-chatbot-v2`.
3. Give the coding agent the master preservation rules from this README.
4. Paste only the selected story document into Agent mode.
5. Ask the agent to inspect and propose a plan first.
6. Approve the plan before it edits files.
7. Require tests, a Git diff review, and the story gate.
8. Do not start the next story until the current story gate passes.

## Recommended Git workflow

```bash
git status
git switch -c feature/progress-chatbot-v2
git rev-parse HEAD
```

Record the baseline test result:

```bash
PYTHONPATH=. ./venv/bin/pytest -q
```

After each story:

```bash
PYTHONPATH=. ./venv/bin/pytest -q
git diff --check
git status --short
git diff --stat
git diff
```

Commit one completed story at a time:

```bash
git add <reviewed-files-only>
git commit -m "feat(chatbot): complete STORY-019"
```

Never use `git add .` without inspecting the working tree.

## Master vibe-coding instruction

```text
You are implementing the ProGRESS chatbot upgrade in an existing research repository.

Read the selected STORY document completely before coding. Inspect the actual repository and verify every referenced class, method, model, route, and schema. Do not guess signatures.

Preserve all existing functionality. Do not rewrite principal agents, A2A, MCP, MPAC, arbitration, ontology, Neo4j schema, or existing API contracts. Prefer new modules and backward-compatible adapters. If an existing critical file must change, explain the exact reason and smallest safe change before editing it.

Implement only the selected story. Add tests for the new behavior. Run the story-specific tests and the full existing test suite. Inspect the Git diff and report every modified/created file.

Do not fabricate graph results, threat intelligence, provenance, or successful execution status. Do not expose unrestricted Cypher execution to the LLM. Do not proceed to another story until this story's gate passes.

First response: repository inspection findings, proposed files, implementation plan, risks, and tests. Do not edit code until I approve.
```
