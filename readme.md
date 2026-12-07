<picture>
  <source media="(prefers-color-scheme: dark)" srcset="logo/logo_on_dark.svg">
  <img src="logo/logo_on_light.svg" alt="reqTrail logo" width="96">
</picture>

# reqTrail

**Requirements as code.** Write down the need; Git keeps the trail.

reqTrail is a concept for keeping the requirements, concepts, specs and changes of several projects in one Git
repository, the way docs-as-code keeps documentation next to the code. Every change is a pull request, so the history
shows who changed what and why. Four gates, G0 to G3, turn a status change into a decision with a named gatekeeper,
enforced through `CODEOWNERS`, branch protection and checks. In the concept pages, the repository that holds the
requirements is called `project_management`.

**Status: being built.** The folders, templates and rules are in place (work package 1). Checks, the index and the
explorer follow in later work packages; the concept page lists them under "Estimate".

## Layout

```
req_trail/
├─ contributing.md    # how a change moves through the gates, and which agent skill helps at each
├─ GLOSSARY.md        # the words of the domain, each with the requirements that hold its rules
├─ templates/         # one template per file type
├─ projects/
│  ├─ recipe_box/     # example project with made-up data
│  └─ req_trail/      # reqTrail's own requirements
├─ concept/           # the concept, architecture and roles pages, and the data they read
├─ logo/              # the logo as SVG, for dark and light backgrounds
├─ setup/             # the one-click setup of a maintainer's PC on Windows
├─ install_prerequisites.cmd
├─ package.json       # the tools' npm packages and scripts
├─ CLAUDE.md          # pointers for AI assistants: which requirement to read before which task
├─ readme.md
└─ license
```

| Path | What it is |
| ---- | ---------- |
| [`contributing.md`](contributing.md) | How a change moves from a request to a verified requirement, which agent skill helps at each gate, the principles, and the writing rules |
| [`GLOSSARY.md`](GLOSSARY.md) | The words of the domain, each in one or two sentences, with the words to avoid and the requirements that hold its rules |
| `docs/agents/`, `.claude/` | Where the agent skills find the issue tracker and the domain docs, the pinned plugin `mattpocock-skills`, and the three reqTrail skills |
| `templates/` | `project.yml`, `feature.md`, `feature_concept.html`, `requirement.md`, `spec.md`, `adr.md`, `acceptance.md` and `metrics.yml`, each with placeholders and short comments |
| `projects/recipe_box/` | The example project `recipe_box`: one feature with its concept, two requirements with one spec each, an acceptance record and a measured outcome, the same data as the demo on the concept page |
| `projects/req_trail/` | reqTrail's own requirements: one feature per work package, and for each requirement its rationale and the acceptance criteria that say how it is tested. The dry run takes them through the gates like any project |
| `concept/concept.html` | The concept page: the process from request to technical spec, the gates, repos and issues, community intake, a working demo of the requirements tracker with the example project and reqTrail's own requirements, Obsidian as a viewer, the architecture, options, an effort estimate and a review list |
| `concept/architecture.html` | The architecture along the twelve sections of the arc42 template: goals, constraints, context, building blocks, runtime and deployment, decisions, quality requirements and risks. Constraints, quality requirements and dependencies are read from the files |
| `concept/concept_data.js` | Generated from the files in `projects/` by `npm run concept_data`; the concept and architecture pages read it. `npm run check_concept_data` fails when it is out of date |
| `concept/roles.html` | The roles dashboard: roles instead of people, duties per phase and gate, a simulated history of who held which role, and the checks that read the roles |
| `logo/` | The logo as SVG, one file for dark and one for light backgrounds (see [Logo](#logo)) |
| `CLAUDE.md` | Pointers for AI assistants: which requirements to read before naming, building or opening a pull request, the names that a tool forces, and where the agent skills find their files |

Open the HTML files in a browser; they need no server, and the concept pages link to each other. After a change in
`projects/`, run `npm ci` once and then `npm run concept_data`, so the pages show the new state.

## Setup

The engine's tools are JavaScript on Node. On Windows, double-click `install_prerequisites.cmd`: it checks for Git and
Node.js 22 or newer and installs what is missing with winget. `install_prerequisites.cmd -CheckOnly` only reports. On
other systems, install Git and Node.js LTS by hand. The concept pages need neither.

## Adding a project

1. Name the project after its code repo, in lower snake case, and create `projects/<project>/`.
2. Copy `templates/project.yml` into it and fill it in.
3. Add features, requirements and specs from the templates, one file each, named after their ID.

All example data is made up. The example code repo is `recipe_box`, a fictional PowerShell tool set with a PDF export of
recipe collections and an import checker. People appear only as role handles such as `@owner1` or `@lead1`. Every name
outside code is in lower snake case, except where a tool needs another spelling; names inside code follow their language (`req_req_trail_0002`, `req_req_trail_0151`).

## Logo

The logo is an R drawn as a Git graph inside an open seal. Main, in gold, starts at the open ring at the foot of the
stem and runs up to the middle commit and out along the leg. A branch, in blue, leaves main there, goes up and around
the bowl and merges back where the leg begins. The leg runs out through a gap in the seal and ends in a release tag:
the need comes in as an open ring and leaves as a tagged release.

## Licence

Open source under the [MIT License](license): anyone may use, copy, change and share it, also commercially, as long
as the licence notice stays with it.
