---
id: feature_req_trail_12
title: Releases and value review
project: req_trail
goal: >
  Each release lists what it delivered, and six weeks later the owner checks the outcome.
scope:
  - Release notes from implements lines
  - Releases view
  - Value review issue
non_scope:
  - Publishing releases in the code repos
origin: ["concept/concept.html#estimate"]
metric:
  name: Minutes to write release notes
  unit: "min"
  baseline: 60
  target: 5
  direction: at_most
estimate: 0.5
planner_figures:
  kind: code
  low: 0.25
  high: 0.75
  agent_hours: 4
  needs_person: Hold the first value review
  reuses: Release tags in Git, implements lines from WP8
depends_on:
  - feature_req_trail_06
  - feature_req_trail_11
target_release: "1.0"
---

Built in work package 12. The baseline is an estimate; the value review after the release measures it.
