---
id: feature_req_trail_16
title: Roles, evidence and the return path
project: req_trail
goal: >
  Every gate is held by a named role, and every decision shows who made it and on what evidence.
scope:
  - roles.yml and the CODEOWNERS generator
  - Role checks in gate_check
  - The guard on the label accepted
  - Acceptance records with evidence
  - Roles history and dashboard
  - The nightly return path from the code repos
  - The label gate_exception
non_scope:
  - Managing GitHub accounts or teams
origin: ["concept/concept.html#estimate"]
metric:
  name: Gate approvals by someone without the role
  unit: "per month"
  baseline: 2
  target: 0
  direction: at_most
estimate: 1
planner_figures:
  kind: code
  low: 0.75
  high: 1.5
  agent_hours: 6
  needs_person: Real handles with consent in roles.yml; approvals from second accounts and the admin
  reuses: Index from WP4, review rules from WP5
depends_on:
  - feature_req_trail_04
  - feature_req_trail_05
target_release: "1.0"
---

Built in work package 16. The baseline is an estimate; the value review after the release measures it.
