# Contributing to reqTrail

How a change moves from a request to a verified requirement, which agent skill helps at each step, and the principles
behind the rules. The rules themselves are requirements in `projects/req_trail/requirements/`; this guide names them.

## Principles

- **Safe by design.** A rule that matters is enforced by the system, not by a sentence someone has to remember: a schema
  or class that rejects wrong data, a check that fails the pull request, a test that names the requirement, a safe
  default. Prose explains why; it is never the only safeguard. Add the enforcement in the same change as the rule. If
  that is not possible yet, record the missing enforcement as a requirement or an issue, and say so.
- **Make the wrong thing impossible** rather than detecting it later: fixed value lists over free text, generated files
  over hand-kept copies, one source of truth over two lists that must agree.
- **Reuse before building.** Search for an established open-source library or standard before building a tool, parser,
  format, check or pattern (`req_req_trail_0149`). Signs of an established library: a release in the last 12 months,
  wide use, an organisation or more than one maintainer behind it, and a licence compatible with MIT; a library that
  misses one needs a reason.
- **One home per kind of content.** Words go in `GLOSSARY.md`, rules in requirements, the why in the concept pages,
  and decisions as ADRs in `projects/<project>/adr/`, linked from the specs. A decision that holds for the
  whole project is a constraint requirement whose spec links its ADR.

## From request to verified

Each gate is a decision with a named gatekeeper (`req_req_trail_0210`). An agent prepares the files; a person decides.

| Step | What happens | Files | Branch | Skill |
|---|---|---|---|---|
| G0 | Someone files a request issue; the requirements owner sets the label `accepted` | none | none | grill-me, to sharpen the request (optional) |
| G1 | The feature file, its planner figures and its requirements are written and reviewed | `features/`, `requirements/` | `idea/<project>/<feature>_issue<request>` | grill-with-docs, then req-trail-requirements |
| G2 | The feature concept with its seams, then one spec per requirement | `concepts/`, `adr/`, `specs/` | `concept/<project>/<feature>_<topic>` | req-trail-spec, which uses research and codebase-design |
| Build | The work package issue is generated; to-tickets splits it into tickets; each ticket is built on its own branch | code and tests | `dev/<project>/<feature>_issue<ticket>` | to-tickets, then implement for each ticket |
| G3 | The acceptance record holds the evidence; someone other than the developer opens the pull request, or in solo mode the developer, marked solo | `acceptance/` | `dev/<project>/<feature>_<topic>` | req-trail-acceptance |

- **Skills of the plugin `mattpocock-skills`** (grill-me, grill-with-docs, research, codebase-design, to-tickets,
  implement) come with `.claude/settings.json`, pinned to one release (`req_req_trail_0198`). Claude Code offers to
  install them when you trust the folder. The files that `setup-matt-pocock-skills` would write are already here, in
  `docs/agents/`.
- **The reqTrail skills** (req-trail-requirements, req-trail-spec, req-trail-acceptance) live in `.claude/skills/`. You
  start them by name; they fill the templates and never copy them.
- **One gate per pull request.** A pull request carries the files of one gate and one feature, or only files of no gate
  (`req_req_trail_0190`). Bundling all requirements of a feature is the normal case (`req_req_trail_0097`); a
  requirement that is not ready leaves the bundle and follows in a pull request of its own.
- **A G1 pull request closes its request** with `Closes #<issue>` (`req_req_trail_0191`).
- **Versions.** A requirement keeps version 1 until G1, and a spec until G2 (`req_req_trail_0175`). After that, a
  substantive change raises it by one; an editorial change keeps it and carries the label `editorial`
  (`req_req_trail_0155`). An ADR has no version: once merged it never changes, and a later ADR supersedes it
  (`req_req_trail_0219`).

## Branches

A branch name is `<phase>/<project>/<topic>`, or `<phase>/<project>/<feature>_<topic>` when the change belongs to a
feature, as in `concept/req_trail/concept_review` or `idea/recipe_box/feature_recipe_box_01_issue31`
(`req_req_trail_0150`).

- The phase is `idea` (G1), `concept` (G2), `dev` (G3), `release` (release notes and the value review) or
  `change_request` (a change to a requirement that has passed G1); `gates.yml` lists which phases each gate allows
  (`req_req_trail_0189`). The concept pages, rules and templates of this repo are `concept`; its code, tests and setup
  are `dev`.
- The feature is the feature's ID; a change that belongs to none leaves it out, so a topic never starts with
  `feature_`.
- The topic is `issue<number>` when the change closes an issue, otherwise a short name in lower snake case.

## Writing

- **English only.**
- **Generic content.** No real people, organisations, employers, internal systems or customers. Examples use the
  made-up code repos `recipe_box` and `bike_rental` and handles such as `@owner1`. The one exception is reqTrail's own
  project: `projects/req_trail/` names the real repo and the maintainers' GitHub handles, and later `roles.yml` and
  `CODEOWNERS` do the same.
- **Prose stays prose.** Headings, sentences, gate names (G0 to G3), statuses and role names are written normally; lower
  snake case is for names (`req_req_trail_0002`).
- **Handles.** GitHub user and organisation names cannot contain `_`, so example handles and organisations are one
  lower-case word, with a number where needed: `@owner1`, `@lead2`, `yourorg`.
