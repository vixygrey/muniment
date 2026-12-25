---
status: accepted
area: process
scope: estate
---

# Specs

Requirements live in optional specs, each anchored to tests or not, one behaviour each in EARS form, rather than one rigour level per repository.
They stay reviewable, and strict only where the risk is.
The cost is a format to learn.

## Decision

- Specs live in `docs/specs/<spec>.md`, once a repository needs them.
- Frontmatter names the `spec`, the code `paths` it governs, and whether it is `anchored`; [requirement-metadata](requirement-metadata.md) adds the rest.
- A spec holds at most 800 words and about 15 requirements; past that, it splits by subject.
- Sections: purpose, requirements, non-goals, related decisions, and History ([requirement-ids](requirement-ids.md)). No implementation.
- A requirement is one behaviour, with an ID such as `VAULT-3`, in the EARS form: "When, While, or If <condition>, the <subject> MUST, SHOULD, or MAY <response>", or "The <subject> MUST <response>".
- Every requirement names a `Test:` or `Check:`; an optional `Example:` line gives concrete values where wording is ambiguous.
- In an anchored spec, every `Test:` names a listed test, and a pull request touching `paths` touches the spec, unless a commit carries `Spec-unchanged: <spec>, <reason>`, which `tend` prints.

## Options considered

- **Specs, each anchored or not (chosen):** strict only where needed.
- **One level per repository:** too strict or too loose.
- **One document per repository:** too long to review.

## Consequences

- A spec's diff is the requirements change.
- `tend` checks anchored tests after they run; without a test runner, anchored specs use only `Check:`.
- `tend` warns at 700 words, and on a vague word, including a repository's own, with no number in its sentence.

## History

- 2026-12-18: first recorded ([quickening#84](https://github.com/vixygrey/quickening/issues/84), #1).
- 2026-12-18: the one-sentence decision becomes a decision paragraph (#11); [the old text](https://github.com/vixygrey/muniment/blob/ca09fe4d560d4f55ee77cecb805fea17c9a23235/docs/decisions/requirement-areas.md).
- 2026-12-21: the EARS form, one behaviour per requirement, and splitting by subject replace scenarios; History and IDs move to [requirement-ids](requirement-ids.md), and metadata to [requirement-metadata](requirement-metadata.md) (#15); [the old text](https://github.com/vixygrey/muniment/blob/ab4f6a232c90b5c678d27a6072ce4198184282d3/docs/decisions/requirement-areas.md).
- 2026-12-22: History is no longer optional, because a new area without one never reaches release notes (#53); [the old text](https://github.com/vixygrey/muniment/blob/e0dd8cbf6254d4cd8d325c93f6fbcad2785103e1/docs/decisions/requirement-areas.md).
- 2026-12-25: requirement areas become specs, in `docs/specs/` with a `spec` key, and a commit's `Spec-unchanged:` trailer stands in for touching an anchored spec, because the estate calls them specs and a refactor shouldn't force a meaningless edit (#27); [the old text](https://github.com/vixygrey/muniment/blob/a7947a4e09eb810c44476471fd4f1d6d1fdd019b/docs/decisions/requirement-areas.md).
