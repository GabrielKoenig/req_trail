---
# One file per decision, at projects/<project>/adr/<id>.md, approved at G2 with the first spec that links it. Write one
# only for a choice that is hard to reverse, would surprise a reader without context and came from a real trade-off.
# Once on main it never changes: a changed decision is a new ADR that names this one under supersedes. No status and
# no date: the index derives both from Git.
id: adr_<project>_<nnnn>
title: <the decision, in a few words>
feature: feature_<project>_<nn>   # the feature whose G2 pull request brings it
supersedes: []                    # the ADRs this one replaces, for example [adr_<project>_<nnnn>]
---

## Context

<The facts and limits that make a decision necessary.>

## Decision

<What was decided and why, in one to three sentences.>

## Rejected

- <each alternative, and why not>

## Consequences

<Only when they are not obvious; leave the section out otherwise.>
