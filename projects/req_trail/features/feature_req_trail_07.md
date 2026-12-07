---
id: feature_req_trail_07
title: Project board
project: req_trail
goal: >
  Open requests and work issues from every repo show on one board.
scope:
  - One GitHub Project across repos
  - New request issues added automatically
non_scope:
  - Status fields computed by the engine
origin: ["concept/concept.html#estimate"]
metric:
  name: Places to look for open work
  unit: ""
  baseline: 4
  target: 1
  direction: at_most
estimate: 0.5
planner_figures:
  kind: setup
  low: 0.25
  high: 0.75
  agent_hours: 3
  needs_person: Create the project board and its token
  reuses: GitHub Projects
depends_on:
  - feature_req_trail_02
target_release: "1.0"
---

Built in work package 7. The baseline is an estimate; the value review after the release measures it.
