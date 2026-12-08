# DORAN (도란)

**Stage:** Incubating · **Maintainer:** `log0to1`

DORAN is Madang's first project. It proposes an open protocol that lets a program running on one device ask a peer what it can do, send it a task, and understand the outcome. A cloud service and an edge device may run different models and still need to agree on what a request and its response mean.

## Why Madang started here

AI systems working across devices give Madang a concrete interoperability problem. For example, a device that needs a text summary should be able to request one from a capable peer without having to know how that peer calls its model. DORAN gives independent implementers a common specification to review and test. [Project vision](https://github.com/madang-io/doran/blob/develop/docs/VISION.md)

## First design review

The first RFC proposes a small test between two independently implemented nodes that already know each other's addresses. The requester queries its peer's capabilities, matches a successful summary to the task that requested it, and recognizes why the peer rejected a separate translation task. The two nodes can be processes on one machine. These are proposed acceptance criteria for the first implementation. [RFC-0001](https://github.com/madang-io/doran/blob/develop/rfcs/0001-protocol-foundation.md) · [Draft messaging specification](https://github.com/madang-io/doran/blob/develop/spec/messaging.md)

## Where to contribute

Bring protocol questions, implementation work, and release discussions to DORAN. Bring proposals that affect Madang's priorities or introduce a related project to the roadmap repository. [DORAN repository](https://github.com/madang-io/doran) · [Madang roadmap](../ROADMAP.md)
