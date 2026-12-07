---
id: feature_req_trail_18
title: Requirement text checks and AI review
project: req_trail
goal: >
  Reviewers spend their time on content, because common wording problems are flagged before the review.
scope:
  - Warn-only text rules
  - Similar requirements
  - Warnings on parallel pull requests
  - Optional AI review
non_scope:
  - Blocking a pull request because of its wording
origin: ["concept/concept.html#estimate"]
metric:
  name: Review rounds per requirement pull request
  unit: ""
  baseline: 3
  target: 2
  direction: at_most
estimate: 0.75
planner_figures:
  kind: code
  low: 0.5
  high: 1.25
  agent_hours: 7
  needs_person: Store the key of the AI review as a secret
  reuses: Validator from WP3, index from WP4
depends_on:
  - feature_req_trail_03
  - feature_req_trail_04
target_release: "1.0"
---

Built in work package 18. The baseline is an estimate; the value review after the release measures it.

An idea to weigh in its spec: the checklists of github/spec-kit test the quality of a requirement's text, such as
whether it is complete, clear and measurable, the way unit tests test code. That is close to the checkable acceptance
criteria of `req_req_trail_0129`, and was found while choosing the agent skills of `feature_req_trail_20`.
