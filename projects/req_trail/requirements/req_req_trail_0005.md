---
id: req_req_trail_0005
title: Seven statuses
feature: feature_req_trail_04
owner: "@GabrielKoenig"
version: 1
priority: must
type: functional
category: ""
depends_on: []
reviews: []
reviews_reason: "Derives statuses from repository files and events; no personal data, credentials or permissions."
source: "concept/concept.html#estimate"
statement: >
  The index shall give each requirement one of seven statuses, in this order: Draft, In review, Approved, Specified,
  Implemented, Verified and Withdrawn.
rationale: >
  A fixed list lets every project, view and filter use the same words for where a requirement stands.
acceptance:
  - "Unit: the status values in the schema of index.json are exactly these seven, in this order."
  - "Unit: the index.json that build_index writes for the fixture project passes the schema of index.json."
links:
  spec: null
---

The events that set the statuses are in req_req_trail_0046, and Withdrawn in req_req_trail_0153.
