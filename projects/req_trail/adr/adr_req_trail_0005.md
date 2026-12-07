---
id: adr_req_trail_0005
title: The reqTrail skills start only by name
feature: feature_req_trail_20
supersedes: []
---

## Context

Claude Code may start a skill on its own when its description fits the task, and the description of every such skill
sits in the agent's context on every turn. Each reqTrail skill prepares the files of one gate step.

## Decision

The skills req-trail-requirements, req-trail-spec and req-trail-acceptance set `disable-model-invocation: true`, so the
maintainer starts each by name: every gate step is a deliberate start, and a skill costs no context while unused.

## Rejected

- Skills that the agent may start on its own, which could begin a gate step nobody asked for.
