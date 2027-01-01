---
status: accepted
area: process
scope: estate
---

# Audited profile

A repository that may face audits opts into the audited profile with an accepted audited record naming why, which switches on the documents, checks, and release evidence below, rather than holding every repository to them.
Audit-ready projects carry the proof auditors ask for, and the rest carry none of the cost.
The cost is two shapes of repository to maintain.

## Decision

- The profile is on while `docs/decisions/audited.md` is a record passing every [record-format](record-format.md) check, with `scope: repo` and `status: accepted`. Its frontmatter `sources` are the default for specs without their own; `adopted: YYYY-MM-DD`, required, is the first UTC day whose releases owe evidence.
- It requires a [threat model](threat-model.md), and switches on, once each record is accepted:
  - [requirement-metadata](requirement-metadata.md);
  - [release evidence](release-evidence.md), the [licence allow-list](licence-policy.md), [authorship and review](authorship-and-review.md), the [data inventory](data-inventory.md), and [defect traceability](defect-traceability.md).
- With the profile, `tend` fails when any of these is missing, and on their checks; without it, the listed documents are optional and warn. Every other `tend` check, threat-model checks included, fails everywhere.
- `quickening new --audited` (vixygrey/quickening#113) and `hedgewitch tend --adopt audited` (vixygrey/hedgewitch#99) write a proposed `audited.md` and the documents' templates.

## Options considered

- **An opt-in profile (chosen):** proof kept from the start where audits may come.
- **Every repository held to it:** cost where no auditor looks.
- **Audit work when an audit comes:** proof reconstructed late.

## Consequences

- A repository leaves the profile by deleting `audited.md`, in a pull request whose issue says why, approved like any record.
- Malefica, Hexward, and Briarcrypt adopt it through their own issues.

## History

- 2026-12-21: first recorded (#28).
- 2026-12-22: `audited.md` names the day evidence starts in `adopted`, because records no longer carry `date`, and leaving the profile deletes it, because an accepted record stays `accepted` (#53); [the old text](https://github.com/vixygrey/muniment/blob/e0dd8cbf6254d4cd8d325c93f6fbcad2785103e1/docs/decisions/audited-profile.md).
- 2026-12-25: the profile requires a threat model, whose `tend` checks fail with or without it, because a broken citation in a threat model shouldn't pass anywhere (#59); [the old text](https://github.com/vixygrey/muniment/blob/d3e1029577be932782059dd156e2c115df890bc5/docs/decisions/audited-profile.md).
- 2026-12-25: `sources` are the default for specs rather than areas, because [specs](specs.md) renames requirement areas (#27); [the old text](https://github.com/vixygrey/muniment/blob/a7947a4e09eb810c44476471fd4f1d6d1fdd019b/docs/decisions/audited-profile.md).
- 2027-01-01: Wychhollow stays out of the profile, because it has no buyers or other users to audit it (#87); [the old text](https://github.com/vixygrey/muniment/blob/f5b7e6b1dc310f45e7adc3b20d72b341324f7472/docs/decisions/audited-profile.md).
