---
id: spec_req_trail_0002
title: Pinned marketplace in the settings
feature: feature_req_trail_20
version: 1
covers: req_req_trail_0198@1
estimate_days: 0.125
---

## Architecture

`.claude/settings.json` declares the marketplace `mattpocock`, source `github`, repo `mattpocock/skills`, ref
`v1.3.2`, and enables only `mattpocock-skills@mattpocock`. `agent_docs_check.js` validates the file with Ajv against a
copy of the Claude Code settings schema in `tests/schemas/`, then checks the form of the ref and the list of enabled
plugins.

## Interfaces

Claude Code reads the file when a maintainer trusts the folder and offers to install the marketplace. A new release
reaches the maintainers through a pull request that changes `ref`.

## Decisions

### ADR 1: The plugin's own marketplace, pinned to a tag

Install from the marketplace `mattpocock/skills` itself, pinned to a release tag.

- Rejected: its copy in the official plugin directory, at version 1.2.3, which still writes CONTEXT.md instead of
  GLOSSARY.md and has no implement-spec; copying the skills into `.claude/skills/`, a copy that drifts and hides its
  origin; no ref, which hands every new release to every maintainer unreviewed.

### ADR 2: A dated copy of the settings schema

Keep a copy of the settings schema in `tests/schemas/` with its source and the date it was taken, and refresh it when
the pin changes.

- Rejected: fetching it in every run, since the published schema has no version.

### ADR 3: reqTrail owns the process

The plugin's skills help inside a gate step and own no files of their own.

- Rejected: github/spec-kit, whose own phases and folders would run a second process beside the gates.

## Libraries considered

| Part | Library | Release, licence, use | Decision |
|---|---|---|---|
| Agent skills | mattpocock/skills | v1.3.2 (2026-10-29), MIT, 341k stars | Used: grilling, research, codebase design, tickets and implementation, each usable inside one gate step |
| Spec-driven process | github/spec-kit | v1.4.8 (2026-12-04), MIT, 154k stars | Rejected: a second process with its own spec, plan and task files next to G1 and G2, numbered hyphenated folders, Python and uv as dependencies, and spec in another meaning; its checklist idea goes to feature_req_trail_18 |
| Agile agent method | bmad-code-org/BMAD-METHOD | v7.2.1 (2026-12-07), MIT, 56k stars | Rejected: a persona process with its own documents, such as a product brief and stories, beside the requirement files |
| Spec-driven prompts | gsd-build/get-shit-done | v1.42.3 (2026-05-16), MIT, 64k stars, archived 2026-05-31 | Rejected: archived, and it keeps its own planning files |
| Spec-driven IDE | Kiro (kiro.dev) | A product, its code not open source | Rejected: an editor, not a library, with specs in its own folder format |
| Validating the settings | Ajv | v8.20.0 (2026-04-24), MIT, 15k stars | Used: the engine's JSON Schema validator |
| Settings schema | SchemaStore, claude-code-settings.json | Updated continuously, Apache-2.0 | Used, as a dated copy |

## Risks

A tag can be moved by the owner of the marketplace repo. The pull request that raises the pin records the commit of
the tag, and the review compares it. The skills change how the agent works, never what reaches `main`: every file
still passes the checks and a person's review.

## Review

Security, because `req_req_trail_0198` carries it. Data flow: Claude Code clones the marketplace repo at the pinned
tag onto the maintainer's computer; nothing from this repo is sent to it. Least permissions: the skills run with the
permissions the maintainer grants in Claude Code; version 1.3.2 brings no hooks and no MCP servers, only skills, two
of which hold shell script templates that run only when the maintainer uses those skills. Secrets: none in the
settings. Logging: none. Roll back: revert the pull request that changed the pin, or remove the marketplace from the
settings.

The answer of the security reviewer follows here at G2.
