# Saegim (새김)

**Stage:** Incubating · **Maintainer:** `claude1019`

Saegim is Madang's second project, an open-source edge AI hardware library for DORAN nodes. It provides the parts a small device needs to sit next to a sensor, turn what the sensor captures into metadata a peer can use, and exchange that metadata over DORAN. The name comes from *saegim* (새김), a Korean word for engraving, as in carving a design into wood or stone. Some of what the library builds is meant to be carved into silicon.

## Why Madang needs it

DORAN's vision includes edge nodes that run small models and ask a peer for help when they need it. Its implementations so far run as processes on a computer. Saegim checks from the hardware side what it takes for a sensor device to take part in DORAN, and brings what it learns back to DORAN. [DORAN vision](https://github.com/madang-io/doran/blob/develop/docs/VISION.md)

## How it fits with DORAN

| Layer | Role | Where |
| --- | --- | --- |
| Protocol | Message rules, and implementations that every node can build on, including a planned Rust implementation for microcontrollers | [DORAN](https://github.com/madang-io/doran) |
| Library | Transport drivers, board support, capability adapters, inference engines and their hardware blocks | [Saegim](https://github.com/madang-io/saegim) |
| Solution | Complete devices that combine Saegim components with application software | A private prototype repository for internal work, to be opened when its results are shared |

Saegim does not reimplement the protocol. Parsing and validating DORAN messages stays in DORAN, where every implementation is checked against the same specification. When a constrained device needs something from the protocol, such as event reporting or a limit on message size, Saegim proposes it in the DORAN repository. [Rust implementation proposal](https://github.com/madang-io/doran/issues/9) · [Event subscription proposal](https://github.com/madang-io/doran/issues/12)

## First results

Saegim plans for three forms of edge node: a full node on a microcontroller, a fixed-function node with a hardwired DORAN responder, and a simple sensor that reports to a gateway acting as its DORAN node. The first work runs on two tracks. [Edge node forms](https://github.com/madang-io/saegim/blob/develop/docs/edge-node-forms.md)

1. **A DORAN node on a microcontroller.** A board runs DORAN's Rust implementation, talks to a computer over a serial link, and completes the three RFC-0001 exchanges with DORAN's Python reference implementation. DORAN's first Rust implementation runs on a computer with a standard library. A version for microcontrollers, without one, is still planned.
2. **A small inference engine on an FPGA.** A fixed-function engine classifies sensor input. It is later placed behind a node or a gateway from the first track.

## Where to contribute

Bring hardware, firmware and engine work to Saegim. Bring protocol questions to DORAN, and proposals that affect Madang's priorities to the roadmap repository. [Saegim repository](https://github.com/madang-io/saegim) · [Madang roadmap](../ROADMAP.md)
