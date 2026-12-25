---
status: accepted
area: process
scope: estate
---

# Design documents

Design documents explain how things work, in files of at most 2,500 words of prose, one per subject past that, with a marker on design not yet built, rather than one unbounded `design.md`.
Agents read only the subject they need and can tell built from planned.
The cost is splitting today's long documents.

## Decision

- Records own why and specs own what must hold; design never restates or overrides either.
  Coverage tables, glossaries, and open questions leave it, and normative properties become requirements.
- Design lives in `docs/design.md` until it passes 2,500 words of prose, code and diagrams aside; then it moves to `docs/design/<subject>.md`, named for the decision topic or spec it explains, with an index `tend` generates.
- Each file's frontmatter has `status: built | partly-built | planned`, `decisions:`, and `specs:`.
- Design not built yet opens with `> **Target design, not built:** #N.`, naming the issue that builds it.

## Options considered

- **Bounded files per subject, with a not-built marker (chosen):** agents load what they need, and planned design is marked.
- **One `design.md` per repository:** grows without bound, with built and planned mixed.
- **No design documents:** how things work is left to the code.

## Consequences

- `tend` checks the size, the frontmatter, the index, and that each marker names an issue; `walk` reports a marker whose issue is closed.
- Long design documents split in their repositories' adoption issues.

## History

- 2026-12-21: first recorded, with Malefica's marker (#22, [malefica-mcp#183](https://github.com/vixygrey/malefica-mcp/issues/183)).
- 2026-12-25: design frontmatter names `specs:` rather than `areas:`, because [specs](specs.md) renames requirement areas (#27); [the old text](https://github.com/vixygrey/muniment/blob/a7947a4e09eb810c44476471fd4f1d6d1fdd019b/docs/decisions/design-documents.md).
