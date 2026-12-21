---
status: accepted
date: 2026-12-21
area: process
scope: estate
---

# Threat model

A repository that handles secrets or untrusted input, or acts on someone's behalf, keeps a threat model whose threats carry stable IDs and cite the requirements that counter them, rather than a free-form document or a requirement area.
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
- **Threats as a requirement area:** a threat is not a behaviour to test.

## Consequences

- `tend` fails a citation of a requirement that doesn't exist or is retired, and a threat with neither citations nor Accepted.
- `walk` warns when `reviewed` is more than 12 months old, or an Accepted threat is past its review-by date.

## History

- 2026-12-21: first recorded, with the risk register for auditors (#21).
