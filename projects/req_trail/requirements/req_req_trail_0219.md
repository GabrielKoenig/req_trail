---
id: req_req_trail_0219
title: A merged ADR never changes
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
  validate shall fail a pull request that changes, renames or deletes an ADR that is on main.
rationale: >
  A decision that is replaced instead of edited keeps the trail of what was decided before and why it changed.
acceptance:
  - "Unit: a pull request that edits the section Decision of adr_recipe_box_0001 on main fails, and the message says to write a new ADR that names it under supersedes."
  - "Unit: a pull request that deletes adr_recipe_box_0001 fails."
  - "Unit: a pull request that fixes a typo in adr_recipe_box_0001 fails, even with the label editorial."
  - "Unit: a pull request that adds adr_recipe_box_0002 with supersedes: [adr_recipe_box_0001] passes."
---

Unlike a requirement or a spec (req_req_trail_0155), an ADR takes no editorial change: it has no version, so a reference
to it names none (req_req_trail_0027), and that holds only while its file never changes. A real mistake is corrected by
a new ADR that supersedes it.
