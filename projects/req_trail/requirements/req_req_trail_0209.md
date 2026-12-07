---
id: req_req_trail_0209
title: Files are the truth
feature: feature_req_trail_01
owner: "@GabrielKoenig"
version: 1
priority: must
type: constraint
category: ""
depends_on: []
reviews: []
reviews_reason: "Defines where data lives and how it changes; no personal data, credentials or permissions."
source: "concept/architecture.html#strategy"
statement: >
  Requirements, features, specs and acceptance records shall exist only as files under projects/, and every status,
  matrix, release note and dashboard shall be generated from these files and from GitHub events.
rationale: >
  With one master in Git, review, history and blame come with it and there is no second copy to keep in step.
acceptance:
  - "Static: no workflow and no tool except migrate and the propose_change workflow writes a file under projects/."
links:
  spec: null
---
