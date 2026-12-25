---
status: accepted
area: process
scope: estate
---

# Decision records

Every repository records each decision above a threshold in one file per topic, rewritten in place when the decision changes, rather than in numbered records chained by supersede links. Each record stays current and short, with its past text one git link away. The cost is that a decision's history lives only in git.

## Decision

- Decisions live in `docs/decisions/<topic>.md`, named for the topic, and renamed only when an approved issue renames its term, updating every link to it.
- A record is written only for a decision costly to reverse, with real alternatives, surprising to a newcomer, or changing an estate rule; anything else stays in its issue.
- The maintainer approves the record's text in the issue first ([approval](approval.md)); a changed decision is rewritten in place.
- A record follows [record-format](record-format.md).
- A rule cited by ID is a requirement in a spec ([specs](specs.md)); record bullets aren't labelled with IDs, though they may mention one.
- `README.md` and `_template.md` in `docs/decisions/` aren't records.
- Records with `scope: estate` live only in Muniment; other repositories link to them.
- Adopting repositories link each old ADR number to its topic.

## Options considered

- **Topic files (chosen):** one current record per topic.
- **Numbered records:** a full trail, but readers follow supersede chains.
- **Estate rules in each repository:** one rule, written many times.

## Consequences

- Hedgewitch's `tend` checks frontmatter, sections, word limits, History line shape, and links (vixygrey/hedgewitch#58); review checks tense, content, and repetition.

## History

- 2026-12-18: first recorded, from Quickening's [ADR-0001](https://github.com/vixygrey/quickening/blob/97f7f0d3c5fc98cc52d815c4bd036f107e98af78/docs/decisions/0001-record-decisions.md) ([quickening#84](https://github.com/vixygrey/quickening/issues/84), #1).
- 2026-12-18: the one-sentence decision becomes a decision paragraph (#11); [the old text](https://github.com/vixygrey/muniment/blob/ca09fe4d560d4f55ee77cecb805fea17c9a23235/docs/decisions/decision-records.md).
- 2026-12-21: approval covers the whole text, and moves to [approval](approval.md) (#16); [the old text](https://github.com/vixygrey/muniment/blob/65536352a288dcd346b4430c75d58d8a3a3c9188/docs/decisions/decision-records.md).
- 2026-12-22: the format moves to [record-format](record-format.md), and a rule cited by ID becomes a requirement, because record bullets can't be cited safely (#53); [the old text](https://github.com/vixygrey/muniment/blob/e0dd8cbf6254d4cd8d325c93f6fbcad2785103e1/docs/decisions/decision-records.md).
- 2026-12-25: a record may be renamed when an approved issue renames its term, and rules cited by ID live in specs, because requirement areas became specs (#27); [the old text](https://github.com/vixygrey/muniment/blob/a7947a4e09eb810c44476471fd4f1d6d1fdd019b/docs/decisions/decision-records.md).
