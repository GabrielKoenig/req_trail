---
id: spec_req_trail_0013
title: ADR form in validate
feature: feature_req_trail_20
version: 1
covers: req_req_trail_0217@1
estimate_days: 0.25
---

## Architecture

validate reads the section Decisions of each spec in the pull request with the Markdown parser of work package 3. The
section says None or holds level-3 headings `ADR <n>: <title>`, numbered from 1, each followed by a text and a list
item that starts with `Rejected:`. A list item outside an ADR, a missing line Rejected or a gap in the numbers fails
with the spec ID and the number of the ADR.

## Interfaces

The form of `templates/spec.md`:

```markdown
### ADR 1: <the decision, in a few words>

<One to three sentences: the context, what was decided and why.>

- Rejected: <each alternative, and why not>
- Consequences: <only when they are not obvious>
```

`build_concept_data.js` reads the same form for the decisions table of the overview (`spec_req_trail_0011`).

## Decisions

### ADR 1: ADRs live inside the spec

A decision belongs to the requirement whose spec makes it, and it passes G2 with that spec. The skills' ADRs get a
home without a second folder.

- Rejected: `docs/adr/` with one file per decision, the plugin's default, a second home that drifts from the specs
  (`req_req_trail_0206`).

### ADR 2: No status line

The spec's version and its G2 merge already say whether a decision holds; a changed decision raises the version of
its spec.

- Rejected: the status of the plugin's format and of MADR (proposed, accepted, superseded), a second status beside
  the one the index derives.

### ADR 3: Rejected is required

The decisions table of the overview has a column Rejected, and a decision without an alternative is no trade-off.

- Rejected: considered options as an optional part, as in the plugin's format.

## Libraries considered

| Part | Library | Release, licence, use | Decision |
|---|---|---|---|
| ADR form | ADR format of the domain-modeling skill | Plugin `mattpocock-skills`, pinned by `req_req_trail_0198` | Used, with Rejected required and without status |
| ADR form | MADR | 4.0.0 (2024-09-17), MIT or CC0-1.0, 2.7k stars | Rejected: no release in the last 12 months, and more sections than one decision needs |
| ADR form | The ADR of Michael Nygard (2011) | No releases; the format most ADR tools start from | Rejected as the template: its status duplicates the gate; its title, context and decision live on in the form |
| Markdown parsing | The parser of work package 3 | Chosen in the spec of validate | Used: no second parser |

## Risks

The check sees the form, not whether a decision deserves an ADR. The three tests, hard to reverse, surprising without
context and a real trade-off, stay with the architecture owner at the design review.

## Review

No review: `req_req_trail_0217` carries none.
