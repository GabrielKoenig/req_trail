---
id: spec_req_trail_0001
title: Skill table in the guide
feature: feature_req_trail_20
version: 1
covers: req_req_trail_0197@1
estimate_days: 0.25
---

## Architecture

`agent_docs_check.js` reads `contributing.md` with markdown-it, finds the table whose first column holds G0, G1, G2,
Build and G3, and collects the skill names in its last column. A name passes when `.claude/skills/<name>/SKILL.md`
exists, or when the `skills` list in `.claude-plugin/plugin.json` of the marketplace repo, at the ref that
`.claude/settings.json` pins, holds it.

## Interfaces

`node tools/agent_docs_check.js [--root <folder>]` runs every check of the agent documents and exits with 1 and one
line per problem, each naming the file and the requirement. It reads the plugin's `plugin.json` with `git archive
--remote` or a shallow clone of the pinned tag, cached per ref.

## Decisions

### ADR 1: One check for all agent documents

One tool checks every agent document: the guide, the settings, the Agent skills section, the glossary and the pointers.

- Rejected: one script per check, five readers of the same files.

### ADR 2: Skill names from the plugin

The skill names of the plugin come from its `plugin.json` at the pinned ref.

- Rejected: a list of those names kept in this repo, a second list that drifts from the plugin.

## Libraries considered

| Part | Library | Release, licence, use | Decision |
|---|---|---|---|
| Parsing Markdown | markdown-it | 15.0.3 (2026-10), MIT, 22k stars | Used: the Markdown parser of the engine (architecture, section 4) |
| Parsing Markdown | remark (unified) | Maintained, MIT, wide use | Rejected: a second parser for the same job |
| Finding the table | Regular expressions over the lines | None | Rejected: tables with code spans make line patterns fragile |

## Risks

A new release of the plugin may rename a skill. The check then fails in the pull request that raises the pin, which is
where the guide has to change anyway. Without network access the check fails with that reason instead of passing.

## Review

No review: `req_req_trail_0197` carries none.
