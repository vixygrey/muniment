---
status: accepted
date: 2026-12-21
area: process
scope: estate
---

# Project documents

Each repository keeps documents beyond decisions and requirements only when a stated trigger applies, each at one fixed location, rather than a fixed set every repository must carry.
Documents stay where agents and `tend` expect them, and small repositories carry nothing they do not use.
The cost is one more list to keep current.

## Decision

- A repository keeps a listed document once its trigger applies, at its location:
  - **Vision**, `docs/vision.md`: a scope to defend.
  - **Overview**, `docs/overview.md`: more than one component or service.
  - **Design**, `docs/design.md` or `docs/design/`: as [design-documents](design-documents.md) sets out.
  - **Formats**, `docs/formats/`: a format other tools read, as [formats-and-vectors](formats-and-vectors.md) sets out.
  - **Glossary**, `docs/glossary.md`: terms with precise meanings ([glossary](glossary.md)).
  - **Threat model**, `docs/threat-model.md`: secrets, untrusted input, or acting on someone's behalf ([threat-model](threat-model.md)).
  - **Runbooks**, `docs/runbooks/`: something deployed and operated.
  - **Data inventory**, `docs/data-inventory.md`: personal data handled ([data-inventory](data-inventory.md)).
  - **AI declaration**, `AI-DECLARATION.md`: AI tools used in the work ([authorship-and-review](authorship-and-review.md)).
- The [audited profile](audited-profile.md) requires the data inventory and the AI declaration.
- Other documents are allowed and unchecked; one in a second repository is a reason to list it.
- `tasks.md` is retired: work lives in issues and milestones.

## Options considered

- **Listed documents, each with a trigger (chosen):** one name and place for each kind.
- **A fixed set in every repository:** small repositories carry empty documents.
- **No list:** the same document under different names and places.

## Consequences

- `tend` checks that a listed document is at its location, and warns on a `tasks.md`.
- Repositories move their documents, and their `tasks.md` into issues, in their adoption issues.

## History

- 2026-12-21: first recorded (#18).
