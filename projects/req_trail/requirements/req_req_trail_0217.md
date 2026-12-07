---
id: req_req_trail_0217
title: Decisions as ADRs in the spec
feature: feature_req_trail_20
owner: "@GabrielKoenig"
version: 1
priority: should
type: functional
category: ""
depends_on: [req_req_trail_0206@1]
reviews: []
reviews_reason: "Text in the repository; no personal data, credentials or permissions."
source: "projects/req_trail/features/feature_req_trail_20.md"
statement: >
  validate shall fail a spec whose section Decisions is neither None nor a series of ADRs, each with a heading ADR
  with its number and title, a text and a line Rejected.
rationale: >
  One form lets a reader find each choice, its reason and what was rejected, and lets the overview list the
  decisions without a second copy.
acceptance:
  - "Static: templates/spec.md shows the section Decisions as an ADR with a heading, a text and a line Rejected."
  - "Unit: validate fails a spec with an ADR that has no line Rejected, and the message names the spec and the ADR."
  - "Unit: validate fails a spec whose section Decisions holds a list item outside an ADR."
  - "Unit: validate passes a spec whose section Decisions says None."
links:
  spec: null
---

The form follows the ADR format of the plugin's domain-modeling skill, with Rejected required and no status: the
spec's version and its G2 merge say whether a decision holds. A decision earns an ADR when it is hard to reverse,
surprising without context and the result of a real trade-off; the check sees only the form.
