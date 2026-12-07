# Domain docs

How the agent skills read the domain documentation of this repo. It has one context.

## Before exploring, read these

Each kind of content has one home:

| Kind | Home |
|---|---|
| Words | `GLOSSARY.md` at the root |
| Rules | the requirements in `projects/<project>/requirements/`, enforced by schemas and checks |
| Decisions | the ADRs in `projects/<project>/adr/`, linked from the section Decisions of the specs in `projects/<project>/specs/` |
| The why | the overview concept in `concept/` and the feature concepts in `projects/<project>/concepts/` |

Read the glossary first. A glossary entry names the requirements that hold its rules under _Rules_; read those before
you change anything the entry describes. If a file is missing, carry on with the others.

## Use the glossary's vocabulary

When your output names a domain concept (an issue title, a test name, a spec, a commit message), use the term as
`GLOSSARY.md` defines it, and none of the words under its _Avoid_ line.

When a term you need is missing, that is a signal: either you are inventing language the project does not use, or the
glossary has a gap. Add the term in the glossary's format: the term in bold, one or two sentences on what it is, then the
optional lines _Avoid_ and _Rules_. A rule belongs in a requirement, never in the glossary (`req_req_trail_0200`).

## Record decisions as ADRs

This repo records each decision as an ADR of its own in `projects/<project>/adr/`, written from `templates/adr.md`:
front matter with the ID, title, feature and `supersedes`, then the sections Context, Decision and Rejected
(`req_req_trail_0217`). Every spec that follows a decision links its ADR in its section Decisions
(`req_req_trail_0218`). Once work package 20 is built, the concept data script generates section 9 of
`concept/architecture.html` from the ADRs (`req_req_trail_0207`).

When a skill such as domain-modeling offers to write an ADR, keep the skill's three tests, which the entry Decision of
`GLOSSARY.md` names. Write it to `projects/<project>/adr/adr_<project>_<nnnn>.md`, with the next number that no file has
ever held. This repo has no `docs/adr/`, and once validate is built it fails a pull request that adds a file there
(`req_req_trail_0206`). A smaller choice goes into the section Architecture of its spec.

A merged ADR stays as it is. When a decision changes, write a new ADR that names the old one under `supersedes`
(`req_req_trail_0219`); once the index is built, it shows the old one as superseded (`req_req_trail_0220`).

Where the ADR format of the plugin's domain-modeling skill says otherwise, this repo's form holds:

| The plugin's ADR format | In this repo |
|---|---|
| `docs/adr/0001-slug.md` | `projects/<project>/adr/adr_<project>_0001.md` |
| an optional status line: proposed, accepted, superseded by ADR-NNNN | no status line; the index will derive the status from Git (`req_req_trail_0220`), and validate will fail any other key (`req_req_trail_0217`) |
| mark the old ADR as superseded by the new one | the new ADR names the old one under `supersedes`, and the old file stays unchanged (`req_req_trail_0219`) |
| read the ADRs in the area you are touching | read the ADRs that the section Decisions of the specs you touch links |

## Flag conflicts

If your output contradicts a requirement or a recorded decision, say so and name its ID, instead of silently
overriding it:

> _Contradicts `req_req_trail_0190` (one gate per pull request), but worth reopening because…_
