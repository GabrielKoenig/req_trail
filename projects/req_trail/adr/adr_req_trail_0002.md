---
id: adr_req_trail_0002
title: The plugin from its own marketplace, pinned to a tag
feature: feature_req_trail_20
supersedes: []
---

## Context

The plugin `mattpocock-skills` is offered in its own marketplace `mattpocock/skills` and as a copy in the official
plugin directory. A skill changes how the agent works on the computer of every maintainer.

## Decision

`.claude/settings.json` installs the plugin from its own marketplace, pinned to a release tag. A new release reaches the
maintainers through a reviewed pull request that raises the pin.

## Rejected

- The copy in the official plugin directory, at version 1.2.3, which still writes CONTEXT.md instead of GLOSSARY.md and
  has no implement-spec.
- Copying the skills into `.claude/skills/`, a copy that drifts and hides its origin.
- No ref, which hands every new release to every maintainer unreviewed.

## Consequences

The owner of the marketplace repo can move a tag, so the pull request that raises the pin records the commit of the tag
for the review to compare.
