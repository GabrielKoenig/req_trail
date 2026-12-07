---
id: req_req_trail_0004
title: IDs are permanent
feature: feature_req_trail_01
owner: "@GabrielKoenig"
version: 1
priority: must
type: functional
category: ""
depends_on: []
reviews: []
reviews_reason: "Defines file formats only; no personal data, credentials or permissions."
source: "concept/concept.html#estimate"
statement: >
  An ID shall never be renamed, and never be reused after the file that held it is deleted.
rationale: >
  Code, tests and pull requests point to IDs, so a reused or renamed ID would silently break the trail.
acceptance:
  - "Static: after the commit in gates_after, git log --diff-filter=R -- projects/ lists no rename of a feature, requirement or spec file."
links:
  spec: null
---

validate checks the reuse of a deleted ID (req_req_trail_0154).
