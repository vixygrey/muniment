---
status: accepted
date: 2026-12-21
area: process
scope: estate
---

# Requirement IDs

A requirement's ID keeps one meaning for good: a removed requirement is retired with a History line, and its number is never reused, rather than deleted and renumbered.
Threat models, test vectors, pull requests, and release notes can cite an ID safely.
The cost is gaps in the numbering, and a History section to keep.

## Decision

- An area's `## History` follows the decision records' line format, outside the area's word count.
- A line is needed when a requirement is added, retired, or changed in meaning, not for wording.
- A removed requirement is retired: `YYYY-MM-DD: retired VAULT-7, <why> (#n)`, or `retired VAULT-7, now CHAIN-3` when it moved.
- IDs are never reused or renumbered; a new requirement takes the next number above the highest ever used.
- A split area's new file takes its own prefix and its share of `paths`, and each requirement that moves is retired with a pointer.
- Threat IDs follow the same rules ([threat-model](threat-model.md)).

## Options considered

- **Retire with a History line (chosen):** every citation stays true.
- **Delete and renumber:** tidy numbering, but citations silently change meaning.
- **Mark removed requirements in place:** no History, but dead text in the word count.

## Consequences

- `tend` fails a gap in an area's IDs with no retirement line, a reused ID, and an ID removed since the base without one.
- Areas without a History section start one at their next added, changed, or retired requirement.

## History

- 2026-12-21: first recorded, from [requirement-areas](requirement-areas.md) (#15).
