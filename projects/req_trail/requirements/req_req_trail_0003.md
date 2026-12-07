---
id: req_req_trail_0003
title: ID formats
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
  Every ID shall have the form `feature_<project>_<nn>`, `req_<project>_<nnnn>` or `spec_<project>_<nnnn>`, where
  `<project>` is the name of the project folder that holds the file.
rationale: >
  Fixed ID formats let the checks and the index recognise each kind of file by its name alone.
acceptance:
  - "Static: the id of every feature, requirement and spec file under projects/ matches ^(feature_[a-z0-9_]+_[0-9]{2}|req_[a-z0-9_]+_[0-9]{4}|spec_[a-z0-9_]+_[0-9]{4})$, and its project part equals the name of its project folder."
links:
  spec: null
---
