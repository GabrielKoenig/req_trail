---
id: req_req_trail_0218
title: Specs link their ADRs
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
  validate shall fail a spec whose section Decisions is neither None nor a list of links to ADRs of its project, each
  followed by the title of the ADR it links, and a spec of a constraint whose section Decisions says None.
rationale: >
  A decision that several specs follow is then written once, and no spec can quote it differently from its ADR.
acceptance:
  - "Static: templates/spec.md shows the section Decisions as a list of links to ADRs."
  - "Unit: a spec whose section Decisions holds the heading ADR 1 fails, and the message names templates/adr.md."
  - "Unit: a spec that links adr_recipe_box_0009, which does not exist, fails and names the spec."
  - "Unit: an item whose text differs from the title of the ADR it links fails."
  - "Unit: a spec of a functional requirement whose section Decisions says None passes."
  - "Unit: a spec of a requirement of type constraint whose section Decisions says None fails, and the message asks for the ADR of the decision."
---

A smaller choice that matters to one requirement only is part of the section Architecture of its spec and needs no ADR.
