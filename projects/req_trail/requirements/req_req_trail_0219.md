---
id: req_req_trail_0219
title: A merged ADR never changes
feature: feature_req_trail_20
owner: "@GabrielKoenig"
version: 1
priority: must
type: functional
category: ""
depends_on: []
reviews: []
reviews_reason: "Text and settings in the repository; no personal data, credentials or permissions."
source: "projects/req_trail/features/feature_req_trail_20.md"
statement: >
  validate shall fail a pull request that changes, renames or deletes an ADR that is on main, unless the pull request
  carries the label editorial.
rationale: >
  A decision that is replaced instead of edited keeps the trail of what was decided before and why it changed.
acceptance:
  - "Unit: a pull request that edits the section Decision of adr_recipe_box_0001 on main fails, and the message says to write a new ADR that names it under supersedes."
  - "Unit: a pull request that deletes adr_recipe_box_0001 fails."
  - "Unit: the same edit with the label editorial passes."
  - "Unit: a pull request that adds adr_recipe_box_0002 with supersedes: [adr_recipe_box_0001] passes."
links:
  spec: null
---

As for requirements and specs (req_req_trail_0155), an editorial change such as a typo keeps the meaning, and the label
makes it visible in the review.
