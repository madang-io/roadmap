# Madang roadmap

**Draft for review**

Madang's current focus is cooperation between AI systems. Over time, our work may also grow out of problems that contributors encounter in another field. This roadmap records which problems Madang chooses to take on, why they belong here, and what evidence would justify a new priority.

## Now — make Madang's starting point clear

Our first organizational goal is to give a new contributor enough context to decide where to take an idea. Someone with feedback on DORAN's messages should be able to reach the protocol review. Someone with a related idea for a different project should be able to propose it to Madang.

We can mark this goal complete when the team has approved the organization's scope, the first project profile, and the proposal and review process on `main`. [DORAN project profile](projects/doran.md) · [Review process](CONTRIBUTING.md#how-we-change-the-roadmap)

## Next — review the first related project idea

When a concrete proposal arrives, ask what problem it solves, who faces it, and how it connects to a Madang project or a shared community interest. The proposal should also explain what work belongs together and what a first useful result would look like. Ideas from outside AI can follow the same process.

Record the outcome and its reasoning in this repository. If Madang takes on the project, add a profile and link to the place where its contributors work. If the team defers the idea, record what would make it worth revisiting. The milestone is a reasoned decision on a real proposal.

The first proposal is Saegim, an edge AI hardware library for DORAN nodes. It addresses a question DORAN's vision raises but cannot answer alone: what a sensor device needs in order to act as a DORAN node. Its work splits cleanly from DORAN's, since protocol rules and their implementations stay in DORAN and Saegim proposes what constrained devices need there. [Saegim project profile](projects/saegim.md)

## Later — share work that helps several projects

Look for problems that recur across projects. For example, if two teams struggle to check whether their implementations work together, a shared set of test cases could be worth maintaining. Before adding that work to the roadmap, identify the projects that would use it and the result they expect. SDKs, developer tools, and shared infrastructure remain possibilities until there is a concrete need.

## When to update this document

Propose an update when Madang adopts or revises a priority, accepts a project, or reaches an organizational milestone. Include the reason and a link to the proposal, decision, or result. Each project maintains its own design, implementation milestones, and release plans. [Contribution workflow](CONTRIBUTING.md#how-we-change-the-roadmap)
