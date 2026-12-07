---
id: req_req_trail_0203
title: Skill for the acceptance record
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
  The skill req-trail-acceptance shall write the acceptance record of a requirement from its CI run, or from a test
  record where no CI run exists, and open the G3 pull request without approving it.
rationale: >
  A person decides G3, so the agent prepares the evidence and stops at the pull request.
acceptance:
  - "Static: .claude/skills/req-trail-acceptance/SKILL.md links templates/acceptance.md, sets disable-model-invocation: true and contains no gh pr review command."
  - "Integration: on a test repo, an agent run with the skill opens a pull request with the record, and that pull request has no review by the account that opened it."
---
