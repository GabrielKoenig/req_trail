---
id: spec_req_trail_0005
title: Skill req-trail-requirements
feature: feature_req_trail_20
version: 1
covers: req_req_trail_0201@1
estimate_days: 0.25
---

## Architecture

`.claude/skills/req-trail-requirements/SKILL.md` is a skill that the maintainer starts by name. Its seven steps lead
from reading the accepted request to handing over the G1 pull request; each ends on a check the agent can see. It
links the templates and names the requirements whose rules it applies.

## Interfaces

It reads the request issue as `docs/agents/issue_tracker.md` says, writes `features/`, `requirements/` and, for
`req_trail`, the planner figures, and runs `npm run concept_data` and `npm run check_concept_data`.

## Decisions

### ADR 1: Started by the maintainer

The skill is started by the maintainer (`disable-model-invocation: true`): each gate step is a deliberate start, and the
skill costs no context while unused.

- Rejected: a skill the agent may start on its own.

### ADR 2: Pointers to the templates

The skill points to the templates and the requirement IDs.

- Rejected: listing the fields in the skill, a second list beside the schemas (`req_req_trail_0141`).

### ADR 3: Planner figures in the G1 pull request

The planner figures travel in the G1 pull request as a named exception, until the conflict between `req_req_trail_0185`
and `req_req_trail_0190` is settled.

- Rejected: a pull request of no gate for one entry of the planner, which splits the G1 review of a feature in two.

## Libraries considered

| Part | Library | Release, licence, use | Decision |
|---|---|---|---|
| From request to spec | to-spec of mattpocock/skills | v1.3.2, MIT | Rejected: it writes a spec into an issue, while reqTrail keeps requirements as files |
| From request to spec | /speckit.specify of github/spec-kit | v1.4.8, MIT | Rejected: its own spec format and folder |
| Writing the skill | writing-for-agents of mattpocock/skills | v1.3.2, MIT | Used |

## Risks

The agent may fill a field wrongly or split the need badly. validate and the concept data check fail the format; the
G1 review judges the content. The Integration test counts the format fixes that the feature's metric measures.

## Review

No review: `req_req_trail_0201` carries none.
