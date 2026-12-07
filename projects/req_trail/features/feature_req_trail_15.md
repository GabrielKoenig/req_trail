---
id: feature_req_trail_15
title: Runbook
project: req_trail
goal: >
  A new team can start without asking the maintainers.
scope:
  - Adding a project
  - Adding and changing a requirement
  - Using a baseline
  - Running the intake
non_scope:
  - "Developer documentation of the engine's code"
origin: ["concept/concept.html#estimate"]
metric:
  name: Questions to the maintainers when adding a project
  unit: ""
  baseline: 5
  target: 1
  direction: at_most
estimate: 0.5
planner_figures:
  kind: setup
  low: 0.25
  high: 0.75
  agent_hours: 2
  needs_person: Follow the runbook as a new maintainer would
  reuses: Templates from WP1, the guide and the glossary from WP20
depends_on:
  - feature_req_trail_14
target_release: "1.0"
---

Built in work package 15. The baseline is an estimate; the value review after the release measures it.
