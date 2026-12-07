---
# The G3 record, at projects/<project>/acceptance/<requirement id>.md. The project lead opens the pull request that
# adds it, an owner approves it. The evidence is stored here, not linked, because links to CI runs expire.
requirement: req_<project>_<nnnn>@<version>
code: ["<organisation>/<repo>#<pull request>"]
tests: [<test file>]
evidence:                        # one entry per kind of check; together they cover every acceptance criterion
  - criteria: [1, 2]             # the numbers of the requirement's acceptance criteria this entry covers
    kind: ci_run                 # the CI run on the merged commit
    commit: <commit>
    run: "<run id>"
    result: "<n> passed, 0 failed"
    date: <yyyy-mm-dd>
  - criteria: [3]
    kind: test_record            # a smoke or manual test, or a test outside CI, described below
    commit: <commit>
    result: passed
    date: <yyyy-mm-dd>
conditions: []                   # each condition from the G2 review, with how it was checked
docs: updated                    # updated or not_needed
---

<For each test_record: which criteria, what was tested, how, who tested it and what came out.>
