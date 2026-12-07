---
id: spec_req_trail_0007
title: Skill req-trail-acceptance
feature: feature_req_trail_20
version: 1
covers: req_req_trail_0203@1
estimate_days: 0.25
---

## Architecture

`.claude/skills/req-trail-acceptance/SKILL.md` is a skill that the maintainer starts by name. Its six steps check that
the requirement is ready, check who opens the pull request (`req_req_trail_0109`), collect the evidence per criterion
as a CI run or a test record, write the acceptance record, run the checks, and open the G3 pull request with a review
requested from the gatekeeper.

## Interfaces

It reads the requirement, its spec, the implementing pull requests and their CI runs, and writes
`acceptance/<requirement id>.md` from `templates/acceptance.md`.

## Decisions

- The agent ends at an open pull request with a review requested. Rejected: an agent that approves, since G3 is a
  person's decision.
- The evidence is stored in the record (`req_req_trail_0112`). Rejected: links to CI runs, which expire.

## Libraries considered

| Part | Library | Release, licence, use | Decision |
|---|---|---|---|
| Opening the pull request | GitHub CLI | Maintained by GitHub, MIT | Used |
| Test results | JUnit XML | The common report format of test tools | Used (`req_req_trail_0087`) |

## Risks

The person who runs the skill may be the developer of the change. Step 2 stops and asks, and `gate_check` fails such a
pull request once work package 16 builds it.

## Review

No review: `req_req_trail_0203` carries none.
