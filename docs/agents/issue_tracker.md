# Issue tracker: GitHub

The issues of this repo live in its GitHub Issues. Use the `gh` CLI; it finds the repo from `git remote -v`. Before
every write to GitHub (an issue, a comment, a label, a pull request), show the user the text and wait for their yes.

Requirements, specs and acceptance records are files, never issue bodies (`req_req_trail_0209`). An issue points to
them.

## Kinds of issues

| Kind | What it is | Written by |
|---|---|---|
| Request | A need; the label `accepted` is G0 | the request form |
| Change request | A change to a requirement that has passed G1 | the change request form |
| Work package issue | One per feature, the parent of its tickets | the work package issue script, once every spec of the feature is merged (`req_req_trail_0204`, `req_req_trail_0205`) |
| Ticket | One slice of a work package, built by one dev branch and its pull request | to-tickets |

## Operations

- **Create**: `gh issue create --title "..." --body-file <file>`.
- **Read**: `gh issue view <number> --json number,title,body,labels,comments`.
- **List**: `gh issue list --state open --json number,title,labels`, with `--label` and `--state` filters.
- **Sub-issue**: `gh issue create --parent <work package issue> ...`, or `gh issue edit <parent> --add-sub-issue <child>`.
- **Blocking**: GitHub's native issue dependencies, `gh issue create --blocked-by <n>,<n> ...` or
  `gh issue edit <child> --add-blocked-by <blocker>`. A ticket can start when every blocker is closed.
- **Comment**: `gh issue comment <number> --body-file <file>`.
- **Close**: a merged pull request closes its issue through `Closes #<number>` in its body.

## When to-tickets publishes tickets

The source is a work package issue. Its tickets are its sub-issues, published blockers first, with native blocking
edges.

Each ticket body starts with the implements lines of the requirements it builds, one per line, pinned as the work
package issue pins them:

```
implements: req_recipe_box_0003@1
implements: req_recipe_box_0004@1
```

Then the section What to build. Under Acceptance criteria, list the criteria by requirement and number, such as
`req_recipe_box_0003, criterion 2`; the requirement file holds their text. Publish the tickets without labels.

A ticket is built on the branch `dev/<project>/<feature>_issue<ticket number>`, and its pull request closes it with
`Closes #<ticket number>` (`req_req_trail_0150`).

## When a skill says "publish to the issue tracker"

Publish a ticket or a request as an issue. A spec goes into `projects/<project>/specs/` through the skill
req-trail-spec.

## When a skill says "fetch the relevant ticket"

Read it as under Operations, then read the requirement files its implements lines name.

## Pull requests as a request surface

No. External pull requests are not triaged as requests.
