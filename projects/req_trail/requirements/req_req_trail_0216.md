---
id: req_req_trail_0216
title: The project template ships the agent setup
feature: feature_req_trail_17
owner: "@GabrielKoenig"
version: 1
priority: must
type: functional
category: ""
depends_on: [req_req_trail_0197@1, req_req_trail_0198@1, req_req_trail_0201@1, req_req_trail_0202@1, req_req_trail_0203@1]
reviews: []
reviews_reason: "Ships the settings reviewed under req_req_trail_0198 unchanged; no new access."
source: "projects/req_trail/features/feature_req_trail_20.md"
statement: >
  The project template shall ship contributing.md, `.claude/settings.json`, docs/agents/ and the three reqTrail skills
  of the engine release that it pins.
rationale: >
  A new project then works with the same agent setup as reqTrail itself, without copying files by hand.
acceptance:
  - "Integration: a repo created from the project template holds these files, and each skill file equals the one of the engine release that the template pins."
links:
  spec: null
---
