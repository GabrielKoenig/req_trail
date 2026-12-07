---
id: spec_req_trail_0015
title: Unchanged ADRs in validate
feature: feature_req_trail_20
version: 1
covers: req_req_trail_0219@1
estimate_days: 0.125
---

## Architecture

validate lists the paths that a pull request modifies, renames or deletes against its merge base with `git diff
--name-status`. A path under `projects/<project>/adr/` that exists on `main` fails, unless the pull request carries the
label `editorial`. The message names the ADR and says to write a new ADR that names it under `supersedes`. Adding an ADR
always passes this rule.

## Interfaces

No new interface: validate reads the labels of the pull request from its event, as for `req_req_trail_0155`.

## Decisions

- [adr_req_trail_0010](../adr/adr_req_trail_0010.md): A merged ADR never changes

## Libraries considered

| Part | Library | Release, licence, use | Decision |
|---|---|---|---|
| Changed paths | Git (`git diff --name-status`) | Part of every runner | Used: no library needed |

## Risks

The label `editorial` could carry a change of meaning. The gatekeeper sees the label and the diff in the review, as for
requirements and specs. A push to `main` without a pull request bypasses validate; the branch protection of work package
5 blocks it.

## Review

No review: `req_req_trail_0219` carries none.
