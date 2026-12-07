---
id: req_req_trail_0213
title: Lower snake case in the schemas
feature: feature_req_trail_03
owner: "@GabrielKoenig"
version: 1
priority: must
type: constraint
category: ""
depends_on: [req_req_trail_0141@1]
reviews: []
reviews_reason: "Defines file formats only; no personal data, credentials or permissions."
source: "concept/architecture.html#concepts"
statement: >
  Every property name and every allowed value in the schemas shall be lower snake case.
rationale: >
  Keys and values are names outside code, so they follow the same spelling as every file and ID.
acceptance:
  - "Unit: a test reads every schema of every format version and fails on a property name or allowed value that does not match ^[a-z0-9]+(_[a-z0-9]+)*$."
links:
  spec: null
---
