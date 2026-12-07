---
# One file per feature, at projects/<project>/features/<id>.md. Roles live in roles.yml, not here.
id: feature_<project>_<nn>
title: <short name>
project: <project>
goal: <what changes for the people who use it, in one sentence>
scope:
  - <what the feature includes>
non_scope:
  - <what it deliberately leaves out>
origin: ["#<request issue>"]   # the requests it comes from
metric:                        # the outcome the value review measures after a release
  name: <what is measured>
  unit: <unit, or "" for a count>
  baseline: <value before the feature>
  target: <value the feature aims for>
  direction: at_most           # at_most or at_least: which side of the target counts as reached
estimate: <person-days>        # the time of people, in person-days, while agents write the files, code and tests
planner_figures:               # only where the planner of concept/concept.html shows the project, as for req_trail
  kind: code                   # code or setup
  low: <person-days>           # the range around the estimate: low <= estimate <= high
  high: <person-days>
  agent_hours: <hours>         # how long the agents work on it, a whole number
  needs_person: <what only a person can do, or Reviews only>
  reuses: <what it builds on, or ->
depends_on: []                 # the features that must be finished before this one starts
target_release: "<release>"
---

<Background and risks: anything a reader needs that the fields above do not hold.>
