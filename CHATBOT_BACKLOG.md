# ProGRESS Chatbot Upgrade — Product Backlog

## Product goal

Upgrade the existing NL-GraphRAG analyst copilot into one interface with three capabilities:

1. **CTI Investigation** — inspect existing IOC intelligence and invoke the existing investigation runtime when required.
2. **Knowledge Graph Intelligence** — answer entity, graph-wide, multi-hop, conflict, and provenance questions from Neo4j.
3. **Project Intelligence** — answer architecture and implementation questions from approved project documentation.

## User stories

| ID | Story | Sprint | Points | Priority | Depends on |
|---|---|---:|---:|---|---|
| STORY-019 | Analyst Chat Reliability & Failure Semantics | 6 | 5 | P0 | Existing code baseline |
| STORY-020 | Backward-Compatible Chat Orchestrator | 6 | 5 | P0 | 019 |
| STORY-021 | Hybrid Intent Router | 6 | 5 | P0 | 020 |
| STORY-022 | IOC Extraction, Validation & Normalization | 6 | 5 | P0 | 021 |
| STORY-023 | Deterministic Graph Analytics Tools | 7 | 5 | P0 | Sprint 6 |
| STORY-024 | Entity Search & Multi-Hop Graph Exploration | 7 | 8 | P0 | 023 |
| STORY-025 | Conflict & Provenance Intelligence Tools | 7 | 5 | P0 | 024 |
| STORY-026 | Safe Natural-Language Graph Query Execution | 7 | 5 | P0 | 023–025 |
| STORY-027 | Existing IOC Check & CTI Investigation Adapter | 8 | 8 | P1 | Sprint 7 |
| STORY-028 | Evidence-Grounded Response & Project Documentation Retrieval | 8 | 5 | P1 | 023–027 interfaces |
| STORY-029 | Session-Based Conversation Memory | 8 | 5 | P1 | 020, 028 |
| STORY-030 | Unified Analyst Frontend & End-to-End Acceptance | 8 | 5 | P1 | 019–029 |

## Definition of Done for every story

- Implementation follows the selected story.
- New behavior has tests.
- Existing behavior remains backward compatible.
- Story-specific tests pass.
- Full repository test suite passes, or pre-existing baseline failures are unchanged and documented.
- No protected subsystem is modified without explicit approval.
- Git diff is reviewed.
- Documentation and configuration are updated if required.
- No secrets are committed.
- Failure and empty-result behavior are distinct.

## Acceptance test matrix

| Analyst question/action | Expected route | Expected behavior |
|---|---|---|
| “Investigate 185.220.101.5” | CTI investigation | Check graph, then invoke existing investigation runtime if required |
| “Tell me about Vidar” | Entity/GraphRAG | Retrieve actual entity and relationships |
| “How many IP nodes exist?” | Graph analytics | Parameter-free deterministic aggregate from Neo4j |
| “Which malware has most C2 infrastructure?” | Graph analytics | Query actual supported relationship pattern |
| “Show unresolved conflicts” | Conflict tools | Retrieve actual conflicts and decisions |
| “Why was this claim rejected?” | Provenance/dispute | Trace claim, conflict, decision, and evidence |
| “Explain MPAC” | Project documents | Retrieve approved documentation and cite source |
| “What did you find about that IP?” | Session + graph | Resolve prior entity reference and re-query Neo4j |
| Neo4j unavailable | Error path | Clear service error; no fabricated answer |
| LLM unavailable | Controlled fallback/error | Use deterministic tool where possible or report failure |

## Vibe-coding delivery policy

Implement one story per coding-agent task. The agent must inspect first, plan, wait for approval, implement, test, and report the Git diff. Do not ask it to implement the entire backlog in one prompt.
