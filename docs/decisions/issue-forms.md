---
status: accepted
date: 2026-12-18
area: process
scope: estate
---

# Issue forms and pull request template

Every repository files issues with the same three forms, Grievance, Petition, and Writ, and shares one pull request template, rather than each naming its own. A contributor who knows one repository knows them all. The cost is that a repository's own fields live only in that repository.

## Decision

- Every repository has three issue forms in `.github/ISSUE_TEMPLATE/`: Grievance (bug report, label `bug`), Petition (feature request, label `enhancement`), and Writ (planned work, no label).
- Each name carries its plain meaning in parentheses, and each title starts with it: `grievance: `, `petition: `, `writ: `.
- Petition and Writ have an optional field, "Proposed decision and requirement changes", for the text [approval](approval.md) asks for; Grievance has none.
- Labels are GitHub's defaults.
- Blank issues are off, and `config.yml` links to private vulnerability reporting.
- `.github/pull_request_template.md` has one heading for each part of the pull request body AGENTS.md asks for.
- `## Requirements affected` follows `## Decision records affected`, for requirement and threat IDs added, changed, or retired, new test vectors, and the cold-read note; either says "None." rather than being deleted.
- A room adds its own fields in its own repository, as [defect-traceability](defect-traceability.md) does.

## Options considered

- **Themed names with plain meanings (chosen):** where the theme is meant to live.
- **Plain names, such as Bug report:** allowed, but off the estate's voice.
- **Blank issues for planned work:** nothing prompts for the problem and acceptance criteria.

## Consequences

- The security link needs private vulnerability reporting on.
- Forms are YAML; GitHub shows a broken one only in its template chooser.

## History

- 2026-12-13: first recorded (Quickening [ADR-0004](https://github.com/vixygrey/quickening/blob/97f7f0d3c5fc98cc52d815c4bd036f107e98af78/docs/decisions/0004-issue-and-pull-request-templates.md), [quickening#14](https://github.com/vixygrey/quickening/issues/14)).
- 2026-12-18: the one-sentence decision becomes a decision paragraph (#11); [the old text](https://github.com/vixygrey/muniment/blob/ca09fe4d560d4f55ee77cecb805fea17c9a23235/docs/decisions/issue-forms.md).
- 2026-12-21: Petition and Writ gain a field for proposed decision and requirement changes (#16); [the old text](https://github.com/vixygrey/muniment/blob/65536352a288dcd346b4430c75d58d8a3a3c9188/docs/decisions/issue-forms.md).
- 2026-12-21: the pull request template gains `## Requirements affected` (#17); [the old text](https://github.com/vixygrey/muniment/blob/4c9a48f58fcefdf988b20a06e052ab68b86ad28d/docs/decisions/issue-forms.md).
- 2026-12-21: audited repositories add a Grievance field, and two lines are shortened to make room (#33); [the old text](https://github.com/vixygrey/muniment/blob/170e9a04e13abc18fbd4a8879fc6e75d90428ecc/docs/decisions/issue-forms.md).
