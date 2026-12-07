---
id: adr_req_trail_0001
title: reqTrail owns the process
feature: feature_req_trail_20
supersedes: []
---

## Context

Agent skills help to write requirements, specs and code, and some agent toolkits bring a process of their own with
phases and folders. reqTrail already has gates with named gatekeepers, and every kind of content has one home.

## Decision

reqTrail owns the process and the files. The skills of the plugin `mattpocock-skills` help inside a gate step and own no
files of their own; the three reqTrail skills fill reqTrail's templates.

## Rejected

- github/spec-kit, whose own phases and folders would run a second process beside the gates.
- The plugin's own layout with `CONTEXT.md` and `docs/adr/`, a second home for words and decisions.
