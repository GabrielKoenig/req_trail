---
id: adr_req_trail_0006
title: Planner figures travel in the G1 pull request
feature: feature_req_trail_20
supersedes: []
---

## Context

The planner figures of a feature sit in `concept/concept.html`, a file of no gate (`req_req_trail_0185`), while a pull
request carries the files of one gate only (`req_req_trail_0190`).

## Decision

Until the two requirements agree, the planner figures of a feature travel in its G1 pull request as a named exception.

## Rejected

- A pull request of no gate for one entry of the planner, which splits the G1 review of a feature in two.

## Consequences

A later ADR supersedes this one once `req_req_trail_0185` and `req_req_trail_0190` agree.
