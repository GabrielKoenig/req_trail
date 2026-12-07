# Domain docs

How the agent skills read the domain documentation of this repo. It has one context.

## Before exploring, read these

Each kind of content has one home:

| Kind | Home |
|---|---|
| Words | `GLOSSARY.md` at the root |
| Rules | the requirements in `projects/<project>/requirements/`, enforced by schemas and checks |
| Decisions | the section Decisions of the specs in `projects/<project>/specs/` |
| The why | the overview concept in `concept/` and the feature concepts in `projects/<project>/concepts/` |

Read the glossary first. A glossary entry names the requirements that hold its rules under _Rules_; read those before
you change anything the entry describes. If a file is missing, carry on with the others.

## Use the glossary's vocabulary

When your output names a domain concept (an issue title, a test name, a spec, a commit message), use the term as
`GLOSSARY.md` defines it, and none of the words under its _Avoid_ line.

When a term you need is missing, that is a signal: either you are inventing language the project does not use, or the
glossary has a gap. Add the term in the glossary's format: the term in bold, one or two sentences on what it is, then the
optional lines _Avoid_ and _Rules_. A rule belongs in a requirement, never in the glossary (`req_req_trail_0200`).

## Record decisions in specs

This repo records every decision as an ADR in the section Decisions of the spec it belongs to, in the form of
`templates/spec.md`: a heading `ADR <n>: <title>`, a short text and a line Rejected (`req_req_trail_0217`). A
decision that holds for the whole project becomes a constraint requirement, and the spec that covers it holds the
ADR; section 9 of `concept/architecture.html` is generated from those specs (`req_req_trail_0207`).

When a skill such as domain-modeling offers to write an ADR, write it into the spec, and keep the skill's three
tests: hard to reverse, surprising without context, the result of a real trade-off. There is no `docs/adr/`:
validate fails a pull request that adds one (`req_req_trail_0206`).

## Flag conflicts

If your output contradicts a requirement or a recorded decision, say so and name its ID, instead of silently
overriding it:

> _Contradicts `req_req_trail_0190` (one gate per pull request), but worth reopening because…_
