---
status: accepted
date: 2026-12-21
area: process
scope: estate
---

# Data inventory

An [audited](audited-profile.md) repository, or one that handles personal data, keeps a data inventory of what the project reads, stores, or sends, where, for how long, and who can read it, rather than leaving it scattered through the design.
Privacy reviews start from one page.
The cost is keeping it current as features change.

## Decision

- Personal data is data about an identifiable person.
- `docs/data-inventory.md` has `reviewed: YYYY-MM-DD` frontmatter, the date every row was last checked against the code, and one table row per kind of data.
- Each row gives what the data is, where it is held, how long it is kept, who or what can read it, whether and where it leaves the host, and the requirement IDs, if any, that protect it.
- An audited repository that reads, stores, or sends no personal data says so in one row, `No personal data`, its other cells `n/a`.
- The audited profile requires the inventory.

## Options considered

- **One inventory page (chosen):** a review starts from a single, checked list.
- **Data described in the design:** scattered, and hard to keep complete.
- **No inventory:** the reviewer reconstructs it from the code.

## Consequences

- `tend` checks the table's columns and that each cited requirement ID exists.
- `walk` warns when `reviewed` is more than 12 months old (vixygrey/hedgewitch#100).
- A change to what the project reads, stores, or sends, or where, how long, or to whom, updates the inventory in the same pull request, checked in review.

## History

- 2026-12-21: first recorded (#32).
