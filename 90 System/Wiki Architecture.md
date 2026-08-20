---
type: system
status: active
created: 2026-08-20
updated: 2026-08-20
---

# Wiki Architecture

The vault separates evidence from interpretation and moves knowledge through increasingly durable layers.

```text
01 Inbox (working memory)
        ↓ process
02 Sources (immutable evidence) → 03 Episodes (what happened)
        ↓ compile                   ↓ consolidate
04 Wiki (durable semantic knowledge)
        ↓ repeated practice
05 Procedures (how to act)
        ↓ answer/build
06 Outputs (audience-specific artifacts)
```

## Design principles

1. Sources are preserved; wiki pages are revised.
2. Important claims cite their evidence.
3. Pages are readable prose plus explicit typed links.
4. New evidence updates existing pages before creating duplicates.
5. Contradictions are surfaced for human review, not silently resolved.
6. Superseded knowledge remains available and points to its replacement.
7. Recency affects review priority, not truth. Old decisions and failures remain valuable.
8. The index serves humans at small scale. Beyond a few hundred pages, add local hybrid search plus graph traversal.

## Folder contract

| Folder | Owner | Mutability | Contents |
|---|---|---|---|
| `01 Inbox` | Human + agent | Temporary | Captures and unprocessed observations |
| `02 Sources` | Human | Immutable after ingest | Original documents and assets |
| `03 Episodes` | Agent | Revisable | Sessions, meetings, events, source digests |
| `04 Wiki` | Agent | Revisable | Entities, concepts, claims, projects, decisions |
| `05 Procedures` | Human + agent | Revisable | Tested workflows and playbooks |
| `06 Outputs` | Human + agent | Revisable | Briefs, comparisons, reports, exports |
| `90 System` | Human + agent | Controlled | Schema, templates, reviews, operations |
| `99 Archive` | Human + agent | Append-oriented | Inactive material retained for history |

## Scaling path

- Phase 1: Markdown, wikilinks, maps, index, log, and manual reviews.
- Phase 2: Dataview dashboards and deterministic linting.
- Phase 3: BM25 + vector retrieval + graph traversal, fused and evaluated.
- Phase 4: Event-driven ingest, crystallization, and multi-agent coordination with audit and rollback.

