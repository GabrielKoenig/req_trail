---
id: req_req_trail_0206
title: No separate decision records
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
  validate shall fail a pull request that adds a file under docs/adr/.
rationale: >
  Decisions live in the section Decisions of the specs, and a second place for them would drift from the first.
acceptance:
  - "Unit: a pull request that adds docs/adr/0001_example.md fails, and the message names the section Decisions of a spec."
links:
  spec: null
---
