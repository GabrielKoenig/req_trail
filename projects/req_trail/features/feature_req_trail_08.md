---
id: feature_req_trail_08
title: Link from code repos
project: req_trail
goal: >
  A code pull request shows which requirements it builds, and a missing link is caught.
scope:
  - Reusable workflow for code repos
  - implements and no_req lines
  - Warnings on unapproved requirements and new permissions
non_scope:
  - Test evidence (feature_req_trail_11)
origin: ["concept/concept.html#estimate"]
metric:
  name: Merged code pull requests with neither implements nor no_req
  unit: "%"
  baseline: 80
  target: 5
  direction: at_most
estimate: 0.75
planner_figures:
  kind: code
  low: 0.5
  high: 1.25
  agent_hours: 5
  needs_person: A test code repo and its token
  reuses: An existing pipeline check
depends_on:
  - feature_req_trail_04
  - feature_req_trail_05
target_release: "1.0"
---

Built in work package 8. The baseline is an estimate; the value review after the release measures it.
