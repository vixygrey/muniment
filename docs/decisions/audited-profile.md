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

- The profile is on while `docs/decisions/audited.md` is a record passing every [record-format](record-format.md) check, with `scope: repo` and `status: accepted`. Its frontmatter `sources` are the default for areas without their own; `adopted: YYYY-MM-DD`, required, is the first UTC day whose releases owe evidence.
- It switches on, each once its record is accepted:
  - [requirement-metadata](requirement-metadata.md) and the [threat model](threat-model.md);
  - [release evidence](release-evidence.md), the [licence allow-list](licence-policy.md), [authorship and review](authorship-and-review.md), the [data inventory](data-inventory.md), and [defect traceability](defect-traceability.md).
- With the profile, each listed document must exist and its checks fail; without it, they are optional and warn. Every other `tend` check fails everywhere.
- `quickening new --audited` (vixygrey/quickening#113) and `hedgewitch tend --adopt audited` (vixygrey/hedgewitch#99) write a proposed `audited.md` and the listed documents' templates.

## Options considered

- **An opt-in profile (chosen):** proof kept from the start where audits may come.
- **Every repository held to it:** cost where no auditor looks.
- **Audit work when an audit comes:** proof reconstructed late.

## Consequences

- A repository leaves the profile by deleting `audited.md`, in a pull request whose issue says why, approved like any record.
- Malefica, Hexward, Briarcrypt, and Wychhollow adopt it through their own issues.

## History

- 2026-12-21: first recorded (#28).
- 2026-12-22: `audited.md` names the day evidence starts in `adopted`, because records no longer carry `date`, and leaving the profile deletes it, because an accepted record stays `accepted` (#53); [the old text](https://github.com/vixygrey/muniment/blob/e0dd8cbf6254d4cd8d325c93f6fbcad2785103e1/docs/decisions/audited-profile.md).
