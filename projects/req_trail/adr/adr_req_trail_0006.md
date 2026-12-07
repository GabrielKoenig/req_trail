---
id: adr_req_trail_0006
title: Planner figures in the feature file
feature: feature_req_trail_20
supersedes: []
---

## Context

The planner on `concept/concept.html` shows, for each work package, figures beside its estimate: the kind of work, the
range, the agent hours, what needs a person and what it reuses (`req_req_trail_0185`). On the page they sat in a file of
no gate, so the G1 pull request that adds a feature had to carry a file of no gate, which `req_req_trail_0190` fails.

## Decision

The planner figures are the key `planner_figures` of the feature file, written and reviewed at G1 with the rest of the
feature. Only the milestones, which belong to the plan rather than to one feature, stay on the page.

## Rejected

- The figures on the page, carried in the G1 pull request as a named exception: it breaks one gate per pull request.
- A pull request of no gate for the figures after G1: it splits the G1 review of a feature in two.
- A file of figures of its own under `projects/req_trail/`: a second file per feature to keep in step with it.

## Consequences

The feature file has one more key, required in the project that the planner shows. The figures change through the gate
of the feature file, like its estimate.
