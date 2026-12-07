---
id: req_req_trail_0109
title: The developer does not accept
feature: feature_req_trail_16
owner: "@GabrielKoenig"
version: 1
priority: must
type: functional
category: ""
depends_on: []
reviews: []
reviews_reason: "Checks approvals that GitHub already records; stores no new personal data."
source: "concept/concept.html#estimate"
statement: >
  gate_check shall fail an acceptance pull request that the developer of the change opened or approved, unless
  project.yml sets `solo_mode: true`, where build_index marks its merge as solo.
rationale: >
  Whoever built a change cannot be the one who confirms that it works.
acceptance:
  - "Unit: an acceptance pull request opened by the author of the implementing pull request fails."
  - "Unit: an acceptance pull request approved by that author fails."
  - "Unit: with solo_mode: true, an acceptance pull request opened by the author of the implementing pull request passes, and its merge shows the mark solo."
---

In solo mode the one maintainer is also the developer. The mark solo (req_req_trail_0165) shows every reader that no
second person confirmed the evidence.
