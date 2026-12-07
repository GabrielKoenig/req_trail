---
id: req_req_trail_0201
title: Skill for the feature and its requirements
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
  The skill req-trail-requirements shall write, from an accepted request, the feature file, its planner figures and
  one requirement file per testable sentence, filled from the templates.
rationale: >
  Files written from the templates pass validate the first time, so the G1 review is about content and not about
  format.
acceptance:
  - "Static: .claude/skills/req-trail-requirements/SKILL.md links templates/feature.md and templates/requirement.md, and sets disable-model-invocation: true."
  - "Integration: on a copy of the repository, an agent run with the skill on a made-up request of recipe_box writes files that validate and npm run check_concept_data pass."
---
