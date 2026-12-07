---
id: adr_req_trail_0010
title: A merged ADR never changes
feature: feature_req_trail_20
supersedes: []
---

## Context

A decision that is edited in place leaves no visible trace of what was decided before and why it changed.

## Decision

Once an ADR is on `main` it never changes. A new decision is a new ADR that names the old one under `supersedes`
(`req_req_trail_0219`).

## Rejected

- Versions on ADRs, as on requirements and specs, which keep only the latest text in the current file.

## Consequences

A reference to an ADR needs no version (`req_req_trail_0027`), and a spec that links a superseded ADR is suspect
(`req_req_trail_0048`).
