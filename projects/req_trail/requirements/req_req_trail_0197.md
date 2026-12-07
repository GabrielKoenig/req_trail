---
id: req_req_trail_0197
title: Guide names a skill per gate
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
  contributing.md shall name the agent skill to use at each gate from G0 to G3 and for the build between G2 and G3.
rationale: >
  Without a named skill per step, each maintainer picks a different one and the files come out in different shapes.
acceptance:
  - "Static: contributing.md has a table with the rows G0, G1, G2, Build and G3, and each row names at least one skill."
  - "Static: every skill that the table names is a folder under .claude/skills/ or a skill of a plugin that .claude/settings.json enables."
links:
  spec: null
---
