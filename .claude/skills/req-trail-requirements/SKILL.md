---
name: req-trail-requirements
description: Write the feature file, its planner figures and its requirements from an accepted request, ready for the G1 pull request.
disable-model-invocation: true
---

# reqTrail requirements

Turn an accepted request into the files of one G1 pull request: a feature file, its planner figures and one requirement
per testable behaviour. The format lives in the templates and the schemas: fill
[`templates/feature.md`](../../../templates/feature.md) and
[`templates/requirement.md`](../../../templates/requirement.md), keeping their keys and order.

## Steps

1. **Read the request.** Fetch the request issue as `docs/agents/issue_tracker.md` says, and check that it carries the
   label `accepted`. For reqTrail's own project the source may instead be a section of a concept page that the user
   names. Read `GLOSSARY.md`. Done when you can state the need in one sentence in the glossary's words and the user
   agrees with it. Open questions go to the user one at a time; grill-with-docs is the skill for a long list.

2. **Place the feature.** Read `projects/<project>/features/` and decide with the user whether the need extends a
   feature or needs a new one. A new feature takes the next number that no file has ever held: check
   `git log --diff-filter=D --name-only -- projects/<project>/` as well as the folder (`req_req_trail_0154`). Done when
   the feature ID is fixed.

3. **Write the feature file** from the template: the goal in one sentence, scope and non_scope, the request as origin
   (`#<issue>`), a metric with baseline, target and direction, the estimate in person-days of people's time while
   agents do the writing, code and tests, and depends_on as feature IDs that form no cycle (`req_req_trail_0183`).
   The body follows the other feature files of the project: the work package, the number of requirements, then
   background and risks.

4. **Write the planner figures**, for the project `req_trail` only: one entry in the JSON block `planner_figures` of
   `concept/concept.html`, with kind, low and high around the estimate, agent_hours, person and reuses
   (`req_req_trail_0185`). `concept.html` belongs to no gate, so this entry breaks one gate per pull request
   (`req_req_trail_0190`): tell the user, and keep it in the G1 pull request as a named exception until that conflict
   is settled.

5. **Write the requirements**, one file per testable behaviour, numbered from the next `req_<project>_<nnnn>` that no
   file has ever held. Each one passes these rules:
   - statement: one sentence with "shall", plain text, at most 80 words (`req_req_trail_0034`, `req_req_trail_0173`);
   - rationale: one sentence on why it exists (`req_req_trail_0010`);
   - acceptance: each criterion checkable on its own and starting with its test kind (`req_req_trail_0167`); a Manual
     criterion needs a section `## Manual test` with **Who:**, the steps and **Passes when:** (`req_req_trail_0214`);
   - type, category, priority and reviews from their fixed lists, with a reviews_reason in every case
     (`req_req_trail_0009`, `req_req_trail_0028`, `req_req_trail_0031`, `req_req_trail_0032`);
   - depends_on pinned (`req_req_trail_0027`) and only on features that the feature depends on (`req_req_trail_0184`);
   - version 1 (`req_req_trail_0175`), the source as `#<issue>` (`req_req_trail_0174`), the owner from the project's
     requirements owners.

   Done when every part of the need is covered by a requirement or named in non_scope, and each requirement says one
   behaviour.

6. **Check.** Run `npm run concept_data`, then `npm run check_concept_data`, and validate once the project has it. Done
   when all pass.

7. **Hand over.** Show the user each requirement as ID, title and statement. Propose the branch
   `idea/<project>/<feature>_issue<request>` and a pull request body that ends with `Closes #<request>`
   (`req_req_trail_0191`). Commit and open the pull request after the user's yes; the gatekeeper of G1 reviews it.
