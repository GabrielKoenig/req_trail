---
id: adr_req_trail_0004
title: The glossary in the plugin's format, with rules only by reference
feature: feature_req_trail_20
supersedes: []
---

## Context

The plugin's domain-modeling skill reads and writes a glossary of the domain terms. The words of reqTrail used to sit in
section 12 of `concept/architecture.html`, and its rules sit in the requirements.

## Decision

`GLOSSARY.md` follows the format of the domain-modeling skill, with an added line `_Rules_` that names the requirements
holding the rules of a term. A rule never goes into an entry.

## Rejected

- The term table in section 12 of `concept/architecture.html` as the glossary, a second home; that section now points to
  `GLOSSARY.md`.
- Rules written into the entries, which would say each rule twice.
