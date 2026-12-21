---
status: accepted
date: 2026-12-21
area: process
scope: estate
---

# Requirement metadata

Every requirement carries its type, its source, its rationale, and how it is verified, read from the area with per-requirement exceptions, over a separate traceability document.
An auditor's four questions are answered in the requirement itself, and stay true as it changes.
The cost is a few lines per area, and a link per requirement.

## Decision

- An area's frontmatter names its `type`, one of functional, security, privacy, safety, regulatory, or performance, and its `sources`: the regulations, standards, or customers it answers to.
- A requirement whose type or source differs from its area's carries a `Type:` or `Source:` line.
- Each requirement links the decision record that explains it, inline or on a `Why:` line.
- `Test:` is the test method; a `Check:` starts with its method: inspection, analysis, or demonstration.
- Metadata lines don't count toward an area's 800 words.

## Options considered

- **Metadata in the area (chosen):** it changes in the same diff as the requirement.
- **A separate traceability matrix:** a second document to keep in step by hand.
- **No metadata:** auditors reconstruct it from the code and history.

## Consequences

- Missing metadata fails in a repository under the [audited profile](audited-profile.md), and warns elsewhere.
- `tend --matrix` prints every requirement with its metadata and tests as a traceability matrix.

## History

- 2026-12-21: first recorded, from [requirement-areas](requirement-areas.md) (#15).
