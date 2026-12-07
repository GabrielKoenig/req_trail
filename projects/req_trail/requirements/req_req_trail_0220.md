---
id: req_req_trail_0220
title: Status of an ADR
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
  build_index shall give each ADR the status proposed while it is only in an open pull request, accepted once it is on
  main, and superseded once an ADR on main names it under supersedes.
rationale: >
  A status derived from Git cannot disagree with it, and a merged ADR need not change when it is replaced.
acceptance:
  - "Unit: adr_recipe_box_0002 in an open pull request is proposed, and adr_recipe_box_0001 on main is accepted."
  - "Unit: once adr_recipe_box_0002 with supersedes: [adr_recipe_box_0001] is on main, the index shows adr_recipe_box_0001 as superseded by adr_recipe_box_0002."
links:
  spec: null
---
