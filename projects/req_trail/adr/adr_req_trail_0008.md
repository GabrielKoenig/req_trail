---
id: adr_req_trail_0008
title: Agents never approve a gate
feature: feature_req_trail_20
supersedes: []
---

## Context

An agent can write files, run the checks and open pull requests. A gate is a decision with a named gatekeeper
(`req_req_trail_0210`).

## Decision

An agent prepares the files of a gate step and stops at an open pull request with a review requested; a person approves
every gate.

## Rejected

- An agent that approves, which would turn a person's decision into a step that nobody answers for.
