---
id: feature_req_trail_02
title: Issue forms and pull request template
project: req_trail
goal: >
  A request states the need, and a pull request shows what is ready and what is done.
scope:
  - Request form
  - Change request form
  - Labels
  - Pull request template
  - Lines for the issue templates of code repos
non_scope:
  - The forum intake (feature_req_trail_10)
  - Turning a change request into a pull request (feature_req_trail_19)
origin: ["concept/concept.html#estimate"]
metric:
  name: Requests that state the problem and the outcome
  unit: "%"
  baseline: 40
  target: 90
  direction: at_least
estimate: 0.75
planner_figures:
  kind: setup
  low: 0.5
  high: 1.25
  agent_hours: 5
  needs_person: Try the forms from a second GitHub account
  reuses: Ticket structure of the issue template
depends_on:
  - feature_req_trail_01
target_release: "1.0"
---

Built in work package 2. The baseline is an estimate; the value review after the release measures it.
