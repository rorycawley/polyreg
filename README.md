# A Software Design Series for a Long-Lived Corporate Registry

A seven-document reference on designing, building, hosting, and evolving a national corporate registry. The system is built in Clojure with Polylith, but most of the content is language-agnostic — the principles, architectural commitments, and operational patterns apply to any long-lived statutory system.

---

## The keystone

Everything in the series serves one architectural commitment:

> *"The test is just another adapter."*

When that sentence is literally true of your codebase — when a unit test sits where the HTTP adapter would sit, calls the same port, runs the same interactor, exercises the same domain code, all without mocks or real infrastructure — you have a system that is testable, portable, and stable across decades of inevitable change. Every principle, pattern, and iteration in the series is a means of making that sentence true.

---

## What's in the series

| Document | Words | Purpose |
|---|---|---|
| `design-grounding-card.md` | 1,242 | One-page reset before any design session: the lens (coupling, cohesion, layering), the 23 principles as one-liners, pre-design questions, "when in doubt" heuristics. **Read this when you're about to draw a box.** |
| `design-grounding.md` | 10,709 | The full principles with deep "why" for each. The reference text for the architecture's commitments — Hickey, Tellman, Cockburn, Evans, Martin, Bernhardt all woven together. **Read this for any single design decision you want to ground.** |
| `design-glossary.md` | 2,612 | Vocabulary reference. Use cases, interactors, boundaries, ports, adapters, the testing taxonomy, cross-tradition mapping (Clean Architecture ↔ Hexagonal ↔ Layered). **Read this when terminology is unclear.** |
| `polylith-registry-guide.md` | 2,960 | How Polylith expresses these principles concretely: the brick / base / project model, the registry-specific component layout, how each principle maps to a Polylith mechanism. **Read this for the architecture's shape.** |
| `polylith-registry-iterations.md` | 5,810 | Eighteen iterations building the registry from an empty workspace to a production-shaped system. Each adds one or two bricks. Phases: Domain bedrock → Distributed shape → Advanced patterns → Production reality. **Read this for the worked example.** |
| `registry-infrastructure-onprem.md` | 2,627 | Where it runs. Compute, Postgres, Kafka, observability, secrets, identity, mail, networking, backup / DR, CI / CD. Sizing for a small-to-medium national registry. **Read this when planning hosting.** |
| `registry-change-scenarios.md` | 2,773 | Two realistic change scenarios — Stripe → Razorpay migration; three simultaneous regulatory changes — testing whether the architecture actually delivers on its promise of *bounded change*. **Read this to validate the patterns under realistic pressure.** |
| `registry-use-case-trace.md` | 2,433 | A concrete walk through a single use case (filing a director's resignation) from HTTP request to completed work — every brick, port, and adapter the request touches. The test version of the trace is the same except for which adapters are wired in. **Read this to see how all the pieces fit together in execution.** |

---

## Reading orders

Different starting points for different needs:

**First time through**, in order:

1. `design-grounding-card.md` — orient with the lens and principles
2. `design-grounding.md` — read the "why" for each principle
3. `design-glossary.md` — pin down the vocabulary
4. `polylith-registry-guide.md` — see how the principles become a codebase
5. `polylith-registry-iterations.md` — walk through the build
6. `registry-use-case-trace.md` — watch a request flow through the finished system
7. `registry-infrastructure-onprem.md` — see where it runs
8. `registry-change-scenarios.md` — see how it survives change

**Validating an architecture**: read the card first, then jump straight to `registry-change-scenarios.md` to see whether the patterns absorb realistic demands. If the answer is yes, work backward through `polylith-registry-iterations.md` and `design-grounding.md` to understand how.

**Implementing**: `polylith-registry-guide.md` for the patterns, `polylith-registry-iterations.md` as the worked example, `design-glossary.md` as the dictionary. `design-grounding.md` when you hit a design decision and need to ground it.

**Hosting and operating**: `registry-infrastructure-onprem.md` is the entry point. Cross-reference `design-grounding.md` when an operational choice has architectural implications (idempotence, time sync, the sacred status of the event log).

**Quick reference**: `design-grounding-card.md` is the one-pager. `design-glossary.md` is the dictionary.

---

## The unifying concepts

Several concepts thread through every document. The series will make more sense if these are clear from the start.

**Coupling** is the central problem of software design: two modules are coupled if a change to one *forces* a change to the other. **Cohesion** is the dual: a module is cohesive when it is subject to the same forces of change — its contents all change for the same reasons.

**Layering** is the basic tool for low coupling and high cohesion. A layer is a boundary across which dependencies flow in one direction. *Forced co-change propagates against the dependency arrow*, so you point dependencies at the most stable things in the system and away from the least stable.

**Ports and adapters** (Cockburn) is a specific application of layering. The application contains the rules. Adapters abstract input and output. Ports are *purposeful conversations* between actors and the application. **The significance is the direction of dependency**: the application depends only on ports (which it owns), never on adapters. This is the **Dependency Inversion Principle** — the *D* in Martin's SOLID.

**The practical payoff**: the application has no I/O of its own. Testing it requires no mocking. The test is just another adapter.

**Use cases** (Martin's *Clean Architecture*) are the units of behaviour the system supports. They are implemented by **interactors** behind **ports**. Tests target use cases through ports — *the port is the unit-test boundary*.

**Domain logic vs application logic** is the *what kind of reasoning* distinction. Domain logic is rules about the world (pure: calculations, validations, projections). Application logic is orchestration (sequencing, retry, dispatch). The classic *service-layer / domain-model* split (Fowler, Evans). They change for different reasons; they live in different components.

**Event sourcing**, **bitemporal time** (valid time + transaction time), **rule versioning**, and **workflow versioning** are the modelling commitments that let a statutory registry survive decades of policy and operational change without losing audit fidelity.

**Polylith** is the architecture and tool that mechanically enforces the principles at build time. The patterns work in any language; the implementation we worked through is Polylith in Clojure.

---

## A note on opinionation

This is *opinionated* documentation. It commits to specific positions:

- **Events over state**, **commands over CRUD**, **pure decisions in a functional core**.
- **Hexagonal dependency direction** (inward, always).
- **Bitemporal everything** at any boundary that touches statutory facts.
- **Workflows as data**, with **version pinning** for in-flight instances.
- **No mocking in unit tests** — wire in real in-memory adapters instead.
- **Polylith enforcement** for any system large enough that goodwill alone can't sustain the discipline.

The series argues for these positions at length and gives concrete examples of where each one pays off. Disagreement is welcome, but the position is taken on each.

---

## What this series is not

- It is not a tutorial on Clojure, Polylith, or any specific tool.
- It is not an exhaustive treatment of any of the source traditions — for the deep treatments, read Hickey, Tellman, Cockburn, Martin, Evans, Bernhardt, and Fowler directly. This series synthesises their ideas around one concrete domain.
- It is not a copy-paste codebase. The code examples are illustrative; the production codebase will be substantially larger and shaped by your specific constraints.
- It is not a substitute for the difficult work of domain modelling, policy clarity, operational maturity, and team discipline. The architecture removes structural friction; it does not remove the engineering judgement that has to sit on top.

---

## Closing thought

A long-lived statutory system is a different kind of software from most. It will run for decades. It will see statutory amendments, technology churn, vendor migrations, and regulatory scrutiny that most systems never face. The architecture that survives that is the architecture that draws clean seams between concerns and enforces them — between domain and application, between application and infrastructure, between rules-that-may-change and code-that-runs-them, between what happened in the world and when the system learned about it.

The series exists because that architecture is non-obvious, and because the cost of getting it wrong compounds slowly enough that you don't notice until it is too late to fix easily. The principles, patterns, and worked examples here are an attempt to make the right choices visible — and the wrong ones impossible by construction.
