---
id: feature_req_trail_13
title: Triage and gate views
project: req_trail
goal: >
  Gatekeepers see what waits for their decision and for how long.
scope:
  - Triage view
  - Gates view per pull request, with waiting time and not started work
non_scope:
  - Notifications by e-mail or chat
origin: ["concept/concept.html#estimate"]
metric:
  name: Items waiting more than 10 working days at a gate
  unit: ""
  baseline: 6
  target: 1
  direction: at_most
estimate: 0.25
planner_figures:
  kind: code
  low: 0.25
  high: 0.5
  agent_hours: 3
  needs_person: Reviews only
  reuses: Index from WP4
depends_on:
  - feature_req_trail_06
target_release: "1.0"
---

Built in work package 13. The baseline is an estimate; the value review after the release measures it.
