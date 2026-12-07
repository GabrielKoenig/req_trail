---
id: req_req_trail_0214
title: A manual criterion needs its test steps
feature: feature_req_trail_03
owner: "@GabrielKoenig"
version: 1
priority: must
type: functional
category: ""
depends_on: [req_req_trail_0167@1]
reviews: []
reviews_reason: "Defines file formats only; no personal data, credentials or permissions."
source: "concept/architecture.html#concepts"
statement: >
  validate shall fail a requirement that has a Manual acceptance criterion and no section `## Manual test` that says
  who tests, the steps and when it passes.
rationale: >
  A manual test without written steps is done differently by each tester, so its result proves nothing.
acceptance:
  - "Unit: a requirement with the criterion 'Manual: the PDF opens without a repair prompt.' and no section Manual test fails and names the file."
  - "Unit: a section Manual test without a line that starts with **Who:** or without one that starts with **Passes when:** fails."
links:
  spec: null
---
