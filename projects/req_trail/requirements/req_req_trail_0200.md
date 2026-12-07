---
id: req_req_trail_0200
title: Short glossary entries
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
  Every term in GLOSSARY.md shall be explained in at most two sentences that state no rule, and every requirement ID
  that it names shall exist.
rationale: >
  The glossary says what a word means while the rules behind the word stay in the requirements, so nothing is written
  twice.
acceptance:
  - "Static: no entry of GLOSSARY.md has more than two sentences between its term and its _Avoid_ or _Rules_ line."
  - "Static: every ID of the form req_<project>_<nnnn> in GLOSSARY.md has a requirement file."
  - "Static: no explanation in GLOSSARY.md uses must, never or always, the words that mark a rule."
---
