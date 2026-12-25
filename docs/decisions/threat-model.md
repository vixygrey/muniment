---
status: accepted
area: process
scope: estate
---

# Threat model

A repository that handles secrets or untrusted input, or acts on someone's behalf, keeps a threat model whose threats carry stable IDs and cite the requirements that counter them, rather than a free-form document or a spec.
Untested defences and accepted risks are visible, and `tend` catches broken citations.
The cost is upkeep as requirements change.

## Decision

- `docs/threat-model.md` has `reviewed: YYYY-MM-DD` frontmatter, and sections Assets, Adversaries and trust boundaries, Threats, and Out of scope.
- Each threat has a `THREAT-N` ID, kept as [requirement-ids](requirement-ids.md) sets out, a type (security, privacy, or safety), and a strength.
- A threat cites the requirement IDs that counter it, or says Accepted, with a one-line reason, who accepted it, and a review-by date.
- Themed names may sit in a column of their own; the ID stays plain.
- The [audited profile](audited-profile.md) requires a threat model.

## Options considered

- **Threats with IDs citing requirements (chosen):** coverage and accepted risk are visible and checked.
- **A free-form document:** citations break unnoticed.
- **Threats as a spec:** a threat is not a behaviour to test.

## Consequences

- Wherever `docs/threat-model.md` exists, audited or not, `tend` fails it when it breaks the format above, or cites a requirement that is in none of the repository's [specs](specs.md) or is retired, as [requirement-ids](requirement-ids.md) sets out.
- `walk` warns when `reviewed` is more than 12 months old, or an Accepted threat is past its review-by date.

## History

- 2026-12-21: first recorded, with the risk register for auditors (#21).
- 2026-12-25: `tend` fails a threat model that breaks the format as well as a broken citation, in every repository that keeps one, audited or not, because [audited-profile](audited-profile.md) no longer makes its checks warn outside the profile (#59); [the old text](https://github.com/vixygrey/muniment/blob/d3e1029577be932782059dd156e2c115df890bc5/docs/decisions/threat-model.md).
- 2026-12-25: a threat cites requirements in specs, because [specs](specs.md) renames requirement areas (#27); [the old text](https://github.com/vixygrey/muniment/blob/a7947a4e09eb810c44476471fd4f1d6d1fdd019b/docs/decisions/threat-model.md).
