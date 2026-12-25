---
status: accepted
area: process
scope: estate
---

# Releases

A release's notes carry a Spec changes section, gathered by `tend --history` from the History lines added since the newest reachable release, beside the hand-written summary, rather than the summary alone.
Readers see every History line added to a record, spec, or threat model, with its issue.
The cost is a section that depends on History lines being kept.

## Decision

- In a repository that tags releases, a release is a signed, annotated tag, and its message is the notes; any GitHub release has that message as its body, unchanged.
- The notes open with at least one line on what changed for users, or that nothing did.
- After one blank line, they end with the output of `hedgewitch tend --history`, run on the released commit against the newest release tag it can reach, or against none for a first release.
- That output starts `Spec changes:`, lists each History line this repository's records, specs, and threat model gained, with its file, or says `Spec changes: none.`.
- It is pasted unedited, and the tag made with `--cleanup=verbatim`.
- A `hedgewitch` without `--history`, whichever version CI pins, writes no section.
- In audited repositories, `Known issues:` ([defect-traceability](defect-traceability.md)) precedes the output.

## Options considered

- **A gathered section beside the summary (chosen):** a complete trail, free to write.
- **The summary alone:** reviewers diff the documents themselves.
- **A changelog file:** one more document to keep in step.

## Consequences

- A change without its History line is missing from the notes.
- Hedgewitch defines the output's line format and order (vixygrey/hedgewitch#95).

## History

- 2026-12-21: first recorded (#25).
- 2026-12-21: audited repositories add `Known issues:`, and five lines are shortened to make room (#33); [the old text](https://github.com/vixygrey/muniment/blob/170e9a04e13abc18fbd4a8879fc6e75d90428ecc/docs/decisions/releases.md).
- 2026-12-22: the section depends on the `hedgewitch` that writes the notes, not the one CI pins, because Hedgewitch v0.4.0 could gather its own (#53); [the old text](https://github.com/vixygrey/muniment/blob/e0dd8cbf6254d4cd8d325c93f6fbcad2785103e1/docs/decisions/releases.md).
- 2026-12-25: the Spec changes section lists specs' History lines, because [specs](specs.md) renames requirement areas (#27); [the old text](https://github.com/vixygrey/muniment/blob/a7947a4e09eb810c44476471fd4f1d6d1fdd019b/docs/decisions/releases.md).
