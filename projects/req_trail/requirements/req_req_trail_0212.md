---
id: req_req_trail_0212
title: Files in the folder of their kind
feature: feature_req_trail_03
owner: "@GabrielKoenig"
version: 1
priority: must
type: functional
category: ""
depends_on: []
reviews: []
reviews_reason: "Defines file formats only; no personal data, credentials or permissions."
source: "concept/architecture.html#concepts"
statement: >
  validate shall fail a file under `projects/<project>/` that is neither project.yml, roles.yml nor metrics.yml nor a
  file directly in the folder of its kind: features/, concepts/, requirements/, specs/, adr/ or acceptance/.
rationale: >
  A file in one folder per kind keeps its path when its requirement moves to another feature, and every tool finds it
  without searching.
acceptance:
  - "Unit: requirements/req_recipe_box_0001.md passes, while features/req_recipe_box_0001.md and requirements/feature_recipe_box_01/req_recipe_box_0001.md fail."
  - "Unit: a file notes.md at the top of the project folder fails."
  - "Unit: adr/adr_recipe_box_0001.md and roles.yml pass."
---
