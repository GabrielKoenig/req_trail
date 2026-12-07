---
id: req_req_trail_0204
title: Work package issue from the files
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
  A script shall write the body of the work package issue of a feature from the files on main: one pinned implements
  line per requirement first, then the feature and a link to the spec of each requirement.
rationale: >
  An issue body written by hand drifts from the requirements, while one generated from main shows exactly what passed
  G1 and G2.
acceptance:
  - "Unit: for a made-up feature with two requirements and their specs, the body starts with the lines implements: req_recipe_box_0001@1 and implements: req_recipe_box_0002@1 and links both specs."
  - "Unit: run twice on unchanged files, the script writes the same body."
links:
  spec: null
---
