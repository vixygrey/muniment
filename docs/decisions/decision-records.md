---
status: accepted
date: 2026-12-18
area: process
scope: estate
---

# Decision records

Every repository records each decision above a threshold in one file per topic, rewritten in place when the decision changes, rather than in numbered records chained by supersede links. Each record stays current and short, with its past text one git link away. The cost is that a decision's history lives only in git.

## Decision

- Decisions live in `docs/decisions/<topic>.md`, named for the topic and never renamed.
- A record is written only for a decision costly to reverse, with real alternatives, surprising to a newcomer, or changing an estate rule; anything else stays in its issue.
- The maintainer approves the record's text in the issue first ([approval](approval.md)).
  A changed decision is rewritten in place, with a dated History line naming the issue and linking the last commit holding the old text.
- A record has frontmatter (`status`, `date`, `area`, `scope: repo | estate`), the paragraph, rules, at most three options, consequences, and History: at most 250 words without History.
- The paragraph follows the title: at most three present-tense sentences and 60 words, giving the choice, the alternative, why, and the cost, with no person as its subject.
- Records with `scope: estate` live only in Muniment; other repositories link to them.
- Adopting repositories link each old ADR number to its topic.

## Options considered

- **Topic files (chosen):** one current record per topic.
- **Numbered records:** a full trail, but readers follow supersede chains.
- **Estate rules in each repository:** one rule, written many times.

## Consequences

- Hedgewitch's `tend` checks format, length, and links (vixygrey/hedgewitch#58).

## History

- 2026-12-18: topic files replace numbered records, starting with Quickening's [ADR-0001](https://github.com/vixygrey/quickening/blob/97f7f0d3c5fc98cc52d815c4bd036f107e98af78/docs/decisions/0001-record-decisions.md) ([quickening#84](https://github.com/vixygrey/quickening/issues/84), #1).
- 2026-12-18: the one-sentence decision becomes a decision paragraph (#11); [the old text](https://github.com/vixygrey/muniment/blob/ca09fe4d560d4f55ee77cecb805fea17c9a23235/docs/decisions/decision-records.md).
- 2026-12-21: approval covers the whole text, and moves to [approval](approval.md) (#16); [the old text](https://github.com/vixygrey/muniment/blob/65536352a288dcd346b4430c75d58d8a3a3c9188/docs/decisions/decision-records.md).
