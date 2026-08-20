---
type: system
status: active
created: 2026-08-20
updated: 2026-08-20
---

# Schema and Conventions

## Required frontmatter

Every compiled page has:

```yaml
type: concept | entity | project | decision | claim | episode | procedure | output | source-note | map | system
status: seed | active | needs-review | disputed | superseded | archived
created: YYYY-MM-DD
updated: YYYY-MM-DD
```

Add when useful:

```yaml
aliases: []
tags: []
confidence: low | medium | high
source_count: 0
last_confirmed: YYYY-MM-DD
review_after: YYYY-MM-DD
supersedes: "[[Older page]]"
superseded_by: "[[Newer page]]"
scope: private | shared
```

## Confidence

- `high`: multiple independent, authoritative sources or direct primary evidence; no unresolved contradiction.
- `medium`: one strong source or several weaker sources; plausible but incomplete.
- `low`: tentative observation, indirect evidence, or unresolved conflict.

Confidence belongs on claims and claim-heavy pages. Explain the basis in prose and cite sources. Do not invent numeric precision.

## Typed relationships

Write important edges as inline fields so they remain human-readable and Dataview-compatible:

```text
uses:: [[Entity]]
depends_on:: [[Entity]]
owned_by:: [[Person]]
part_of:: [[Project]]
supports:: [[Claim]]
contradicts:: [[Claim]]
derived_from:: [[Source note]]
supersedes:: [[Decision]]
caused:: [[Event]]
fixed_by:: [[Decision]]
```

Only assert a typed edge when the relationship is supported. Ordinary contextual links can remain plain `[[wikilinks]]`.

## Naming

- Use natural-language singular titles: `Active recall`, not `concept-active-recall`.
- Use `YYYY-MM-DD — Title` for episodes.
- Use `YYYY-MM-DD — Decision title` for decisions.
- Use exact source titles for source notes and preserve the source file separately.
- Prefer one canonical page and aliases over duplicates.

## Source citations

For local evidence, link the source note or file. For web evidence, use a descriptive Markdown link. Include page, section, timestamp, or quotation locator when available. Never cite an unsaved chat as durable evidence; crystallize it into an episode first.

## Page quality bar

A durable page should answer: what is it, why does it matter, what supports it, how does it connect, what is uncertain, and when was it last checked?

