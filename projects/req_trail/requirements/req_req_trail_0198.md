---
id: req_req_trail_0198
title: Agent skills from a pinned marketplace
feature: feature_req_trail_20
owner: "@GabrielKoenig"
version: 1
priority: must
type: functional
category: ""
depends_on: []
reviews: [security]
reviews_reason: "The settings load third-party skills into the agent of every maintainer, so the security reviewer checks their source and version."
source: "projects/req_trail/features/feature_req_trail_20.md"
statement: >
  `.claude/settings.json` shall declare the marketplace mattpocock/skills pinned to a release tag, and enable from it
  only the plugin mattpocock-skills.
rationale: >
  A declared and pinned source gives every maintainer the same skills, and a new version reaches them only through a
  reviewed pull request.
acceptance:
  - "Static: .claude/settings.json passes the JSON schema of the Claude Code settings published on schemastore.org."
  - "Static: the marketplace source names the repo mattpocock/skills with a ref of the form v<major>.<minor>.<patch>, and enabledPlugins holds only mattpocock-skills@mattpocock."
links:
  spec: null
---
