---
status: accepted
date: 2026-12-18
area: process
scope: estate
---

# Requirement areas

Requirements live in optional files per area, each anchored to tests or not, rather than in one rigour level per repository. Requirements stay short enough to review, and strict only where the risk is. The cost is one more format to learn.

## Decision

- Requirements live in `docs/requirements/<area>.md`; a repository has none until someone writes one.
- Frontmatter names the `area`, the code `paths` it governs, and whether it is `anchored`.
- A file holds at most 800 words and about 15 requirements, each one or two sentences using MUST, SHOULD, or MAY, with an ID in the area's prefix, such as `VAULT-3`.
- Sections: purpose, requirements with scenarios, non-goals, related decisions. No implementation.
- Every requirement names a `Test:` or a `Check:`.
- In an anchored area, every `Test:` names a test the repository's test-listing command prints, and a pull request touching `paths` also touches the area file.
- Existing contract documents become area files.

## Options considered

- **Areas, each anchored or not (chosen):** strict only where needed.
- **One level per repository:** too strict or too loose for mixed repositories.
- **One requirements document per repository:** too long to review.

## Consequences

- A pull request's diff of an area file is the requirements change; there is no changes folder.
- Anchored checks run in CI after the tests, which costs CI time.
- Without a test runner, anchored areas use only `Check:`.
- Vague words with no number nearby, such as "fast", draw a warning.

## History

- 2026-12-18: first recorded ([quickening#84](https://github.com/vixygrey/quickening/issues/84), #1).
- 2026-12-18: the one-sentence decision becomes a decision paragraph (#11); [the old text](https://github.com/vixygrey/muniment/blob/ca09fe4d560d4f55ee77cecb805fea17c9a23235/docs/decisions/requirement-areas.md).
