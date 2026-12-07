---
id: adr_req_trail_0003
title: The plugin's setup files written by hand
feature: feature_req_trail_20
supersedes: []
---

## Context

The plugin's skill setup-matt-pocock-skills writes `docs/agents/issue-tracker.md`, a domain doc and a layout with
`docs/adr/`. Its file names break the rule of lower snake case (`req_req_trail_0002`).

## Decision

The files that the setup skill would write are written by hand in `docs/agents/`, with names that follow this repo. The
skills find them through the section Agent skills of `CLAUDE.md`, so the names need no tool exception.

## Rejected

- Running setup-matt-pocock-skills, which writes `issue-tracker.md` and the layout with `docs/adr/`.
- The plugin's file names as a tool exception.
