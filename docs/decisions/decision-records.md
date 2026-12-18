---
status: accepted
date: 2026-12-18
area: process
scope: estate
---

# Decision records

In the context of estate repositories recording design decisions, facing numbered records chained by supersede links that outgrow review, we chose one rewritable file per topic over numbered records that never change, to keep records current and short, accepting that past text lives only in git.

## Decision

- Decisions live in `docs/decisions/<topic>.md`, named for the topic and never renamed.
- A record is written only for a decision that is expensive to reverse, had real alternatives, would surprise a newcomer, or changes an estate-wide rule.
  Anything else is decided in its issue.
- The maintainer approves the one-sentence decision in the issue before the record is written.
- A changed decision is rewritten in place, with a dated History line naming the issue and linking the last commit that held the old text.
- A record has frontmatter (`status`, `date`, `area`, `scope: repo | estate`), the one-sentence decision, its rules, at most three options, consequences, and History, in at most 250 words without History.
- Records with `scope: estate` live only in Muniment; other repositories link to them.
- A repository that adopts this links each old ADR number to its topic file.

## Options considered

- **Topic files (chosen):** one current record per topic.
- **Numbered records:** a full trail, but readers follow supersede chains.
- **Estate rules in each repository:** one rule, written many times.

## Consequences

- Old text is one link away, in git.
- Smaller decisions live in their issues alone.
- Hedgewitch is to check format, length, and links in CI (vixygrey/hedgewitch#58); until then, only review checks them.

## History

- 2026-12-18: topic files replace numbered records, starting with Quickening's [ADR-0001](https://github.com/vixygrey/quickening/blob/97f7f0d3c5fc98cc52d815c4bd036f107e98af78/docs/decisions/0001-record-decisions.md) ([quickening#84](https://github.com/vixygrey/quickening/issues/84), #1).
