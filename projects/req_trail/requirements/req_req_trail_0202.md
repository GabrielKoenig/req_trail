---
id: req_req_trail_0202
title: Skill for the feature concept and the specs
feature: feature_req_trail_20
owner: "@GabrielKoenig"
version: 1
priority: must
type: functional
category: ""
depends_on: [req_req_trail_0198@1]
reviews: []
reviews_reason: "Text and settings in the repository; no personal data, credentials or permissions."
source: "projects/req_trail/features/feature_req_trail_20.md"
statement: >
  The skill req-trail-spec shall write the feature concept page with its test seams first, and then the ADRs and one
  spec per requirement of the feature, filled from the templates.
rationale: >
  Seams decided once on the concept page let every spec of the feature plan its tests against the same boundaries.
acceptance:
  - "Static: .claude/skills/req-trail-spec/SKILL.md links templates/feature_concept.html, templates/spec.md and templates/adr.md, and sets disable-model-invocation: true."
  - "Integration: on a copy of the repository, an agent run with the skill on a made-up feature of recipe_box writes a concept page whose section tests names the seams, and specs that validate passes."
---
