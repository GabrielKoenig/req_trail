---
id: spec_req_trail_0006
title: Skill req-trail-spec
feature: feature_req_trail_20
version: 1
covers: req_req_trail_0202@1
estimate_days: 0.25
---

## Architecture

`.claude/skills/req-trail-spec/SKILL.md` is a skill that the maintainer starts by name. Its six steps read what G1
approved, research the parts, write the feature concept page with its seams using codebase-design, write an ADR for each
decision and one spec per requirement, run the checks and hand over the G2 pull request. The concept page comes first
and fixes the seams once for the whole feature, so the specs do not each draw their own test boundaries.

## Interfaces

It reads the feature, its requirements on `main`, `GLOSSARY.md`, the ADRs of the project and the overview concept, and
writes `concepts/<feature id>.html`, `adr/` and `specs/`.

## Decisions

- [adr_req_trail_0005](../adr/adr_req_trail_0005.md): The reqTrail skills start only by name
- [adr_req_trail_0007](../adr/adr_req_trail_0007.md): Requirement files stay as G1 approved them
- [adr_req_trail_0008](../adr/adr_req_trail_0008.md): Agents never approve a gate

## Libraries considered

| Part | Library | Release, licence, use | Decision |
|---|---|---|---|
| Research and module design | research and codebase-design of mattpocock/skills | v1.3.2, MIT | Used |
| Technical plan | /speckit.plan of github/spec-kit | v1.4.8, MIT | Rejected: its own plan format next to the specs |
| Design document | design.md of Kiro | A product, its code not open source | Rejected: its own folder format |

## Risks

Seams named on the page may not fit the code once it is written. The tickets build against the seams, and a change to
a seam is a new version of the concept and the specs, reviewed again at G2.

## Review

No review: `req_req_trail_0202` carries none.
