---
id: req_req_trail_0221
title: English with made-up examples
feature: feature_req_trail_01
owner: "@GabrielKoenig"
version: 1
priority: must
type: non_functional
category: ""
depends_on: []
reviews: []
reviews_reason: "Text in the repository; it keeps real names out of it."
source: "contributing.md"
statement: >
  Every file of the engine repo shall be written in English, and every example outside projects/req_trail shall use
  made-up names, with handles of one lower-case word and an optional number.
rationale: >
  Readers from any team can follow the files, and an example that names no real person, organisation or system leaks
  nothing once the repo is public.
acceptance:
  - "Static: every owner value and every handle in a roles.yml outside projects/req_trail matches ^@[a-z]+[0-9]*$."
  - "Manual: the reviewer finds no text in another language, and no real person, organisation or internal system outside projects/req_trail."
---

The examples use the made-up code repos recipe_box and bike_rental and handles such as `@owner1`. The one exception is
reqTrail's own project: projects/req_trail names the real repo and the maintainers' GitHub handles. The names of other
products, such as sphinx-needs, are not examples.

## Manual test

**Who:** the reviewer of the pull request, who did not write it.

1. Open the files that the pull request adds or changes outside projects/req_trail.
2. Look for text in another language and for the name of a real person, organisation, employer, internal system or
   customer.

**Passes when:** every file is in English and every name in an example is made up.
