---
id: feature_req_trail_05
title: Pull request checks and review rules
project: req_trail
goal: >
  No requirement, spec or acceptance record reaches main without passing the checks and its gatekeeper.
scope:
  - validate as a required check
  - CODEOWNERS per gate
  - Branch protection
  - Privacy and security reviewers on tagged specs
  - One gate and one feature per pull request
  - zizmor as a required check, Pages only from main
non_scope:
  - Generating CODEOWNERS from roles.yml (feature_req_trail_16)
origin: ["concept/concept.html#estimate"]
metric:
  name: "Gate pull requests merged without the gatekeeper's approval"
  unit: "per month"
  baseline: 3
  target: 0
  direction: at_most
estimate: 1.25
planner_figures:
  kind: code
  low: 0.75
  high: 2
  agent_hours: 13
  needs_person: Branch protection, rulesets and required checks; an approval from a second account
  reuses: CODEOWNERS and branch protection of GitHub
depends_on:
  - feature_req_trail_03
target_release: "1.0"
---

Built in work package 5. The baseline is an estimate; the value review after the release measures it.
