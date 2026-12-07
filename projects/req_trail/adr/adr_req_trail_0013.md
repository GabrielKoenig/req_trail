---
id: adr_req_trail_0013
title: Estimates per feature, not per spec
feature: feature_req_trail_03
supersedes: []
---

## Context

The estimate of a feature is the person-days of the work that needs a person, with agents doing the writing, the code
and the tests (`req_req_trail_0172`). Most of that time falls per feature: steering, the gate reviews and the steps that
need an account with rights; per requirement it is a few minutes. Each spec also carried `estimate_days`, a guess that
no check read and that kept the older meaning.

## Decision

A spec has no estimate. The feature holds the one estimate, set at G1, and the design review at G2 judges whether the
specs fit it.

## Rejected

- An estimate per spec that adds up to the feature's, a second number for the same work that drifts from the first.
- Agent hours per spec, which measure the part of the work that costs least.
