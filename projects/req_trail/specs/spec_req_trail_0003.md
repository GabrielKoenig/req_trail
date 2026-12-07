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
that each exists. In `docs/agents/domain.md` it looks for `GLOSSARY.md`, the section Decisions of a spec and
`docs/adr/`.

## Interfaces

The skills of the plugin read the section Agent skills of `CLAUDE.md` to find `docs/agents/issue_tracker.md` and
`docs/agents/domain.md`.

## Decisions

### ADR 1: Setup files written by hand

The files that the plugin's setup skill would write are written by hand, with snake case names and decisions in specs.

- Rejected: running setup-matt-pocock-skills, which writes `issue-tracker.md` and a layout with `docs/adr/`.

### ADR 2: File names follow this repo

The skills find the files through the section, so their names follow this repo.

- Rejected: the plugin's file names as a tool exception.

## Libraries considered

| Part | Library | Release, licence, use | Decision |
|---|---|---|---|
| Parsing Markdown | markdown-it | 15.0.3 (2026-10), MIT, 22k stars | Used: the Markdown parser of the engine (architecture, section 4) |

## Risks

A later release of the plugin may read a fixed path instead of the section. The Integration tests of the three skills
run again at every pin change and would show it.

## Review

No review: `req_req_trail_0199` carries none.
