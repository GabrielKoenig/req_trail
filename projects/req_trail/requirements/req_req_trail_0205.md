---
id: req_req_trail_0205
title: No work package issue before its specs
feature: feature_req_trail_20
owner: "@GabrielKoenig"
version: 1
priority: must
type: functional
category: ""
depends_on: [req_req_trail_0204@1]
reviews: []
reviews_reason: "Text and settings in the repository; no personal data, credentials or permissions."
source: "projects/req_trail/features/feature_req_trail_20.md"
statement: >
  The script of the work package issue shall stop and name the requirement when a requirement of the feature has no
  spec on main.
rationale: >
  Building starts only after G2, so an issue must never point to a requirement whose spec is not approved.
acceptance:
  - "Unit: a feature with one requirement whose spec exists only in an open pull request makes the script exit with an error that names that requirement, and no body is written."
links:
  spec: null
---
