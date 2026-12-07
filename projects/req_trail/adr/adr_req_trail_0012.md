---
id: adr_req_trail_0012
title: The plugin's ADR form, with Rejected required
feature: feature_req_trail_20
supersedes: []
---

## Context

The plugin's ADR is a title and one to three sentences, with optional considered options and consequences. MADR adds
decision drivers, options with their pros and cons, and a confirmation.

## Decision

An ADR has a title and the sections Context, Decision and Rejected, and a section Consequences only when the
consequences are not obvious. Rejected is required: a decision without an alternative is no trade-off, and the decisions
table of the overview has a column Rejected.

## Rejected

- Considered options as an optional part, as in the plugin's format.
- The full template of MADR, with more sections than one decision needs.
