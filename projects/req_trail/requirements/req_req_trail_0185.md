---
id: req_req_trail_0185
title: Work package plan from the feature files
feature: feature_req_trail_03
owner: "@GabrielKoenig"
version: 1
priority: should
type: functional
category: ""
depends_on: [req_req_trail_0183@1, req_req_trail_0152@1]
reviews: []
reviews_reason: "Reads repository files only; no personal data or credentials."
source: "concept/concept.html#estimate"
statement: >
  The work package table and the schedule of concept/concept.html shall take every figure of a work package from the
  feature files in projects/req_trail: the title, scope, estimate, dependencies and planner figures.
rationale: >
  A list of work packages kept by hand on the page drifted from the feature files, and a planner that reads the
  files cannot drift.
acceptance:
  - "Static: the planner script of concept/concept.html and its block planner_milestones hold no figure of a work package."
  - "Integration: npm run check_concept_data fails when a feature of projects/req_trail has no planner_figures, or when its low and high do not enclose its estimate."
  - "Manual: in concept/concept.html, every work package in the table comes after the work packages it needs, and its stage is one more than the highest stage among them."
---

The planner figures are the key `planner_figures` of each feature file: the kind of work, the range around the estimate,
the agent hours, what needs a person and what a work package reuses (`adr_req_trail_0006`). Only the milestones stay on
the page, in `planner_milestones`, because they belong to the plan rather than to one feature; `npm run
check_concept_data` also fails when a milestone waits for a feature that does not exist.

## Manual test

**Who:** the reviewer of the pull request that changes the planner, who did not write it.

1. Open concept/concept.html and go to the section Estimate.
2. For three work packages, compare the column Needs with depends_on in their feature files.
3. Check that each of them comes after the work packages it needs and that its stage is one more than theirs.

**Passes when:** The three rows match their feature files, and no work package comes before one it needs.
