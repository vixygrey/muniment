---
status: accepted
area: process
scope: estate
---

# Requirement IDs

A requirement's ID keeps one meaning for good: a removed requirement is retired with a History line, and its number is never reused, rather than deleted and renumbered.
Threat models, test vectors, pull requests, and release notes can cite an ID safely.
The cost is gaps in the numbering, and a History section to keep.

## Decision

- A spec's `## History` follows [record-format](record-format.md)'s line format, outside the spec's word count.
- A line is needed when a requirement is added, retired, or changed in meaning, not for wording.
- A removed requirement is retired: `YYYY-MM-DD: retired VAULT-7, because <why> (#n); [the old text](<link>).`, with `now CHAIN-3` as the reason when it moved.
- IDs are never reused or renumbered; a new requirement takes the next number above the highest ever used.
- A split spec's new file takes its own prefix and its share of `paths`, and each requirement that moves is retired with a pointer.
- Threat IDs follow the same rules ([threat-model](threat-model.md)).

## Options considered

- **Retire with a History line (chosen):** every citation stays true.
- **Delete and renumber:** tidy numbering, but citations silently change meaning.
- **Mark removed requirements in place:** no History, but dead text in the word count.

## Consequences

- `tend` fails a gap in a spec's IDs with no retirement line, a reused ID, and an ID removed since the base without one.
- A spec lacking History starts one on adopting this, dated and numbered from its first merge, so release notes list new specs.

## History

- 2026-12-21: first recorded, from [requirement-areas](specs.md) (#15).
- 2026-12-22: every area opens its History with a first-recorded line, because release notes list only History lines and new areas had none (#53); [the old text](https://github.com/vixygrey/muniment/blob/e0dd8cbf6254d4cd8d325c93f6fbcad2785103e1/docs/decisions/requirement-ids.md).
- 2026-12-25: requirement areas are specs, because [specs](specs.md) renames them (#27); [the old text](https://github.com/vixygrey/muniment/blob/a7947a4e09eb810c44476471fd4f1d6d1fdd019b/docs/decisions/requirement-ids.md).
