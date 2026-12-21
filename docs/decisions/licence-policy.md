---
status: accepted
date: 2026-12-21
area: process
scope: estate
---

# Licence policy

An audited repository checks its dependencies' licences in CI against one estate allow-list, rather than judging licences alone.
A dependency under an unapproved licence cannot land unnoticed.
The cost is approving each new licence once, in this record.

## Decision

- The allow-list: MIT, Apache-2.0, Apache-2.0 WITH LLVM-exception, BSD-2-Clause, BSD-3-Clause, ISC, Zlib, Unicode-3.0, MPL-2.0, BlueOak-1.0.0, and CDLA-Permissive-2.0.
- A repository under the [audited profile](audited-profile.md) checks every package in its resolved dependency graph, its own excluded, in its `Checks` job: Rust with `cargo deny check licenses`, its `deny.toml` allowing exactly this list, unused entries included; other ecosystems with a tool that fails on a licence off the list.
- A dependency passes when one choice of an `OR` is on the list, and every part of an `AND`.
- An exception names one package and version in the repository's configuration, with a comment giving the reason and a link to an open issue.
- A licence joins or leaves the list only by a change to this record.

## Options considered

- **One estate list, checked in CI (chosen):** one answer to the licence question, enforced.
- **A list per repository:** the same question answered differently.
- **No check:** a licence is noticed only if someone reads it.

## Consequences

- A dependency bringing a new licence fails `Checks` until the licence is approved here and added to the repository's configuration, or excepted.

## History

- 2026-12-21: first recorded (#30).
