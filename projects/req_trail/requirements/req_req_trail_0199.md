---
id: req_req_trail_0199
title: Agent skills section in CLAUDE.md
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
  CLAUDE.md shall hold a section Agent skills that points to docs/agents/issue_tracker.md and docs/agents/domain.md,
  and domain.md shall name the section Decisions of a spec as the only place for decisions.
rationale: >
  The skills read this section to find the issue tracker and the domain files, so a missing pointer makes them guess.
acceptance:
  - "Static: CLAUDE.md has the heading Agent skills, and both files it names exist."
  - "Static: docs/agents/domain.md names GLOSSARY.md as the glossary and the section Decisions of a spec as the place for decisions, and says that there is no docs/adr/."
links:
  spec: null
---
