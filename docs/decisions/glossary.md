---
status: accepted
date: 2026-12-21
area: process
scope: estate
---

# Glossary

A repository whose precise terms get misread keeps them in one glossary, in a fixed entry format with synonyms to avoid, rather than defining them in passing.
Each term is defined once, and `tend` warns when an avoided synonym appears.
The cost is one more file to keep in step with the design.

## Decision

- The glossary is `docs/glossary.md`, one entry per term: ``**Term** (`Spec_Name`): meaning ([record](decisions/record.md)).``
- An entry may end with a `Not:` list of synonyms to avoid.
- AGENTS.md's read-first table has a Terminology row linking the glossary.
- The glossary holds precise terms; themed names and their plain meanings stay in the brand guide.

## Options considered

- **One glossary in a fixed format (chosen):** one definition per term, and avoided synonyms `tend` can find.
- **Terms defined in passing:** a reader must find the one place a term is explained.
- **Terms in the brand guide:** mixes precise terms with themed names.

## Consequences

- `tend` checks each entry's format and links, and warns where a `Not:` synonym appears in the repository's documents.
- A new precise term joins the glossary in the pull request that introduces it.

## History

- 2026-12-21: first recorded, in Hexward's entry format (#20).
