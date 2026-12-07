---
id: req_req_trail_0217
title: The form of an ADR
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
  validate shall fail an ADR whose ID does not match its file name, whose front matter holds a key other than id, title,
  feature and supersedes, or whose body lacks the sections Context, Decision and Rejected with at least one rejected
  alternative.
rationale: >
  One form lets a reader, the overview and the index find the same parts in every decision.
acceptance:
  - "Static: templates/adr.md shows the keys id, title, feature and supersedes and the sections Context, Decision, Rejected and Consequences."
  - "Unit: an ADR without a section Rejected fails, and the message names the file."
  - "Unit: an ADR with the line status: accepted fails, and the message says that the index derives the status."
  - "Unit: an ADR whose supersedes names an ADR that does not exist in its project fails."
  - "Unit: an ADR with the sections Context, Decision and Rejected and no section Consequences passes."
links:
  spec: null
---

The form follows the ADR format of the plugin's domain-modeling skill, with Rejected required and no status
(adr_req_trail_0011, adr_req_trail_0012). A decision earns an ADR when it is hard to reverse, surprising without context
and the result of a real trade-off; the check sees only the form.
