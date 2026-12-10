# Madang governance

This document defines who decides what in Madang and the rules every repository under `madang-io` shares. It sits in the roadmap repository beside [`CONTRIBUTING.md`](CONTRIBUTING.md), [`README.md`](README.md) and [`ROADMAP.md`](ROADMAP.md).

Organization rules set a baseline. Each project may add its own rules in its `CONTRIBUTING.md`, such as a branch model or release process, but may not weaken the baseline. When a project rule and this document conflict, this document applies until one of them is changed.

## Roles

Madang has four roles. One person may hold several, and a role is held per scope: someone can maintain one project and only contribute to another.

| Role | Scope | Responsibilities |
| --- | --- | --- |
| Organization admin | The `madang-io` organization and the roadmap repository | Maintains the roadmap repository, creates and archives repositories, manages organization settings and rulesets, appoints project maintainers, and makes the final call on organization-level disputes. |
| Project maintainer | One project and its repositories | Sets the project's own rules, design direction, milestones and releases. Reviews and merges PRs in the project. Keeps the project profile in the roadmap repository up to date. |
| Reviewer | One or more repositories | Approves or requests changes on PRs. Has write access to the repositories they review. |
| Contributor | Anyone | Opens issues, discussions and PRs. Needs no special access. |

Current role holders:

| Scope | Role | Holder |
| --- | --- | --- |
| Organization, roadmap repository | Organization admin | `claude1019` |
| DORAN | Project maintainer | `log0to1` |
| Saegim | Project maintainer | `claude1019` |

The organization admin appoints a maintainer when a project is accepted and records the appointment in this table through a PR. A maintainer can step down the same way.

## How decisions are made

Most decisions are made in pull requests: a change is agreed when it is approved and merged. Discussion can happen anywhere, but a decision only counts once it is merged into the right repository's integration branch. That is the default branch unless the project's `CONTRIBUTING.md` names another. In DORAN it is `develop`, so an RFC decision is adopted when it is merged into `develop`, before a release brings it to `main`.

| Decision | Where | Who approves |
| --- | --- | --- |
| Roadmap priority, organization policy, this document | Roadmap repository PR | Organization admin and one other member: whichever of them did not open the PR approves it |
| Accepting, pausing or archiving a project | Roadmap repository PR that adds or updates `projects/<name>.md` | Organization admin |
| Creating a repository | After the project is accepted | Organization admin creates it |
| Project design, specification, milestones | The project's repository | Project maintainer, by that project's rules |
| Small corrections (typos, broken links) | Any repository | One reviewer |

**Disagreements.** Reviewers first try to resolve a disagreement in the PR conversation. If they cannot, the project maintainer decides for project matters and the organization admin decides for organization matters. The person deciding writes the decision and its reason in the PR before merging.

**Decision records.** Organization decisions that change direction are recorded in `decisions/` in the roadmap repository, one short file per decision, with the date, the outcome (accepted, deferred or rejected), the reasoning and a link to the PR. Projects keep their own records, such as DORAN's RFC decision log.

## Repositories

A project starts in one repository. It gets a second repository only when part of it has its own maintainers, its own release cycle, or dependencies the rest of the project should not carry.

**Creating a repository**

1. The project is accepted through a roadmap PR.
2. The organization admin creates the repository and applies the baseline below.
3. The project maintainer adds `README.md`, `LICENSE` and `CONTRIBUTING.md` before the first content PR.

**Splitting a repository.** The project maintainer proposes the split in the project's repository. The new repository is listed in the project profile in the roadmap repository. It belongs to the same project and maintainer unless the roadmap PR says otherwise.

**Naming.** Lowercase English with hyphens. A repository that belongs to a project starts with the project name, as in `doran-sdk-python`.

**License.** Apache License 2.0 unless an accepted proposal names another license and gives the reason.

**Visibility.** Repositories are public by default. A private repository is allowed for internal work, such as an early prototype, when:

- the work belongs to an accepted project or a proposal under review,
- the project profile describes its purpose without naming the repository, and the organization admin keeps its member list,
- no public repository depends on it, and
- it is made public or archived once its results are shared.

**Baseline protection.** Every repository has an active ruleset on its default branch with no bypass entries. It requires a PR and one approval, dismisses stale approvals, requires resolved conversations, and blocks force pushes and branch deletion. A project may choose its own branch model and merge method and must describe them in its `CONTRIBUTING.md`.

## Project lifecycle

Every project profile states one stage. The stage tells a new contributor how settled the project is and what kind of help it needs.

| Stage | Meaning | Moves to the next stage when |
| --- | --- | --- |
| Proposed | A proposal PR is open in the roadmap repository. | The organization admin approves it. The project gets a profile and a maintainer. |
| Incubating | Design and first experiments. Specifications and interfaces may change without notice. | The project publishes a first result that someone outside its maintainers has used or reviewed, such as a passed interoperability test. |
| Active | The project has a stable core and makes versioned releases. Breaking changes follow the project's documented process. | — |
| Archived | No longer maintained. The repositories become read-only and the profile says why. | The organization admin may reopen it through a roadmap PR. |

A project can be archived from any stage. DORAN and Saegim are currently Incubating.

## Language and AI-assisted contributions

**Language.** Everything committed to a Madang repository is in English: documents, code comments, commit messages, PR titles and descriptions. Public issues and discussions are in English so that any contributor can follow them. Members of a private repository may discuss in another language among themselves, but what they commit stays in English. Korean names that are part of a project's identity, such as *madang* and *doran*, are allowed and are explained in English where they first appear.

**AI-assisted contributions.** Contributors may use AI tools to write code, documents and reviews. The person who opens a PR is responsible for its content: they must have read it, be able to explain it, and have the right to contribute it under the repository's license.

Whether AI assistance must be disclosed, and how, is not decided yet. The options under review are:

1. A `Co-Authored-By` trailer naming the AI tool in each assisted commit.
2. A line in the PR description when AI tools contributed substantially.
3. No disclosure requirement.

Until the team decides, contributors should not add AI co-author trailers.

## Changing this document

Anyone may propose a change through a PR to the roadmap repository on a `governance/<short-description>` branch. The PR is merged once the organization admin and one other member agree to it, one by opening or approving it and the other by approving it, using the same squash merge as every roadmap change.

A change that moves a role or removes a protection from the baseline also links to the discussion that led to it. Project maintainers affected by the change are asked to review before it is merged.
