<p align="center">
  <img src=".github/assets/madang_github_140x140.png" width="140" height="140" alt="Madang logo">
</p>

<h1 align="center">Madang (마당)</h1>

Madang is an open-source organization. Our first area of work is AI, where we are exploring how systems on different devices can work together. DORAN, our first project, proposes a protocol for exchanging tasks between cloud and edge AI nodes. We welcome ideas in other fields when they connect to an existing project or a problem our community wants to solve.

The [organization roadmap](ROADMAP.md) explains our priorities and how to propose a new direction. The [DORAN project profile](projects/doran.md) explains why we started there and where to review the protocol.

## How we change the roadmap

English is the working language for documents in this repository. The `main` branch is the official record of what Madang has agreed. It is the only permanent branch.

1. For a new project, a change of direction, or an organization policy, discuss the idea in GitHub Discussions or on Discord. Open an issue when there is a concrete decision or task. A small correction can go straight to a pull request (PR).
2. Create a short-lived branch from the latest `main`. Open a PR targeting `main`, or a draft PR if you want feedback while writing. Explain what should change and why. Link the discussion or issue when there is one.
3. Get at least one reviewer's approval on the current changes and resolve all review conversations. If you push changes after approval, request a fresh review.
4. Squash-merge the approved PR into `main` using the PR title as the commit subject. Delete the work branch after the merge.

The intended GitHub configuration is an active `Protect main` ruleset with no bypass entries. It requires a PR, one approval, resolved conversations, and linear history. It dismisses stale approvals and blocks force pushes and deletion of `main`. Direct pushes to `main` are prohibited. Repository settings should allow squash merges only and automatically delete merged branches.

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
