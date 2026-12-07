---
id: feature_req_trail_20
title: Working with agent skills
project: req_trail
goal: >
  A maintainer moves a request through the gates with an AI coding agent, and the files the agent writes need no
  fixes to their format.
scope:
  - Guide that names the skill for each gate and build step
  - Agent skills from a public marketplace, declared in the repo settings
  - Glossary of the domain terms
  - Skills that write the feature file, the requirements, the feature concept, the specs and the acceptance record
  - Work package issue generated from the files
  - Decisions as ADRs in the folder adr/ of each project, linked from the specs, with section 9 generated from them
non_scope:
  - Approving a gate; a person always approves
  - Choosing or running the AI model
  - A second process or data model next to the gates
origin: ["concept/architecture.html#decisions"]
metric:
  name: Format fixes per gate pull request written with an agent
  unit: ""
  baseline: 3
  target: 0
  direction: at_most
estimate: 1
planner_figures:
  kind: setup
  low: 0.75
  high: 1.5
  agent_hours: 10
  needs_person: Trust the folder, install the plugin and run each skill once
  reuses: Agent skills of the mattpocock marketplace, templates from WP1, validator from WP3
depends_on:
  - feature_req_trail_02
  - feature_req_trail_03
  - feature_req_trail_04
target_release: "1.0"
---

Built in work package 20. The baseline is an estimate; the value review after the release measures it.

The guide, the glossary, the settings and the three skills are written before the gates that will check them, in the
concept phase, so that an agent can help build the work packages before this one. The parts that are code, the issue
generator and the checks, go through the gates like every other work package.
