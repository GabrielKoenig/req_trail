---
id: req_req_trail_0009
title: Fixed value lists
feature: feature_req_trail_03
owner: "@GabrielKoenig"
version: 1
priority: must
type: functional
category: ""
depends_on: [req_req_trail_0141@1]
reviews: []
reviews_reason: "Defines file formats only; no personal data, credentials or permissions."
source: "concept/concept.html#estimate"
statement: >
  The schemas shall allow only must, should and could as priority, and only privacy and security in reviews.
rationale: >
  A field with free values cannot be filtered, checked or mapped to the values of another tool.
acceptance:
  - "Unit: a requirement with priority high fails validate, and one with priority could passes."
  - "Unit: a requirement with reviews [legal] fails validate, and one with reviews [privacy, security] passes."
links:
  spec: null
---

Type and category have their own requirements, req_req_trail_0031 and req_req_trail_0032. It is built in work package 3
with the schemas (req_req_trail_0141).
