---
id: req_req_trail_0207
title: Architecture decisions from the specs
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
  The concept data script shall generate the decisions table of concept/architecture.html from the section Decisions
  of each spec that covers a constraint requirement.
rationale: >
  A decision recorded once in its spec and shown in the overview cannot disagree with itself.
acceptance:
  - "Integration: changing the section Decisions of such a spec without running npm run concept_data makes npm run check_concept_data fail."
  - "Integration: a spec that covers a functional requirement adds no row to the table."
links:
  spec: null
---
