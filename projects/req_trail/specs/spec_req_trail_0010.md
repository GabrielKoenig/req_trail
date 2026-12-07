---
id: spec_req_trail_0010
title: No docs/adr/ in validate
feature: feature_req_trail_20
version: 1
covers: req_req_trail_0206@1
estimate_days: 0.25
---

## Architecture

validate gets the paths that a pull request adds. A path under `docs/adr/` fails with a message that names the section
Decisions of a spec and `req_req_trail_0206`.

## Interfaces

No new interface: the rule joins the path rules of validate.

## Decisions

### ADR 1: Decisions only in the specs

Every ADR lives in the section Decisions of a spec.

- Rejected: an ADR folder beside the specs, a second home for the same decisions.

### ADR 2: The rule in validate

The rule sits in validate with the other path rules.

- Rejected: a workflow of its own.

## Libraries considered

| Part | Library | Release, licence, use | Decision |
|---|---|---|---|
| Decision records | MADR | 4.0.0 (2024-09-17), MIT or CC0-1.0, 2.7k stars | Rejected: no release in the last 12 months, and a second home for decisions |
| Decision records | adr-tools | 3.0.0 (2018-07-25), licence of its own, 5.8k stars | Rejected: no release in years, and a second home for decisions |

## Risks

A decision record under another folder name passes the check. The skills create `docs/adr/` when they create one, so
that is the case the rule covers; any other place is left to the review.

## Review

No review: `req_req_trail_0206` carries none.
