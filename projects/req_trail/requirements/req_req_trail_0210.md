---
id: req_req_trail_0210
title: Gates are merges
feature: feature_req_trail_05
owner: "@GabrielKoenig"
version: 1
priority: must
type: constraint
category: ""
depends_on: []
reviews: [security]
reviews_reason: "It decides which records count as an approval, so the security reviewer checks that no other path passes a gate."
source: "concept/architecture.html#strategy"
statement: >
  G1, G2 and G3 shall be passed only by merging a reviewed pull request into main, and G0 only by the label accepted
  on the request issue.
rationale: >
  GitHub then records who decided what and when, and no gate can be passed outside that record.
acceptance:
  - "Unit: build_index shows Approved, Specified or Verified only for a requirement whose file, spec or acceptance record reached main through a merged pull request."
  - "Unit: a request issue counts as accepted only while it carries the label accepted."
links:
  spec: null
---
