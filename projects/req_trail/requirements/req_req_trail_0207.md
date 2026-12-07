---
id: req_req_trail_0207
title: Architecture decisions from the ADRs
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
  The concept data script shall generate the decisions table of concept/architecture.html from the ADRs of the project
  `req_trail` that no other ADR supersedes.
rationale: >
  A decision recorded once in its ADR and shown in the overview cannot disagree with itself.
acceptance:
  - "Integration: adding an ADR to projects/req_trail/adr/ without running npm run concept_data makes npm run check_concept_data fail."
  - "Integration: an ADR that another ADR names under supersedes adds no row to the table."
links:
  spec: null
---
