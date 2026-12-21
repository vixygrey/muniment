---
status: accepted
date: 2026-12-21
area: process
scope: estate
---

# Formats and test vectors

A format other tools read has a byte-level reference in `docs/formats/` and test vectors with expected results that the repository's own tests read, rather than examples in prose alone.
Outside verifiers can show they agree with the reference, including on what it refuses.
The cost is keeping vectors frozen once a format version is released.

## Decision

- Each format has a byte-level reference page in `docs/formats/`.
- Its vectors live in `docs/formats/vectors/<format>/`, with one `manifest.json`: each entry names a file and an expected result, valid with its hashes, or refused with a stable reason code.
- Each requirement saying a reader MUST refuse something has at least one refused vector.
- The repository's own tests read the manifest and check every vector.
- Released vectors are never edited; new ones may be added.
- A fuzz regression that shows a refusal rule becomes a vector with an expected result.

## Options considered

- **A reference with vectors the tests read (chosen):** outside verifiers run the same samples.
- **Worked examples in prose:** nothing an outside tool can run, and no refusals.
- **Vectors kept only in the tests:** hidden from other implementations.

## Consequences

- `tend` checks that each manifest entry's file exists, and that each MUST-refuse requirement in a formats area cites a refused vector.
- A format change that alters a released vector needs a new format version.

## History

- 2026-12-21: first recorded (#19).
