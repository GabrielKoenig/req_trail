---
id: req_req_trail_0087
title: Test results as JUnit XML
feature: feature_req_trail_11
owner: "@GabrielKoenig"
version: 1
priority: must
type: constraint
category: ""
depends_on: []
reviews: []
reviews_reason: "Test reports hold test names and counts, no personal data."
source: "concept/concept.html#estimate"
statement: >
  The index shall read the test results of a code repo only as JUnit XML, so that a code repo may use any test tool
  that writes it.
rationale: >
  Code repos keep their own language and test tool, so reqTrail must not depend on any one of them.
acceptance:
  - "Unit: the reader of test results accepts a JUnit XML report and rejects a report in another format with a message that names JUnit XML."
links:
  spec: null
---

The engine's own tests run with node --test (req_req_trail_0042).
