---
id: adr_req_trail_0011
title: The status of an ADR comes from Git
feature: feature_req_trail_20
supersedes: []
---

## Context

The original ADR format of 2011, MADR and the plugin's format keep a status line: proposed, accepted or superseded.
reqTrail derives the status of a requirement from Git and GitHub (`req_req_trail_0005`).

## Decision

An ADR has no status line and no date. The index derives proposed, accepted and superseded from Git and from the
`supersedes` of later ADRs (`req_req_trail_0220`).

## Rejected

- A status line, which would change a merged ADR when it is superseded and could disagree with Git.
