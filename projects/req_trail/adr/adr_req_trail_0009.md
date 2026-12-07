---
id: adr_req_trail_0009
title: ADRs in the folder adr of each project
feature: feature_req_trail_20
supersedes: []
---

## Context

The plugin's domain-modeling skill writes ADRs to `docs/adr/`. A decision often touches several requirements, while each
spec covers one (`req_req_trail_0178`), and a spec changes in place, while a decision should stay as it was and be
replaced.

## Decision

Each decision is one file in `projects/<project>/adr/`, written from `templates/adr.md`, and every spec that follows it
links it in its section Decisions. A smaller choice stays in the architecture of its spec.

## Rejected

- ADRs inside the section Decisions of a spec, where a decision that several specs follow is written twice and a changed
  decision disappears from the current file.
- `docs/adr/`, the plugin's default, one folder for the decisions of every project.

## Consequences

validate fails a file under `docs/adr/` (`req_req_trail_0206`), and `docs/agents/domain.md` sends the skills to the
folder of the project.
