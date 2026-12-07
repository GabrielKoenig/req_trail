---
id: spec_req_trail_0016
title: Status of an ADR in the index
feature: feature_req_trail_20
version: 1
covers: req_req_trail_0220@1
estimate_days: 0.25
---

## Architecture

build_index lists the ADRs of each project from `main` and from the open pull requests it already reads
(`req_req_trail_0186`). An ADR only in an open pull request is proposed, an ADR on `main` is accepted, and an accepted
ADR that another ADR on `main` names under `supersedes` is superseded by that ADR. The suspect mark of a spec that links
a superseded ADR comes from the same pass (`req_req_trail_0048`).

## Interfaces

index.json gets a list `adrs` per project with the ID, title, feature, status, the IDs of the ADRs that supersede it,
and the specs that link it. Nothing is written back into the ADR files.

## Decisions

- [adr_req_trail_0010](../adr/adr_req_trail_0010.md): A merged ADR never changes
- [adr_req_trail_0011](../adr/adr_req_trail_0011.md): The status of an ADR comes from Git

## Libraries considered

| Part | Library | Release, licence, use | Decision |
|---|---|---|---|
| Reading the files | The loader of work package 3 | See `spec_req_trail_0008` | Used |

## Risks

Two ADRs may supersede the same one. The index lists both, and the review of the second one decides which holds.

## Review

No review: `req_req_trail_0220` carries none.
