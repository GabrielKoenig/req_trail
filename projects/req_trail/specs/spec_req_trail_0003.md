---
id: spec_req_trail_0003
title: Agent skills section and domain doc
feature: feature_req_trail_20
version: 1
covers: req_req_trail_0199@1
estimate_days: 0.125
---

## Architecture

`agent_docs_check.js` finds the heading Agent skills in `CLAUDE.md`, collects the paths in its code spans and checks
that each exists. In `docs/agents/domain.md` it looks for `GLOSSARY.md`, `projects/<project>/adr/` and
`docs/adr/`.

## Interfaces

The skills of the plugin read the section Agent skills of `CLAUDE.md` to find `docs/agents/issue_tracker.md` and
`docs/agents/domain.md`.

## Decisions

- [adr_req_trail_0003](../adr/adr_req_trail_0003.md): The plugin's setup files written by hand

## Libraries considered

| Part | Library | Release, licence, use | Decision |
|---|---|---|---|
| Parsing Markdown | markdown-it | 15.0.3 (2026-10), MIT, 22k stars | Used: the Markdown parser of the engine (architecture, section 4) |

## Risks

A later release of the plugin may read a fixed path instead of the section. The Integration tests of the three skills
run again at every pin change and would show it.

## Review

No review: `req_req_trail_0199` carries none.
