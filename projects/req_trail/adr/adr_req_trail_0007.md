---
id: adr_req_trail_0007
title: Requirement files stay as G1 approved them
feature: feature_req_trail_20
supersedes: []
---

## Context

A requirement had the field `links.spec`, while the spec it would point to is written later, at G2.

## Decision

The `covers` of a spec is the only link between a spec and its requirement, so no G2 pull request changes a requirement
file.

## Rejected

- Setting `links.spec` in the requirement from a G2 pull request, which would mix gates (`req_req_trail_0190`).

## Consequences

The requirement format has no field `links.spec`; the index and the concept pages take the link from `covers`.
