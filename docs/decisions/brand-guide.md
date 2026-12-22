---
status: accepted
area: brand
scope: estate
---

# Brand guide

Every repository follows one master brand guide and one set of theme rules, kept in Muniment's `.assets/BRAND.md`, and links to them rather than keeping a copy. A change to the theme is one pull request, and no copy drifts. The cost is that an agent that doesn't follow links sees only the link.

## Decision

- The estate's master guide and its [theme rules](../../.assets/BRAND.md#theme-rules) live in Muniment's `.assets/BRAND.md`.
- A room's AGENTS.md and its own brand guide link to the theme rules instead of copying them.
- A room may adopt stricter rules of its own, recorded in that room.
- The profile, vixygrey/vixygrey, keeps a guide for its own room, the front gate, like every other room.
- The colours' single source stays Gildframe's `palettes/estate.kdl`.

## Options considered

- **One master guide in Muniment (chosen):** the estate's rules in one repository.
- **The master guide in the profile repository:** where it was, apart from the estate's decisions.
- **A copy in every AGENTS.md:** readable offline, but copies drift.

## Consequences

- A change to the theme rules is one pull request here.
- Links into vixygrey/vixygrey's guide land on a pointer to this one until each room's links are rewritten (vixygrey/hedgewitch#49).
- Quickening's AGENTS.md template must link here rather than to `<owner>/<owner>`.

## History

- 2026-12-13: first recorded, from Quickening's [ADR-0003](https://github.com/vixygrey/quickening/blob/97f7f0d3c5fc98cc52d815c4bd036f107e98af78/docs/decisions/0003-theme-rules-in-master-guide.md), with the theme rules in the master guide in vixygrey/vixygrey ([quickening#1](https://github.com/vixygrey/quickening/issues/1)).
- 2026-12-18: the master guide moves to Muniment (#2).
- 2026-12-18: the one-sentence decision becomes a decision paragraph (#11); [the old text](https://github.com/vixygrey/muniment/blob/ca09fe4d560d4f55ee77cecb805fea17c9a23235/docs/decisions/brand-guide.md).
