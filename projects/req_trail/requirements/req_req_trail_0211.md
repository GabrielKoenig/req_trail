---
id: req_req_trail_0211
title: arc42 and C4 for the overview concept
feature: feature_req_trail_01
owner: "@GabrielKoenig"
version: 1
priority: must
type: constraint
category: ""
depends_on: []
reviews: []
reviews_reason: "Defines the structure of a page; no personal data, credentials or permissions."
source: "concept/architecture.html#decisions"
statement: >
  The overview concept of reqTrail shall follow the twelve sections of arc42, and its diagrams shall follow the levels
  of the C4 model.
rationale: >
  Reviewers already know both, so we reuse them instead of inventing a structure of our own.
acceptance:
  - "Static: concept/architecture.html has twelve sections with the ids goals, constraints, context, strategy, blocks, runtime, deployment, concepts, decisions, quality, risks and glossary, in this order."
  - "Static: the subtitle of each section that holds a diagram names its C4 level."
links:
  spec: null
---
