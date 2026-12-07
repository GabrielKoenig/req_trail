---
id: feature_req_trail_10
title: Community intake
project: req_trail
goal: >
  A need posted in the community forum reaches the request list without being retyped.
scope:
  - "The #request marker"
  - A request issue from a post
  - A reply in the thread
non_scope:
  - "Triage decisions: G0 stays with the requirements owner"
origin: ["concept/concept.html#estimate"]
metric:
  name: Working days from forum post to request issue
  unit: "days"
  baseline: 7
  target: 1
  direction: at_most
estimate: 0.75
planner_figures:
  kind: setup
  low: 0.5
  high: 1.25
  agent_hours: 3
  needs_person: The intake identity, the automation tool, the OAuth app approval and the forum spike
  reuses: Request form from WP2, an automation tool
depends_on:
  - feature_req_trail_02
target_release: "1.0"
---

Built in work package 10. The baseline is an estimate; the value review after the release measures it.
