---
status: accepted
area: process
scope: estate
long: which refusals need vectors, and how a spec says it reads a format, must be exact for `tend` to check them
---

# Formats and test vectors

A format other tools read has a byte-level reference in `docs/formats/` and test vectors with expected results that the repository's own tests read, rather than examples in prose alone.
Other implementations can show they agree with the reference, including on what it refuses.
The cost is keeping vectors frozen once a format version is released.

## Decision

- Each format other tools read has a page, `docs/formats/<format>.md`, giving every byte; `<format>` includes its version, such as `vault-v2`.
- Its vectors live in `docs/formats/vectors/<format>/` beside one `manifest.json`, whose schema Hedgewitch's vectors spec sets out: each entry is valid with hashes, or refused with a reason code the page lists; a listed code never changes.
- A format spec says how a reader reads one file of a format whose manifest is in its repository, which review confirms; only a format spec has a `formats` frontmatter key, a non-empty list of those formats.
- In a format spec, `MUST refuse` is only a reader refusing one input file, which review confirms, and each such requirement cites one or more refused vectors of formats the spec lists, each on an indented `Vector: <format>/<name>` line below it, `<name>` being the entry's `name`; no other requirement has a `Vector:` line.
- A format spec words other refusals, such as a writer's or one only several files show, with other words, such as `MUST NOT write`; other specs may say `MUST refuse` and cite no vector.
- Tests accept each valid vector with matching hashes, and refuse each refused one with its code.
- A vector in a tagged release is never edited, renamed, or deleted.
- An input fuzzing finds that a reader must refuse becomes a refused vector in its fix.

## Options considered

- **A reference with vectors the tests read (chosen):** other implementations run the same samples.
- **Worked examples in prose:** nothing a tool can run.
- **Vectors kept only in the tests:** hidden from other implementations.

## Consequences

- `tend` treats a spec with `formats` as a format spec, and checks each manifest, `formats` list, and `Vector:` line, and that each format spec's `MUST refuse` requirement, and each refused entry, is cited from a format spec (vixygrey/hedgewitch#92, vixygrey/hedgewitch#112, vixygrey/hedgewitch#166).
- A spec that reads a format but doesn't list it escapes that check, so review confirms the list.
- Changing a released vector means a new `<format>`.

## History

- 2026-12-21: first recorded (#19).
- 2026-12-22: a requirement cites its refused vectors on a `Vector:` line, because nothing said how to cite one, and the page, manifest, and test rules are made exact (#54); [the old text](https://github.com/vixygrey/muniment/blob/e0dd8cbf6254d4cd8d325c93f6fbcad2785103e1/docs/decisions/formats-and-vectors.md).
- 2026-12-25: Hedgewitch's vectors area is now its vectors spec, because [specs](specs.md) renames requirement areas (#27); [the old text](https://github.com/vixygrey/muniment/blob/a7947a4e09eb810c44476471fd4f1d6d1fdd019b/docs/decisions/formats-and-vectors.md).
- 2027-01-01: only a format spec's `MUST refuse` requirements cite vectors, and a format spec lists its formats in `formats`, because a refusal of a tool call, a terminal, or the repository's state can't be held in a vector file, yet every such requirement in any spec had to cite one (#85); [the old text](https://github.com/vixygrey/muniment/blob/3b9834530a40e0fa2a5d4269ecd8ff555e6f27c9/docs/decisions/formats-and-vectors.md).
