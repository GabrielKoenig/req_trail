---
id: spec_req_trail_0004
title: Glossary check
feature: feature_req_trail_20
version: 1
covers: req_req_trail_0200@1
estimate_days: 0.125
---

## Architecture

`agent_docs_check.js` splits `GLOSSARY.md` into entries at each line `**<term>**:`, counts the sentence ends in the
lines between the term and its `_Avoid_` or `_Rules_` line, and checks every `req_<project>_<nnnn>` it names against
the requirement files, read through the loader of work package 3.

## Interfaces

An entry is the term in bold with a colon, one or two sentences, then optionally `_Avoid_:` with the words to avoid
and `_Rules_:` with requirement IDs in code spans.

## Decisions

### ADR 1: The plugin's glossary format, with a line Rules

The glossary follows the format of the plugin's domain-modeling skill, with an added `_Rules_` line that points to the
requirements.

- Rejected: the term table in section 12 of `concept/architecture.html` as the glossary, a second home; that section now
  points to `GLOSSARY.md`.

### ADR 2: No rules in an entry

A rule never goes into an entry; the entry names the requirement that holds it.

- Rejected: rules written into the entries, which would say each rule twice.

## Libraries considered

| Part | Library | Release, licence, use | Decision |
|---|---|---|---|
| Glossary format | GLOSSARY-FORMAT.md of mattpocock/skills | v1.3.2, MIT | Used |
| Vocabulary model | SKOS (W3C) | A W3C Recommendation, free to use | Rejected: a model for linked data, far more than a list of terms that agents read |

## Risks

Counting sentence ends is fooled by an abbreviation with a full stop. Names are written out in full
(`req_req_trail_0008`), so abbreviations are rare, and the check names the entry it rejects.

## Review

No review: `req_req_trail_0200` carries none.
