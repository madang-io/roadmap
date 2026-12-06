# Contributing to the Madang roadmap

This guide explains how to propose and submit a change to this repository. Who approves which kind of change is defined in [GOVERNANCE.md](GOVERNANCE.md). Each project repository has its own `CONTRIBUTING.md` for its own work.

English is the working language for documents in this repository. The `main` branch is the official record of what Madang has agreed. It is the only permanent branch.

## How we change the roadmap

1. For a new project, a change of direction, or an organization policy, discuss the idea in GitHub Discussions or on Discord. Open an issue when there is a concrete decision or task. A small correction can go straight to a pull request (PR).
2. Create a short-lived branch from the latest `main`. Open a PR targeting `main`, or a draft PR if you want feedback while writing. Explain what should change and why. Link the discussion or issue when there is one.
3. Get the approvals [GOVERNANCE.md](GOVERNANCE.md#how-decisions-are-made) requires for the kind of change, and resolve all review conversations. A roadmap priority, an organization policy or a governance change needs the agreement of the organization admin and one other member. A small correction needs one reviewer. If you push changes after approval, request a fresh review.
4. Squash-merge the approved PR into `main` using the PR title as the commit subject. Delete the work branch after the merge.

The intended GitHub configuration is an active `Protect main` ruleset with no bypass entries. It requires a PR, one approval, resolved conversations, and linear history. It dismisses stale approvals and blocks force pushes and deletion of `main`. Direct pushes to `main` are prohibited. Repository settings should allow squash merges only and automatically delete merged branches.

The ruleset enforces one approval. The additional agreement of the organization admin for organization-level changes is a rule the team follows when merging.

## Branch and file names

Use `<type>/<short-description>` for a work branch. Write the description in lowercase English and separate words with hyphens. Use the same type in commit and PR titles when it describes the change.

| Type | Use | Example branch |
| --- | --- | --- |
| `docs` | Explain Madang or document an existing project | `docs/introduce-doran` |
| `roadmap` | Add or revise an organization priority | `roadmap/define-project-priorities` |
| `proposal` | Propose a project or idea | `proposal/shared-test-tools` |
| `rfc` | Draft or revise a formal request for comments | `rfc/0001-project-governance` |
| `governance` | Change how Madang makes decisions | `governance/maintainer-policy` |
| `fix` | Correct a typo, a broken link, or another error | `fix/roadmap-link` |

Use uppercase names for top-level organization documents, such as `ROADMAP.md`. Give each project one profile under `projects/`, using its lowercase name and hyphens between words, as in `projects/doran.md`.

## Commit messages and PR titles

Write titles in English using `type: summary` or `type(scope): summary`. Use a type from the table above, or use `chore` for repository housekeeping such as ignore rules. An optional scope names the affected area. Start the summary with an imperative verb, omit the final period, and keep each commit focused on one change.

```text
docs(projects): introduce DORAN as Madang's first project
roadmap: define how Madang reviews new project ideas
governance: require one approval for roadmap changes
fix(readme): correct the project profile link
```

When a PR contains several commits, give the PR a title that describes their combined effect. The squash commit on `main` should make sense to someone who has not read the discussion.

Do not add AI co-author trailers to commits until the team decides on a disclosure rule. See [AI-assisted contributions](GOVERNANCE.md#language-and-ai-assisted-contributions).
