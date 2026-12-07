---
id: spec_req_trail_0009
title: No issue body before the specs
feature: feature_req_trail_20
version: 1
covers: req_req_trail_0205@1
estimate_days: 0.25
---

## Architecture

Before it prints, `work_package_issue.js` checks that a spec at the ref covers every requirement of the feature. It
lists every requirement without one on standard error, prints nothing to standard output and exits with 1. A spec that
covers an older version of its requirement passes with a warning that the link is suspect.

## Interfaces

The message names each requirement and the ref it was read from, for example `req_recipe_box_0003 has no spec on
origin/main`.

## Decisions

### ADR 1: All gaps in one run

The script lists every requirement without a spec before it stops.

- Rejected: stopping at the first gap, which needs one run per gap.

### ADR 2: Only merged specs count

A spec in an open pull request does not count, because building starts after G2.

- Rejected: counting specs in open pull requests, which would let the build start before G2.

## Libraries considered

| Part | Library | Release, licence, use | Decision |
|---|---|---|---|
| Reading the files | The loader of work package 3 | See `spec_req_trail_0008` | Used |

## Risks

A spec merged after the run is not seen until the next run. The maintainer runs the script right before creating the
issue.

## Review

No review: `req_req_trail_0205` carries none.
