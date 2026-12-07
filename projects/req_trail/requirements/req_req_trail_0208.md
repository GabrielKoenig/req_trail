---
id: req_req_trail_0208
title: Pointers in CLAUDE.md resolve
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
  Every requirement ID that CLAUDE.md or contributing.md names shall have a requirement file.
rationale: >
  CLAUDE.md only points to the rules, so a pointer to a missing requirement leaves the agent without the rule.
acceptance:
  - "Static: every ID of the form req_<project>_<nnnn> in CLAUDE.md and contributing.md has a file under projects/<project>/requirements/."
links:
  spec: null
---
