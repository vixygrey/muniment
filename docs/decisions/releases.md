---
status: accepted
date: 2026-12-21
area: process
scope: estate
---

# Releases

A release's notes carry a Spec changes section, gathered by `tend --history` from the History lines added since the last release, beside the hand-written summary, rather than the summary alone.
Readers see every History line added to a record, area, or threat model, with its issue.
The cost is a section that depends on History lines being kept.

## Decision

- In a repository that tags releases, a release is a signed, annotated tag, and its message is the release's notes; any GitHub release has that message as its body, unchanged.
- The notes open with at least one line on what changed for users, or that nothing did.
- After one blank line, they end with the output of `hedgewitch tend --history`, run on the released commit against the newest release tag it can reach, or against none for a first release.
- That output starts `Spec changes:`, lists each History line this repository's records, areas, and threat model gained, with its file, or says `Spec changes: none.`.
- It is pasted unedited, and the tag made with `--cleanup=verbatim`.
- Releases tagged before the repository's CI pins a Hedgewitch with `--history` have no section.

## Options considered

- **A gathered section beside the summary (chosen):** a complete trail, at no writing cost.
- **The summary alone:** a reviewer must diff the documents to find what changed.
- **A changelog file:** one more document to keep in step.

## Consequences

- A change made without its History line is missing from the notes.
- Hedgewitch defines the output's line format and order (vixygrey/hedgewitch#95).

## History

- 2026-12-21: first recorded (#25).
