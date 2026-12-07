---
id: spec_req_trail_0008
title: Work package issue body
feature: feature_req_trail_20
version: 1
covers: req_req_trail_0204@1
estimate_days: 0.5
---

## Architecture

`tools/work_package_issue.js` loads the project as it is at a Git ref, through the loader of work package 3, collects
the requirements of the feature with their current versions and the spec that covers each, and prints the body: one
`implements:` line per requirement, pinned and sorted by ID, then the feature line and the list of specs with links.
The maintainer creates the issue from it with `gh issue create --body-file`.

## Interfaces

`node tools/work_package_issue.js <feature id> [--ref <ref>]`, with `origin/main` as the default ref. The body goes to
standard output with exit code 0; problems go to standard error with exit code 1.

## Decisions

- The script prints the body, and a person creates the issue, so every write to GitHub stays a person's step.
  Rejected: a workflow that creates the issue when the last spec merges; it may follow with the board of work package
  7.
- It reads the files at the ref with `git ls-tree` and `git show`, not the working tree, so local edits never leak
  into the issue.
- The same files give the same body: lines sorted by ID, no dates.

## Libraries considered

| Part | Library | Release, licence, use | Decision |
|---|---|---|---|
| Reading the files | The loader of work package 3 | Built on yaml and the front matter library its spec chooses | Used |
| Creating the issue | GitHub CLI | Maintained by GitHub, MIT | Used, by the person |
| Creating the issue | @octokit/rest | Maintained by GitHub, MIT | Rejected: the script writes nothing to GitHub, so it needs no token |

## Risks

A requirement moved to another feature between G1 and the build changes the body. The script reads the ref at run
time, so a second run shows the move.

## Review

No review: `req_req_trail_0204` carries none.
