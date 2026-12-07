---
id: spec_req_trail_0014
title: ADR links in validate
feature: feature_req_trail_20
version: 1
covers: req_req_trail_0218@1
---

## Architecture

validate reads the section Decisions of each spec in the pull request with the Markdown parser of work package 3. The
section says None, or holds only list items of the form `[<adr id>](../adr/<adr id>.md): <title>`. Each ID must name an
ADR of the spec's project on the branch, the link must point to its file, and the text after the link must equal the
title of that ADR. A heading such as `### ADR 1` fails with the hint that a decision is written from `templates/adr.md`
into the folder adr of the project. When the requirement that the spec covers has the type constraint, None fails too:
a constraint is a decision for the whole project, and its ADR records it.

## Interfaces

No new interface: the rule joins the spec rules of validate and reads the ADRs through the loader of work package 3. The
form is the one of `templates/spec.md`.

## Decisions

- [adr_req_trail_0009](../adr/adr_req_trail_0009.md): ADRs in the folder adr of each project

## Libraries considered

| Part | Library | Release, licence, use | Decision |
|---|---|---|---|
| Markdown parsing | The parser of work package 3 | Chosen in the spec of validate | Used: no second parser |

## Risks

A spec may link an ADR that does not fit it. The check sees the links and the titles; whether the spec follows the
decision stays with the architecture owner at the design review. A title cannot drift, since a merged ADR never changes
(`req_req_trail_0219`).

## Review

No review: `req_req_trail_0218` carries none.
