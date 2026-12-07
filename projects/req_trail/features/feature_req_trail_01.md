---
id: feature_req_trail_01
title: Repository skeleton and ID scheme
project: req_trail
goal: >
  Anyone can add a project, feature, requirement, spec or acceptance record from a template without inventing
  the format.
scope:
  - Rules for names, IDs and versions
  - The format version of a project
  - One template per file type
  - A made-up example project
  - Files as the only master, and the structure of the overview concept
non_scope:
  - Checks that enforce these rules (feature_req_trail_03)
  - Roles and CODEOWNERS (feature_req_trail_16)
origin: ["concept/concept.html#estimate"]
metric:
  name: Minutes to write a first requirement file
  unit: "min"
  baseline: 30
  target: 10
  direction: at_most
estimate: 0.75
planner_figures:
  kind: setup
  low: 0.5
  high: 1.25
  agent_hours: 5
  needs_person: Reviews only
  reuses: Markdown with YAML front matter
depends_on: []
target_release: "1.0"
---

Built in work package 1. The baseline is an estimate; the value review after the release measures it.
