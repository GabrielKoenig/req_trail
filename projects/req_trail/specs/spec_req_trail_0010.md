---
id: spec_req_trail_0010
title: No docs/adr/ in validate
feature: feature_req_trail_20
version: 1
covers: req_req_trail_0206@1
estimate_days: 0.25
---

## Architecture

validate gets the paths that a pull request adds. A path under `docs/adr/` fails with a message that names
`projects/<project>/adr/` and `req_req_trail_0206`. The rule sits in validate with the other path rules, not in a
workflow of its own.

## Interfaces

No new interface: the rule joins the path rules of validate.

## Decisions

- [adr_req_trail_0009](../adr/adr_req_trail_0009.md): ADRs in the folder adr of each project

## Libraries considered

| Part | Library | Release, licence, use | Decision |
|---|---|---|---|
| Decision records | MADR | 4.0.0 (2024-09-17), MIT or CC0-1.0, 2.7k stars | Rejected: no release in the last 12 months, and a second home for decisions |
| Decision records | adr-tools | 3.0.0 (2018-07-25), licence of its own, 5.8k stars | Rejected: no release in years, and a second home for decisions |

## Risks

An ADR in another folder passes this check. The plugin's skills write to `docs/adr/` by default, so that is the case the
rule covers; an ADR elsewhere is left to the review and to the ID check of `req_req_trail_0008`.

## Review

No review: `req_req_trail_0206` carries none.
