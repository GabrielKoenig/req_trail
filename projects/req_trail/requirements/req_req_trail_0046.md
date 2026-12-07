---
id: req_req_trail_0046
title: Status from events
feature: feature_req_trail_04
owner: "@GabrielKoenig"
version: 1
priority: must
type: functional
category: ""
depends_on: [req_req_trail_0005@1]
reviews: []
reviews_reason: "Reads repository files and pull request events; handles appear only as GitHub already shows them."
source: "concept/concept.html#estimate"
statement: >
  build_index shall derive each requirement's status from GitHub events: a draft pull request gives Draft, a pull
  request ready for review In review, its merge Approved, the merge of its spec Specified, the merge of a pull request
  that implements it Implemented, and the merge of its acceptance record Verified.
rationale: >
  Only the events of the gates in GitHub show where a requirement really stands.
acceptance:
  - "Unit: one fixture per event (draft pull request, ready for review, merged, spec merged, implements merged, acceptance merged) yields Draft, In review, Approved, Specified, Implemented and Verified."
  - "Unit: a Verified requirement whose version 2 is merged shows Approved."
  - "Unit: merging version 2 of the spec that covers an Implemented requirement, whose own version stays the same, leaves it Implemented."
  - "Unit: a requirement whose spec is only in an open pull request stays Approved, and shows Specified once that pull request is merged."
  - "Unit: passing test results for a Specified requirement whose implementing code pull request is not merged yet leave it Specified."
links:
  spec: null
---

The status is the furthest stage reached at the current version. The criteria cover a new version after Verified, a
spec change alone, a spec that is not merged yet and test results that arrive before the code.
