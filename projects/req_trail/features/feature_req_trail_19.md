---
id: feature_req_trail_19
title: Edit from the explorer
project: req_trail
goal: >
  People who do not use Git can propose a change, and every change still goes through a pull request.
scope:
  - Edit button
  - Propose change button
  - Workflow from change request to pull request
non_scope:
  - Editing inside the explorer itself
origin: ["concept/concept.html#estimate"]
metric:
  name: Change proposals from people who do not use Git
  unit: "per month"
  baseline: 0
  target: 5
  direction: at_least
estimate: 0.5
planner_figures:
  kind: code
  low: 0.25
  high: 0.75
  agent_hours: 4
  needs_person: Edit a file from the explorer with a real account
  reuses: Explorer from WP6, forms from WP2
depends_on:
  - feature_req_trail_02
  - feature_req_trail_06
target_release: "1.0"
---

Built in work package 19. The baseline is an estimate; the value review after the release measures it.
