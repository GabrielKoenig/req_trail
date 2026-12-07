---
id: spec_req_trail_0013
title: ADR form in validate
feature: feature_req_trail_20
version: 1
covers: req_req_trail_0217@1
estimate_days: 0.25
---

## Architecture

validate reads every ADR under `projects/<project>/adr/` that a pull request adds, with the YAML and Markdown parsers of
work package 3. The front matter passes a schema that allows only the keys id, title, feature and supersedes, so a
status line or a date fails with the hint that the index derives both. The ID must match the file name and the project
of its folder, and each entry of `supersedes` must name an ADR of the same project. The body must hold the level-2
sections Context, Decision and Rejected in this order, with at least one list item under Rejected, and may end with
Consequences. Each problem names the file and the section.

## Interfaces

The form of `templates/adr.md`:

```markdown
---
id: adr_<project>_<nnnn>
title: <the decision, in a few words>
feature: feature_<project>_<nn>
supersedes: []
---

## Context

<The facts and limits that make a decision necessary.>

## Decision

<What was decided and why, in one to three sentences.>

## Rejected

- <each alternative, and why not>

## Consequences

<Only when they are not obvious.>
```

`build_concept_data.js` reads the same form for the decisions table of the overview (`spec_req_trail_0011`), and
build_index for the status of each ADR (`spec_req_trail_0016`).

## Decisions

- [adr_req_trail_0011](../adr/adr_req_trail_0011.md): The status of an ADR comes from Git
- [adr_req_trail_0012](../adr/adr_req_trail_0012.md): The plugin's ADR form, with Rejected required

## Libraries considered

| Part | Library | Release, licence, use | Decision |
|---|---|---|---|
| ADR form | ADR format of the domain-modeling skill | Plugin `mattpocock-skills`, pinned by `req_req_trail_0198` | Used, with Context, Decision and Rejected as sections, Rejected required, and no status |
| ADR form | MADR | 4.0.0 (2024-09-17), MIT or CC0-1.0, 2.7k stars | Rejected: no release in the last 12 months, and more sections than one decision needs |
| ADR form | The ADR of Michael Nygard (2011) | No releases; the format most ADR tools start from | Rejected as the template: its status line would change a merged ADR; its title, context, decision and consequences live on in the form |
| ADR files | adr-tools | 3.0.0 (2018-07-25), licence of its own, 5.8k stars | Rejected: no release in years; its shell scripts write `doc/adr/` with a status line |
| ADR files | log4brains | 1.1.0 (2024-12-17), Apache-2.0, 1.6k stars | Rejected: no release in the last 12 months, and a site of its own beside the explorer |
| Markdown parsing | The parser of work package 3 | Chosen in the spec of validate | Used: no second parser |

## Risks

The check sees the form, not whether a decision deserves an ADR. The three tests, hard to reverse, surprising without
context and a real trade-off, stay with the architecture owner at the design review.

## Review

No review: `req_req_trail_0217` carries none.
