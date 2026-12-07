---
id: spec_req_trail_0011
title: Decisions table from the ADRs
feature: feature_req_trail_20
version: 1
covers: req_req_trail_0207@1
estimate_days: 0.5
---

## Architecture

`build_concept_data.js` reads the ADRs in `projects/req_trail/adr/`, leaves out each one that another ADR names under
`supersedes`, and writes the rows of the decisions table of `concept/architecture.html` between `<!-- generated:
decisions -->` and `<!-- end generated -->`. `npm run check_concept_data` fails when the table differs. The script
already writes the tables of requirements to specs; the index builder of work package 4 takes it over with the rest.
Every ADR that is not superseded gets a row, since a choice that matters to one requirement only stays in its spec and
is no ADR.

## Interfaces

Each ADR fills one row: its title the column Decision, its section Rejected the column Rejected, its section Decision
the column Why, and the specs that link it the column Where. The rows written by hand stay below the generated ones,
marked as moving, until each has its ADR.

## Decisions

- [adr_req_trail_0009](../adr/adr_req_trail_0009.md): ADRs in the folder adr of each project

## Libraries considered

| Part | Library | Release, licence, use | Decision |
|---|---|---|---|
| Reading the ADRs | yaml | 2.9.1, ISC, wide use | Used, as in the rest of the script |

## Risks

An ADR without the sections the table needs would give an empty row. The script fails with the ADR ID instead of
skipping it.

## Review

No review: `req_req_trail_0207` carries none.
