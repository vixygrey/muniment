---
status: accepted
area: process
scope: estate
---

# Formats and test vectors

A format other tools read has a byte-level reference in `docs/formats/` and test vectors with expected results that the repository's own tests read, rather than examples in prose alone.
Other implementations can show they agree with the reference, including on what it refuses.
The cost is keeping vectors frozen once a format version is released.

## Decision

- Each format other tools read has a page, `docs/formats/<format>.md`, giving every byte; `<format>` includes its version, such as `vault-v2`.
- Its vectors live in `docs/formats/vectors/<format>/` beside one `manifest.json`, whose schema Hedgewitch's vectors spec sets out: each entry is valid with hashes, or refused with a reason code the page lists and never changes.
- Where vectors exist, each requirement containing `MUST refuse` cites a refused vector on an indented `Vector: <format>/<name>` line below it, one per line, `<name>` being the entry's `name`.
- Tests accept each valid vector with matching hashes, and refuse each refused one with its code.
- A vector in a tagged release is never edited, renamed, or deleted.
- An input fuzzing finds that a reader must refuse becomes a refused vector in its fix.

## Options considered

- **A reference with vectors the tests read (chosen):** other implementations run the same samples.
- **Worked examples in prose:** nothing a tool can run.
- **Vectors kept only in the tests:** hidden from other implementations.

## Consequences

- `tend` checks each manifest and `Vector:` line, and that every `MUST refuse` requirement and refused entry is cited (vixygrey/hedgewitch#92, vixygrey/hedgewitch#112).
- Changing a released vector means a new `<format>`.

## History

- 2026-12-21: first recorded (#19).
- 2026-12-22: a requirement cites its refused vectors on a `Vector:` line, because nothing said how to cite one, and the page, manifest, and test rules are made exact (#54); [the old text](https://github.com/vixygrey/muniment/blob/e0dd8cbf6254d4cd8d325c93f6fbcad2785103e1/docs/decisions/formats-and-vectors.md).
- 2026-12-25: Hedgewitch's vectors area is now its vectors spec, because [specs](specs.md) renames requirement areas (#27); [the old text](https://github.com/vixygrey/muniment/blob/a7947a4e09eb810c44476471fd4f1d6d1fdd019b/docs/decisions/formats-and-vectors.md).
