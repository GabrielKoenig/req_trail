---
name: req-trail-spec
description: Write the feature concept page with its test seams, then the ADRs and one spec per requirement of the feature, ready for the G2 pull request.
disable-model-invocation: true
---

# reqTrail spec

Turn the approved requirements of one feature into the files of one G2 pull request: first the feature concept page,
which fixes the seams, then the ADRs and one spec per requirement. Fill
[`templates/feature_concept.html`](../../../templates/feature_concept.html),
[`templates/adr.md`](../../../templates/adr.md) and [`templates/spec.md`](../../../templates/spec.md), keeping their
sections and keys.

## Steps

1. **Read what G1 approved.** Read the feature file and every requirement of the feature as they are on `main`; each
   must have passed G1. Read `GLOSSARY.md`, the overview concept of the project (`concept/` for reqTrail) and the
   specs of the features this one depends on. Done when you can name, for every acceptance criterion of the feature,
   what has to exist for it to pass.

2. **Research the parts.** For every part the feature builds, look for an established open-source library or standard
   first, with the research skill for anything you cannot settle from what you know (`req_req_trail_0149`). Done when
   each part has a library, a standard, or a written reason why none fits.

3. **Write the feature concept page** at `projects/<project>/concepts/<feature id>.html` with its five sections
   (`req_req_trail_0177`). Design the modules with codebase-design: few, deep modules with small interfaces. In the
   section tests, name the seams: for each, what a test replaces or watches there, and which criteria use it. Done when
   every Unit, Integration and Smoke criterion of the feature runs at a named seam.

4. **Write one spec per requirement**, numbered from the next `spec_<project>_<nnnn>` that no file has ever held, with
   `covers` pinned to the requirement's current version (`req_req_trail_0178`):
   - Architecture and Interfaces follow the concept page and its seams;
   - Decisions links the ADRs the spec follows, each with its title, or says None (`req_req_trail_0218`).
     Write an ADR only for a choice that is hard to reverse, surprising without context and the result of a real
     trade-off, into `projects/<project>/adr/`, numbered from the next `adr_<project>_<nnnn>` that no file has ever
     held (`req_req_trail_0217`); a smaller choice belongs in Architecture. Link an ADR that already holds the
     decision instead of writing it again. A merged ADR stays as it is: a changed decision is a new ADR that
     names the old one under `supersedes` (`req_req_trail_0219`). The spec of a constraint always links one;
   - Libraries considered holds the table from step 2;
   - Review is filled when the requirement carries reviews: the data flow, the least permissions, secrets, logging and
     rollback.

   The spec's `covers` is the link; the requirement files stay as G1 approved them, since a G2 pull request carries
   only G2 files (`req_req_trail_0190`).

5. **Check.** Run `npm run concept_data`, which writes the table of requirements to specs, then
   `npm run check_concept_data`, and validate once the project has it. Check that the specs fit the feature's estimate,
   which is the only estimate (`adr_req_trail_0013`), and name any part that does not. Done when all checks pass and
   the user has seen that comparison.

6. **Hand over.** Show the user the seams, the new ADRs and, for each spec, its ID, the requirement it covers and the
   ADRs it links. Propose the branch `concept/<project>/<feature>_<topic>`. Commit and open the pull request after the
   user's yes; the architecture owner reviews it at G2, with the privacy or security reviewer where a requirement
   asks for one.
