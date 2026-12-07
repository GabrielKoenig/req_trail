---
id: feature_req_trail_06
title: Explorer on GitHub Pages
project: req_trail
goal: >
  Anyone can find a requirement, its status and its links in one place, without Git.
scope:
  - Requirements list and detail
  - Trace matrix
  - Dependency map
  - Filters for ad-hoc questions
  - Publishing on GitHub Pages
  - Open pull requests and the build time
non_scope:
  - Editing (feature_req_trail_19)
  - KPI, release, triage and gate views (feature_req_trail_09, feature_req_trail_12, feature_req_trail_13)
origin: ["concept/concept.html#estimate"]
metric:
  name: Minutes to find a requirement and its status
  unit: "min"
  baseline: 10
  target: 1
  direction: at_most
estimate: 1.25
planner_figures:
  kind: code
  low: 0.75
  high: 2
  agent_hours: 9
  needs_person: Pages settings; the manual checks in two browsers
  reuses: Styles and mock of this page
depends_on:
  - feature_req_trail_04
target_release: "1.0"
---

Built in work package 6. The baseline is an estimate; the value review after the release measures it.
