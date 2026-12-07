---
name: req-trail-acceptance
description: Write the acceptance record of a built requirement from its evidence and open the G3 pull request for the gatekeeper.
disable-model-invocation: true
---

# reqTrail acceptance

Collect the evidence that a requirement does what it says, store it in its acceptance record, and open the G3 pull
request. A person decides G3: your part ends when the pull request is open and its gatekeeper is asked to review it.
Fill [`templates/acceptance.md`](../../../templates/acceptance.md), keeping its keys.

## Steps

1. **Check that the requirement is ready.** Its spec is merged on `main` and covers its current version, and at least
   one merged pull request names it in an implements line. Read the requirement, its spec and the G2 review conditions
   in the spec's section Review. Done when you can list every acceptance criterion with the test that checks it.

2. **Check who opens the pull request.** The developer of the change neither opens nor approves its acceptance pull
   request (`req_req_trail_0109`). Compare `gh api user --jq .login` with the authors and approvers of the implementing
   pull requests. If the current user is one of them and `project.yml` does not set `solo_mode: true`, stop: tell the
   user that someone who did not develop the change opens this pull request. In solo mode, tell the user so and go on
   only after their explicit yes; the index then marks the merge as solo (`req_req_trail_0165`).

3. **Collect the evidence** from the commit that merged the implementing pull request, one entry per kind of check,
   each naming in `criteria` the numbers of the acceptance criteria it covers:
   - Unit, Static and Integration criteria that run in CI: the CI run on that commit, with its run ID, the commit and the
     counts from its JUnit XML report. The test names carry the requirement ID (`req_req_trail_0086`). The record's
     evidence kind is `ci_run`.
   - Smoke and Manual criteria, and Integration criteria that run outside CI: a test record with what was tested, how,
     and what came out. For a Manual criterion, walk the user through the requirement's section Manual test; the tester
     states the result. The evidence kind is `test_record`.
   - Where the project has no CI yet, every criterion takes a test record.

   Done when every criterion is in exactly one entry with evidence that passed, and every G2 condition is listed with
   how it was checked.

4. **Write the record** at `projects/<project>/acceptance/<requirement id>.md`, with the requirement pinned to its
   current version and the evidence stored in the file (`req_req_trail_0112`).

5. **Check.** Run `npm run concept_data`, then `npm run check_concept_data`, and validate once the project has it. Done
   when all pass.

6. **Open the pull request.** Show the user the record and a pull request body that lists each criterion with its
   evidence, and propose the branch `dev/<project>/<feature>_<topic>`. After the user's yes, commit, open the pull
   request and request a review from the gatekeeper of G3 as `roles.yml` names it, or as the user names it while the
   project has no `roles.yml`. The gatekeeper approves and merges.
