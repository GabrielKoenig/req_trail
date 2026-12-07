---
id: spec_req_trail_0012
title: Pointers in CLAUDE.md
feature: feature_req_trail_20
version: 1
covers: req_req_trail_0208@1
estimate_days: 0.125
---

## Architecture

`agent_docs_check.js` collects every `req_<project>_<nnnn>` in `CLAUDE.md` and `contributing.md` and checks each
against the requirement files, read through the loader of work package 3.

## Interfaces

No new interface: the check is part of `node tools/agent_docs_check.js`.

## Decisions

### ADR 1: The check follows the IDs

The check follows the IDs, not the words around them.

- Rejected: copying the text of the rules into `CLAUDE.md`, a second home that drifts from the requirements.

## Libraries considered

| Part | Library | Release, licence, use | Decision |
|---|---|---|---|
| Reading the documents | markdown-it | See `spec_req_trail_0001` | Used |

## Risks

A pointer may name the right ID for the wrong topic. The review of the pull request that changes `CLAUDE.md` catches
that; the check catches only IDs that do not exist.

## Review

No review: `req_req_trail_0208` carries none.
