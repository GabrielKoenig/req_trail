---
id: req_req_trail_0215
title: No code or test links in a requirement
feature: feature_req_trail_03
owner: "@GabrielKoenig"
version: 1
priority: must
type: constraint
category: ""
depends_on: []
reviews: []
reviews_reason: "Defines file formats only; no personal data, credentials or permissions."
source: "concept/architecture.html#concepts"
statement: >
  A requirement file shall hold no link to code or tests; the index finds them through the implements lines and the
  requirement IDs in test names.
rationale: >
  Links typed into a requirement go stale with every refactoring, while lines and names in the code repo move with the
  code.
acceptance:
  - "Unit: a requirement with a key links fails the requirement schema."
---
