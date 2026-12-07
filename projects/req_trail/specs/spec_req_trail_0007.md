---
id: spec_req_trail_0007
title: Skill req-trail-acceptance
feature: feature_req_trail_20
version: 1
covers: req_req_trail_0203@1
---

## Architecture

`.claude/skills/req-trail-acceptance/SKILL.md` is a skill that the maintainer starts by name. Its six steps check that
the requirement is ready, check who opens the pull request (`req_req_trail_0109`), collect the evidence as one CI run or
test record per kind of check, each naming the criteria it covers, write the acceptance record, run the checks, and open
the G3 pull request with a review requested from the gatekeeper. The evidence is stored in the record itself
(`req_req_trail_0112`), since links to CI runs expire.

## Interfaces

It reads the requirement, its spec, the implementing pull requests and their CI runs, and writes
`acceptance/<requirement id>.md` from `templates/acceptance.md`.

## Decisions

- [adr_req_trail_0005](../adr/adr_req_trail_0005.md): The reqTrail skills start only by name
- [adr_req_trail_0008](../adr/adr_req_trail_0008.md): Agents never approve a gate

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
