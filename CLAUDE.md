# Instructions for Claude

This file only points. Each kind of content has one home: rules are requirements in
`projects/req_trail/requirements/`, enforced by schemas and checks; words are in `GLOSSARY.md`; the why is in the
concept pages; decisions are ADRs in `projects/<project>/adr/`. A new rule becomes a requirement, with a pointer here.

@contributing.md
@GLOSSARY.md

## Read first

- **Before naming anything** (a file, folder, ID, key, label, branch or example): read `req_req_trail_0002`,
  `req_req_trail_0008`, `req_req_trail_0150`, `req_req_trail_0151`, `req_req_trail_0176`, `req_req_trail_0213` and
  `req_req_trail_0221`.
- **Before building a tool, parser, format or check**: read `req_req_trail_0149`, and record the search in the
  section Libraries considered of the spec.
- **Before writing a feature, requirement, feature concept, spec or ADR**: start from its template in `templates/`,
  and read `req_req_trail_0167`, `req_req_trail_0173` and `req_req_trail_0214`.
- **Before changing a requirement or spec that has passed its gate**: read `req_req_trail_0155` and
  `req_req_trail_0175`.
- **When a decision changes**: write a new ADR that names the old one under `supersedes`, and leave the old file as
  it is (`req_req_trail_0219`).
- **After changing a file in `projects/`**: run `npm run concept_data`, and commit the files it writes with the change.
- **Before committing**: the branch follows `req_req_trail_0150`; rename a branch the session started on with
  `git branch -m` before the first commit.
- **Before opening a pull request**: read `req_req_trail_0190`, `req_req_trail_0191` and `req_req_trail_0196`.

## Tool exceptions

Every name outside code is lower snake case: files, folders, labels and npm scripts (`req_req_trail_0002`), IDs
(`req_req_trail_0008`), branches (`req_req_trail_0150`) and the keys and values of the schemas (`req_req_trail_0213`).
Where a tool forces another spelling, the name keeps exactly the spelling the tool needs:

- `CLAUDE.md`, `.claude/` and the keys of `.claude/settings.json` (Claude Code)
- `SKILL.md` and the skill folders `req-trail-requirements`, `req-trail-spec` and `req-trail-acceptance` in
  `.claude/skills/` (a skill name allows only lower-case letters, digits and hyphens)
- `GLOSSARY.md` (the agent skills look for it)
- `CODEOWNERS` and `.github/ISSUE_TEMPLATE/` (GitHub)
- `.gitignore` (Git)
- `package-lock.json` (npm)
- the `.Tests.ps1` ending (Pester finds tests by it)
- commands and keywords such as `Invoke-Pester` or `Closes #31`
- the names of other products, such as `sphinx-needs` and `mattpocock-skills`

## Agent skills

### Issue tracker

GitHub Issues of this repo, through `gh`; tickets are sub-issues of a work package issue. See
`docs/agents/issue_tracker.md`.

### Domain docs

Single context: `GLOSSARY.md` at the root, decisions as ADRs in `projects/<project>/adr/`, no `docs/adr/`. See
`docs/agents/domain.md`.
