---
id: adr_req_trail_0014
title: Generated changes travel with their sources
feature: feature_req_trail_05
supersedes: []
---

## Context

After every change in `projects/`, `npm run concept_data` rewrites `concept/concept_data.js`, a file of no gate, and the
table requirements_to_specs inside each feature concept, a file of G2, and both are committed with the change
(`req_req_trail_0152`). A G1 pull request that changes a requirement therefore touches both, while a pull request
carries the files of one gate only (`req_req_trail_0190`).

## Decision

What `npm run concept_data` writes counts with the files it comes from, so validate leaves those changes out when it
sorts a pull request into its gate.

## Rejected

- A pull request of no gate after each gate merge, which leaves `main` with stale generated files in between.
- Generated files left out of Git and built in CI, which breaks the concept pages that read them straight from the
  repository.

## Consequences

validate has to tell a generated change from a hand edit: it runs the script on the sources of the pull request and
compares the result.
