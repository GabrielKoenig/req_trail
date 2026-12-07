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
approved, research the parts, write the feature concept page with its seams using codebase-design, write one spec per
requirement, run the checks and hand over the G2 pull request.

## Interfaces

It reads the feature, its requirements on `main`, `GLOSSARY.md` and the overview concept, and writes
`concepts/<feature id>.html` and `specs/`.

## Decisions

### ADR 1: The concept page first

The concept page comes first and fixes the seams once for the whole feature.

- Rejected: specs first, each with its own test boundaries.

### ADR 2: Requirement files stay as G1 approved them

The spec's `covers` is the link between a spec and its requirement.

- Rejected: setting `links.spec` in the requirement from a G2 pull request, which would mix gates
  (`req_req_trail_0190`).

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
