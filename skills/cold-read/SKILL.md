---
name: cold-read
description: Read a draft decision paragraph, requirement, or threat model cold, as an implementer with no other context, and list every assumption it forces. Use on the proposed text in an issue before the maintainer approves it (Muniment's cold-read record).
---

# Cold read

A cold read checks that proposed text says enough to build and test from, without the author's context.
It runs on the draft in an issue before approval, as Muniment's [cold-read](https://github.com/vixygrey/muniment/blob/main/docs/decisions/cold-read.md) record sets out.

## 1. Gather the text, and nothing else

- The draft: the issue's latest draft comment, or its "Proposed decision and requirement changes" field if it has none, through `gh issue view <number> --comments`.
- Its format references, each `docs/decisions/<name>.md` on Muniment's `main`, or the drafted version where the draft changes that record; a draft holding several kinds gets every matching reference: [decision-records](https://github.com/vixygrey/muniment/blob/main/docs/decisions/decision-records.md) for a decision paragraph, [requirement-areas](https://github.com/vixygrey/muniment/blob/main/docs/decisions/requirement-areas.md) and [requirement-metadata](https://github.com/vixygrey/muniment/blob/main/docs/decisions/requirement-metadata.md) for requirements, and [threat-model](https://github.com/vixygrey/muniment/blob/main/docs/decisions/threat-model.md) for threats.

Don't add anything from the repository: no code, no design documents, no other records, and no knowledge of how the project works.

## 2. Hand it to a reader without context

Run the reader as its own session, started outside any repository, so no project instructions, memory, or files load, and with no tools.
Put the reader's instructions below, then the draft, then its format references, into one file, each part under a line `=== Instructions ===`, `=== The text ===`, or `=== Format reference: <name> ===`, and run, in Claude Code:

```sh
input=$(mktemp)
cat instructions.md draft.md references.md > "$input"   # the three parts, with their lines
cd "$(mktemp -d)" && claude -p --tools "" --setting-sources "" --strict-mcp-config \
  --no-session-persistence --system-prompt "You read text cold." < "$input"
```

Don't use a subagent: it loads the project's instructions.
Without Claude Code, paste the file into a new conversation with no project, memory, files, or tools, or note which tools were on.

The reader's output starts with what it was given besides the file and the system prompt, so a read that wasn't cold shows it.
Context that loads for every session, such as user-level instructions or account details, is a known limit: it is reported, not removed.
Post that section with the list, private values such as email addresses redacted.

### The reader's instructions

> You are about to implement and test the text below, and this text is all you will ever be told about it.
> First, say whether you were given anything besides it and the system prompt, such as project instructions, memory, or files, and quote it, redacting private values such as email addresses, or say "Nothing else."
> Read it as its format reference says it should be read.
> List every assumption you had to make to know exactly what to build or how to test it:
>
> - a word or term you had to interpret, such as "valid", "promptly", or a name never defined;
> - a condition, boundary, limit, or error case the text leaves open;
> - a statement you could not write a test or check for;
> - two statements that could conflict;
> - anything the format reference requires that the text lacks.
>
> For each assumption, give the ID or paragraph it comes from, quote the words, say what you assumed, and suggest wording that would make the assumption unnecessary.
> Number them. If there are none, say "No assumptions."
> Don't comment on style, and don't suggest new behaviour.

## 3. Answer every assumption

Post the reader's whole output in the issue.
Each assumption is either fixed in the draft, or answered as deliberate with a reason.
The pull request's `## Requirements affected` section names the cold read and how its assumptions were answered.
