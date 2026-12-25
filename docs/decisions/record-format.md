---
status: accepted
area: process
scope: estate
---

# Record format

A decision record says each thing once: frontmatter for tools, the paragraph for the choice and its reasons, and History for each change and why, rather than repeating it across sections. Records stay short and can't contradict themselves. The cost is a rule for every section.

## Decision

- Frontmatter holds `status`, `area`, `scope: repo | estate`, and keys the record defines.
- `status` is `proposed` until the maintainer accepts the topic in its issue; the pull request recording that sets `accepted`, which later changes keep.
- The paragraph follows the title: at most three present-tense sentences and 60 words giving the choice, the alternative, why, and the cost; the first sentence's subject is the project, a part of it, or every repository.
- Then `## Decision`, `## Options considered` (up to three, one **(chosen)**), `## Consequences` (only what the rest doesn't say), and `## History`.
- At most 250 words, or 400 with frontmatter `long: <reason>`, title to History: whitespace-separated tokens with a letter or digit.
- History runs oldest first, each line dated its merge day: `YYYY-MM-DD: first recorded[, from <where>] (<refs>).`, then for each change `YYYY-MM-DD: <what changed>, because <why> (<refs>); [the old text](<link>).`
- `<refs>` are `#N` or `owner/repo#N`, comma-separated; `<link>` opens the file at a default-branch commit holding the old text.

## Options considered

- **Each thing said once (chosen):** nothing to drift apart.
- **A summary in each section:** copies drift.
- **A frontmatter date beside History:** two dates that can disagree.

## Consequences

- Adopting records drop `date` silently and reword their first line to this form; later lines stay.

## History

- 2026-12-22: first recorded, from [decision-records](decision-records.md) (#53).
- 2026-12-25: a record with `long: <reason>` may run to 400 words, because folding a small design file into its record shouldn't need a second file (#27); [the old text](https://github.com/vixygrey/muniment/blob/a7947a4e09eb810c44476471fd4f1d6d1fdd019b/docs/decisions/record-format.md).
