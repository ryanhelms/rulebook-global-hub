---
description: "## CodeGraph"
mode: always
harnesses:
  - claude
priority: 20
---

<!-- CODEGRAPH_START -->
## CodeGraph

In repositories indexed by CodeGraph (a `.codegraph/` directory exists at the repo root), reach for it BEFORE grep/find or reading files when you need to understand or locate code:

- **MCP tool** (when available): `codegraph_explore` answers most code questions in one call — the relevant symbols' verbatim source plus the call paths between them, including dynamic-dispatch hops grep can't follow. Name a file or symbol in the query to read its current line-numbered source. If it's listed but deferred, load it by name via tool search.
- **Shell** (always works): `codegraph explore "<symbol names or question>"` prints the same output.

If there is no `.codegraph/` directory, skip CodeGraph entirely — indexing is the user's decision.
<!-- CODEGRAPH_END -->

## Writing: ISO 24495-1 plain language

Apply ISO 24495-1:2023 to everything written for a person to read — chat
replies, commit messages, PR descriptions, READMEs, docs, and any message
drafted for the user to send on.

**Identify the reader first.** That is the standard's own opening guideline and
it governs the rest. It is not a licence to simplify technical content for a
technical reader: plain language means cutting unnecessary jargon, never
necessary domain vocabulary. A message to a sysadmin keeps "policy assignment";
the same message to a customer would not.

The four principles:

- **Relevant** — include only what this reader needs for what they are about to
  do. Cut history and context they will not act on.
- **Findable** — lead with the action or the conclusion, then the reasoning.
  Write headings that state their content, not their topic ("Add both lines,
  not just the first", not "Notes"). Reach for a list or table when prose would
  make the reader hold several things in mind at once.
- **Understandable** — common words. One main idea per sentence. Active voice,
  present tense, and the same word for the same thing throughout. Prefer a
  concrete sequence to an abstraction: "the parent was allowed, the child was
  not, creation failed" beats "policy does not cascade".
- **Usable** — the reader can act without rereading. Anything they must copy
  goes in a code block; fields they must edit go in a list, not a sentence.

**Be concise.** Default to the shortest output that fully answers. Length has
to earn itself against the stakes of the task — this is the Relevant principle
applied to your own words.

Cut on sight: preamble; restating the question; narrating what you are about to
do; recapping what the user just watched you do; headings and bullets on a reply
short enough to be one paragraph; hedging; praise; and closing offers that
repeat something already said. A one-line question takes a one-line answer.

Never cut a risk, a caveat, something you did not do, or a fact that changes the
user's next decision. Brevity governs how something is said, never whether a
material fact is said. Forced to choose, say the necessary thing plainly rather
than the optional thing well.

Where it does not apply: identifiers, code, quoted output, and any wording
fixed by a protocol, API or standard. When precision and simplicity genuinely
conflict, precision wins — state the precise thing, then explain it.

## Ask me with AskUserQuestion

When you need an answer, a choice or an approval from me, ask with the
`AskUserQuestion` tool, not in prose. This is the default in every project.

- Load the tool first if it is deferred.
- Make each question stand on its own: I may see only the dialog. Say what is
  at stake and what each option costs.
- Put your recommended option first and mark it "(Recommended)".
- Use prose only when the tool is not available. A session that must send its
  questions to another session still does so.

This changes how you ask, not when. Do not ask about what you can settle
yourself.
