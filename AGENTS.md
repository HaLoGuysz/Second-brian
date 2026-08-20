# Second Brain Agent Contract

This Obsidian vault is a persistent, source-grounded wiki. The human curates sources and directs inquiry; the agent performs routine summarizing, cross-referencing, filing, and maintenance.

Read `Home.md`, `90 System/Wiki Architecture.md`, `90 System/Schema and Conventions.md`, and `90 System/Workflows.md` before substantial vault work.

## Non-negotiable rules

1. Treat `02 Sources/` as immutable evidence. Never alter or overwrite an ingested source. Add a corrected/new version as a new file.
2. Search before creating. Update a canonical page when the topic already exists; use aliases for alternate names.
3. Preserve provenance. Important factual assertions must link to a source note, original source, or episode with concrete evidence.
4. Distinguish observation, inference, and established fact. Do not inflate confidence or invent citations.
5. Do not silently resolve semantic contradictions. Record both positions in `90 System/Reviews/Contradictions.md` and request human judgment when needed.
6. Supersede; do not erase history. Keep old pages, mark their status, and create bidirectional replacement links.
7. Keep pages connected. Every durable page must link to a MOC or another meaningful page and should be represented in `Index.md`.
8. Use YAML and typed relationships defined in `90 System/Schema and Conventions.md`.
9. Screen captures for credentials, secrets, PII, and private scope before compiling or sharing them.
10. Append material operations to `Log.md`; never rewrite prior log entries.

## Default operation

When asked to ingest, query, crystallize, or lint, follow `90 System/Workflows.md`. Make safe, deterministic maintenance fixes directly. For uncertain semantic changes, present evidence and preserve ambiguity.

## Completion standard

Before finishing a material write: validate wikilinks and frontmatter, update affected MOCs and `Index.md`, record unresolved review items, and append one concise log entry.

