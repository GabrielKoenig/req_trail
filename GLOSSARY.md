# reqTrail

reqTrail keeps the requests, requirements, specs and acceptance records of several projects as files in Git, and turns
the reviews of pull requests into gates. Each entry says what a word means; its rules are in the requirements named
under _Rules_.

## Language

### Projects and their files

**Project**:
One code repo whose requirements reqTrail keeps, named after that repo.
_Avoid_: product, repository
_Rules_: `req_req_trail_0122`, `req_req_trail_0212`

**Code repo**:
The repository that holds the code and tests of a project.
_Avoid_: product repo, implementation repo

**Feature**:
One tool or capability inside a project, with a goal, a metric and an estimate.
_Avoid_: epic, component, module
_Rules_: `req_req_trail_0172`, `req_req_trail_0183`

**Work package**:
A unit of the plan and the estimate; in the project `req_trail`, each feature is one work package.
_Avoid_: milestone, sprint
_Rules_: `req_req_trail_0185`

**Requirement**:
One testable sentence about a feature, with a rationale and acceptance criteria.
_Avoid_: user story, ticket, item
_Rules_: `req_req_trail_0029`, `req_req_trail_0030`

**Statement**:
The sentence of a requirement that says what the system shall do.
_Rules_: `req_req_trail_0034`, `req_req_trail_0173`

**Rationale**:
The one sentence that says why a requirement exists.
_Rules_: `req_req_trail_0010`, `req_req_trail_0033`

**Constraint**:
A requirement that limits how the system may be built, such as a language or a platform. A decision that holds for the
whole project is a constraint, and the spec that covers it links the ADR that records the decision.
_Avoid_: principle, policy
_Rules_: `req_req_trail_0207`

**Acceptance criterion**:
One check of a requirement that can be done on its own, starting with its test kind.
_Avoid_: test case
_Rules_: `req_req_trail_0167`

**Test kind**:
How an acceptance criterion is checked: Unit, Integration, Smoke, Static or Manual.
_Rules_: `req_req_trail_0167`, `req_req_trail_0214`

**Spec**:
How one requirement is built: its architecture, interfaces, the ADRs it follows, libraries considered and risks.
_Avoid_: design doc, technical specification, plan
_Rules_: `req_req_trail_0178`, `req_req_trail_0149`, `req_req_trail_0218`

**Decision**:
A choice that is hard to reverse, surprising without context and the result of a real trade-off, recorded in an ADR.
A smaller choice is part of the architecture of its spec.
_Rules_: `req_req_trail_0206`, `req_req_trail_0207`

**ADR**:
An architecture decision record: one file in the folder `adr/` of a project with one decision, its context, what
was rejected and its consequences. Once on `main` it never changes, and a later ADR that names it under `supersedes`
replaces it.
_Avoid_: decision file, decision log
_Rules_: `req_req_trail_0217`, `req_req_trail_0218`, `req_req_trail_0219`, `req_req_trail_0220`

**Overview concept**:
The pages that say what a whole project is for, its context and its architecture, along arc42. For reqTrail it is the
folder `concept/`.
_Avoid_: architecture document
_Rules_: `req_req_trail_0180`, `req_req_trail_0211`

**Feature concept**:
The page that shows how one feature is built, with its flow, design, architecture, tests and requirements to specs.
_Avoid_: mockup, design page
_Rules_: `req_req_trail_0177`, `req_req_trail_0179`

**Seam**:
A place in the design where a test can replace or watch a part, named in the section tests of the feature concept.
_Avoid_: mock point, hook
_Rules_: `req_req_trail_0202`

**Acceptance record**:
The file that holds the evidence that a requirement does what it says.
_Avoid_: test report, sign-off
_Rules_: `req_req_trail_0112`

**Test record**:
The written result of a test that ran outside CI, such as a manual test, kept as evidence in an acceptance record.
_Avoid_: test protocol

**Format version**:
The version of the file format that every file of a project follows, set in `project.yml`.
_Rules_: `req_req_trail_0139`, `req_req_trail_0143`

**Migration**:
Code that turns files of one format version into the next without changing their content.
_Rules_: `req_req_trail_0144`, `req_req_trail_0145`

### Issues

**Request**:
A need filed as a request issue, whose number is its permanent name.
_Avoid_: feature request, ticket
_Rules_: `req_req_trail_0011`, `req_req_trail_0191`

**Change request**:
A request to change a requirement that has passed G1.
_Avoid_: amendment
_Rules_: `req_req_trail_0014`, `req_req_trail_0137`

**Work package issue**:
The issue a build starts from, generated from the files of a feature once all its specs are merged.
_Avoid_: epic, parent ticket
_Rules_: `req_req_trail_0204`, `req_req_trail_0205`

**Ticket**:
A sub-issue of a work package issue, built by one dev branch and its pull request.
_Avoid_: task, story

**Implements line**:
The line `implements: <requirement id>@<version>` in a ticket or pull request, which ties code to a requirement.
_Avoid_: trace link
_Rules_: `req_req_trail_0017`, `req_req_trail_0075`

### Gates and statuses

**Gate**:
A decision point with a named gatekeeper. G0 is the label `accepted` on a request issue; G1 to G3 are merges of
reviewed pull requests.
_Avoid_: stage, phase, approval step
_Rules_: `req_req_trail_0210`, `req_req_trail_0189`

**G0**:
The decision to take a request.
_Rules_: `req_req_trail_0111`

**G1**:
The decision that the requirements of a feature are clear, buildable and testable.
_Rules_: `req_req_trail_0190`, `req_req_trail_0191`

**G2**:
Design approved: the decision, in the design review, that a feature concept and the specs of its
requirements are sound and fit the estimate.
_Avoid_: architecture design review, technical concept
_Rules_: `req_req_trail_0059`, `req_req_trail_0060`

**G3**:
The decision, based on evidence, that a requirement does what it says.
_Rules_: `req_req_trail_0109`, `req_req_trail_0112`

**Gatekeeper**:
The role that approves a gate.
_Avoid_: approver
_Rules_: `req_req_trail_0055`, `req_req_trail_0056`

**Role**:
A duty in a project, such as Principal Engineer or project lead; `roles.yml` says who holds it.
_Avoid_: hat
_Rules_: `req_req_trail_0107`, `req_req_trail_0108`

**Access level**:
What GitHub lets an account do in a repo: Read, Triage, Write, Maintain or Admin.
_Avoid_: role

**Bundle**:
Several files of one gate and one feature in one pull request.
_Rules_: `req_req_trail_0097`, `req_req_trail_0190`

**Branch phase**:
The first part of a branch name: idea, concept, dev, release or change_request.
_Rules_: `req_req_trail_0150`, `req_req_trail_0196`

**Status**:
Where a requirement stands, derived by the index from Git and GitHub.
_Avoid_: state
_Rules_: `req_req_trail_0005`, `req_req_trail_0006`, `req_req_trail_0046`

**Solo mode**:
The setting of a project with one maintainer, in which a gate merge without a second approval counts and is marked.
_Rules_: `req_req_trail_0165`

**Gates after**:
The last commit that reached `main` without passing a gate, set as `gates_after` in `project.yml`.
_Rules_: `req_req_trail_0163`

### Versions and links

**Version**:
A whole number on a requirement or spec that stays 1 until its gate and then rises with each substantive change.
_Avoid_: revision
_Rules_: `req_req_trail_0155`, `req_req_trail_0175`

**Editorial change**:
A change that keeps the meaning, such as a typo, and therefore keeps the version.
_Avoid_: minor change
_Rules_: `req_req_trail_0155`

**Pinned reference**:
A reference with the version it was made against, such as `req_recipe_box_0001@1`.
_Rules_: `req_req_trail_0027`

**Suspect link**:
A pinned reference whose target has a newer version, or a link to a superseded ADR, that waits for a confirmation.
_Rules_: `req_req_trail_0048`

### Engine and views

**Engine**:
The checks, the index builder, the explorer and the reusable workflows that every project uses.
_Avoid_: framework, platform
_Rules_: `req_req_trail_0118`

**Index**:
The file `index.json`, built from the files, Git and the test reports, which every view reads.
_Rules_: `req_req_trail_0045`

**Explorer**:
The static page on GitHub Pages that shows the index.
_Avoid_: dashboard, portal
_Rules_: `req_req_trail_0061`, `req_req_trail_0062`

**Planner figures**:
The block on the concept page with what the feature files do not hold: the range, the agent hours, what needs a
person, the kind of work and what is reused.
_Rules_: `req_req_trail_0185`

**Agent skill**:
A set of instructions that an AI coding agent loads for one kind of task, such as writing the requirements of a request.
_Avoid_: prompt, command
_Rules_: `req_req_trail_0197`, `req_req_trail_0198`

**Tool exception**:
A name whose spelling a tool forces, listed in `CLAUDE.md`.
_Rules_: `req_req_trail_0002`
