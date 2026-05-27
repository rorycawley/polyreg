# Design Glossary

> A reference for the vocabulary used across the series. Each entry is a short definition; for the deep treatments, see `design-grounding.md`. Organised by category. Where two traditions use different words for the same concept, the mapping is given.

---

## Behaviour and requirements

### Use case

A **flow of work that delivers an outcome to an actor**. The unit of *behaviour* the system supports — not a unit of code, not a unit of UI, not a database operation. *"Submit a director's resignation"* is a use case. *"List active directors as of a date"* is a use case. *"Run today's gazette publication"* is a use case.

A use case is implemented by an **interactor** (Robert Martin's term in *Clean Architecture*). The interactor mediates between **boundaries** (the adapters that drive or are driven by the application) and **entities** (the domain model with its business rules and state). The interactor receives commands from a boundary, orchestrates the flow by calling into entities and other ports, and returns a result. *The interactor drives the use case; the use case drives the entities.*

A **port** is a *use case boundary*: the interface that defines a use case from outside the application. The interactor is the implementation of the use case *behind* the port. The mapping across traditions:

| Clean Architecture (Martin) | Hexagonal (Cockburn) | Layered (Fowler) |
|---|---|---|
| Boundary | Adapter | UI / persistence layer |
| Input Boundary, Output Boundary | Driving port, Driven port | Service interface |
| Interactor | Use case implementation behind a port | Application service |
| Entity | Domain model (inside the hexagon) | Domain model |

The discipline is to keep use cases focused on **logic, not infrastructure** — on the business requirement (*what must be true to file a resignation?*) rather than on database tables, ORM choices, or web frameworks. Because use cases are cleanly separated from technology concerns, **they are easy to test**. This is the practical payoff of ports and adapters.

**The key insight**: *the test is just another adapter*. The use case boundary is the test case boundary. Tests focus on behaviour (expressed as use cases), not on units of code. Instead of driving the application through a UI, you drive it through a test — the test sits where the HTTP adapter would sit, exercises the same port, runs the same interactor. **The objective of TDD is to test your use cases**, against the interactors, through the ports. **The port is the unit-test boundary.**

### Interactor

(Robert Martin, *Clean Architecture*.) The implementation of a use case. Sits behind a port. Receives commands from a boundary, orchestrates the flow by calling into entities and other ports, and returns a result. Most application logic lives here. In the Polylith registry, interactors are the command functions in the `filing` component and the runner in the `workflow` component.

### Boundary

(Robert Martin.) The interface or adapter that mediates between a use case and the outside world. Synonymous with *adapter* in Cockburn's vocabulary — the terminology is interchangeable. *Input boundaries* (driving) carry commands inward; *output boundaries* (driven) carry the application's requests outward.

### Entity

(Robert Martin.) Business rules and state that exist independently of any specific application. In DDD vocabulary, the domain model. In our registry, entities are the pure domain components: `company`, `director`, `filing-validation`, `company-invariants`, the aggregate folds. *Use cases drive the entities; entities don't know about use cases.*

### Actor

A role external to the system — a person (a filer, a registrar, an examiner), another system (BRIS, a payment processor), a scheduler, a regulator. Actors *drive* the application through driving ports, or are *served by* the application through driven ports' responses. They are the parties whose interests the use cases serve. *Use cases are written from the actor's perspective.*

### User story

A short, user-focused description of a desired capability, conventionally in the form *"As a [role], I want [capability], so that [benefit]."* User stories are placeholders for conversations, not specifications — they capture intent without prescribing implementation.

> *"As a company secretary, I want to file a director's resignation, so that the register reflects the company's current board within statutory deadlines."*

### Acceptance criteria

The conditions a user story must satisfy to be considered done. Often written as concrete statements, sometimes in Given-When-Then form (Gherkin / BDD), so they can be checked deterministically.

> *"Given a company with one director, when a resignation is submitted for that director, then the submission is rejected with reason `would-leave-no-directors`."*

Acceptance criteria become the basis for acceptance tests. Good ones express *behaviour*, not implementation: *"the system rejects the submission"*, not *"the API returns HTTP 422"*.

---

## Tests

Test categories overlap. The useful distinction is *what fails when the test breaks* — domain logic, adapter behaviour, system wiring, or non-functional properties.

**Guiding principle across all categories**: *avoid coupling tests to technology*. Tests should look like behaviour statements, not infrastructure procedures. The more a test reads as *"given this state and this command, the system does this"*, and the less it reads as *"set up Spring context, mock JPA repository, expect SQL query X"*, the more it survives infrastructure changes — exactly as the production code does.

### Acceptance test

A test that verifies the system meets a user story's acceptance criteria. Acceptance tests describe behaviour *at the use-case level* — they don't care which database or HTTP library you use. In a well-layered system, an acceptance test is just an adapter that drives a use case through its port. Tools like Cucumber and SpecFlow exist, but plain code-as-spec works equally well; the key is that the test reads as a *behavioural statement*, not a procedure. Acceptance tests are typically owned (or at least readable) by the people who specified the requirement.

### Unit test

A test of a single use case through its port boundary. **The port is the unit-test boundary**: you test what the interactor does in response to commands, with in-memory adapters wired in. No mocking in the traditional sense, no real I/O. A unit test does *not* test private helper functions in isolation — it tests *behaviour expressed as a use case*. Most of the test suite for a hexagonal system is unit tests of this kind, and they run in microseconds.

For pure domain logic (calculators, validators, invariants, projection folds), the unit test is even simpler: values in, values out, no adapters at all.

### Integration test

A test that exercises an adapter's interaction with its port against real infrastructure. *Does the Postgres adapter correctly implement the event-store port? Does the Stripe adapter handle the orders-then-payments flow? Does the SFTP adapter actually deposit the gazette file?* The interactor is not the focus; the adapter and its translation between port and technology is.

In practice, you rarely test the adapter in isolation. You verify that *the interactor calling through the port produces the right effect on the external system, and that the adapter's translation of incoming data is correct*. Integration tests typically run against real infrastructure or close approximations — Testcontainers for Postgres, Stripe's sandbox, an embedded SFTP server.

### Contract test

A test that verifies the agreement between two parties. Two flavours:

- **Consumer-driven contract**: a consumer expresses what it expects from a provider; the provider verifies its behaviour matches. (Pact is the canonical tool.) Useful for service-to-service integrations.
- **Port contract**: all adapters for the same port must satisfy the same observable behaviour. The Postgres adapter and the in-memory adapter for `event-store` must agree on what `append!` does when the version is stale. A contract test written against the port and re-run against each adapter catches divergence.

In hexagonal systems the *port* contract is more important than any cross-service contract — it is what makes adapters truly interchangeable.

### System test

A test that drives the whole system from outside, end-to-end, as a black box. *Submit a resignation through the public HTTP API; verify the event lands in Postgres, the email is sent, the gazette manifest is published.* System tests are slow, brittle, and high-value — they catch wiring problems no narrower test will. Keep them few, focused, and stable. Most teams have ten meaningful system tests, not ten thousand.

### Performance test

A test that verifies non-functional requirements: latency, throughput, resource consumption, scalability. Sub-types:

- **Load test** — sustained traffic at expected production levels.
- **Stress test** — traffic beyond expected, looking for the breaking point.
- **Soak test** — long-duration runs to find leaks or degradation.
- **Spike test** — sudden surges to validate auto-scaling and backpressure.

Performance tests usually run against production-like infrastructure. In a registry, the relevant scenarios are statutory-deadline bursts (everyone filing on the last day) and historical-query loads (researchers running large temporal queries).

### Property test

A test that asserts a property *for all inputs in a range*, with the inputs generated by the framework. Typical claim: *"For any company state and any resignation command, applying the resignation never produces an active company with zero directors."* Property tests are most useful against pure code — invariants, calculators, projection folds. With ports and adapters, property tests run in milliseconds because the pure core has no I/O.

---

## Architectural concepts

These are treated at length in `design-grounding.md`; the entries here are short for reference.

### Coupling

Two modules are *coupled* if a change to one forces a change to the other. Forced co-change, not import count. The central problem of software design. **Forced co-change propagates *against* the dependency arrow** — if A depends on B, a breaking change in B forces A to change. So you point arrows at stable things.

### Cohesion

A module is *cohesive* when it is subject to the same forces of change. Its contents all change for the same reasons. The dual of coupling: low coupling = modules don't share fate when they shouldn't; high cohesion = a module's contents do share fate when they should.

### Layering

The most basic tool for low coupling and high cohesion. A layer is a boundary across which dependencies flow in one direction only. Layers point at *stable* things; volatile things depend on them.

### Application logic

(a.k.a. *service layer*, Fowler.) Orchestration: sequencing, dispatch, retry, workflow. *"Validate, charge payment, append event, publish to gazette."* Engages with effects. Changes when architecture or integrations change.

### Domain logic

(a.k.a. *domain model*, Fowler; *entities*, Martin.) Rules about the world: calculations, validations, invariants, projections. *"What is the fee for a resignation in 2027?"* Pure functions. Changes when the law or business changes.

### Ports and adapters

(Cockburn, *Hexagonal Architecture*.) A variation of layered architecture. The application contains the rules; adapters abstract inputs and outputs; ports are *purposeful conversations* between actors and the application. **Significance**: dependencies go inward — application depends only on ports (which it owns), never on adapters.

### Driving port

A conversation an actor initiates with the application. The application's *intent surface*: the things it can be asked to do. Examples: `submit-resignation`, `directors-as-of-date`.

### Driven port

A conversation the application initiates with the outside world. The application's *needs surface*: what it needs the outside world to do. Examples: `event-store`, `payment-gateway`, `email-sender`, `clock`.

### Adapter

A module that translates between the outside world's vocabulary and a port's intent. Driving adapters (HTTP, CLI, scheduler) call driving ports. Driven adapters (Postgres, Stripe, SFTP) implement driven ports.

### Anti-corruption layer

(Evans, *Domain-Driven Design*.) A boundary translation between your domain and an external partner's model. Keeps external vocabulary, status codes, and quirks out of your core. Every external system gets its own ACL.

### Functional core, imperative shell

(Bernhardt.) Push logic into pure functions (the *core*); keep effectful code thin (the *shell*). The core decides; the shell carries out. The practical consequence: most of the application is testable without mocking — values in, values out.

### Dependency Inversion Principle

(Robert Martin, the *D* in SOLID.) *Depend on abstractions, not concretions. Abstractions should not depend on details; details should depend on abstractions.* Ports are the abstractions; adapters are the details. This is the rule that makes ports and adapters work.

---

## Domain and time

### Aggregate

(DDD.) A cluster of entities and value objects with a single root that enforces invariants — the boundary across which the system guarantees consistency. *Company* is an aggregate root in the registry; its directors are entities within the boundary.

### Event sourcing

The pattern in which state is derived from a sequence of *events*, rather than stored directly. The event log is the truth; current state is a projection.

### Projection

A read model derived by folding events. Projections are disposable — they can always be rebuilt from the log. *"Current directors"*, *"directors as of any date"*, *"BRIS export view"*: all projections.

### CQRS

(Command / Query Responsibility Segregation.) The separation of write paths (commands, events) from read paths (projections, queries). Often paired with event sourcing.

### Saga

(a.k.a. *workflow*, *process manager*.) A long-running, multi-step process modelled as data. Each transition is an event. The saga is queryable and resumable. *"Filing v5"* — the six-eyes workflow — is a saga.

### Valid time

When something happened in the world. *"Resigned on 1 March."*

### Transaction time

When the system learned about it. *"Filed on 15 March."*

### Bitemporal

Storing both valid time and transaction time on every event, so that *"what was the registry's belief on date X about date Y?"* is a first-class query. Essential for statutory systems where corrections must be auditable.

### Effective dating

Marking a piece of reference data (a fee schedule, a rule version, a workflow definition) with the dates over which it applies. The pattern that makes historical replay correct.

### Idempotence

The property that an operation can be safely retried. *"Charge €40"* is not idempotent; *"charge €40 for filing-receipt #12345"* is. Every operation crossing an external boundary needs an idempotency key.

---

## Polylith vocabulary

(For the full treatment see `polylith-registry-guide.md`.)

### Workspace

The single monorepo containing all components, bases, and projects.

### Component

A reusable brick with a public *interface* namespace and a private implementation. Components hold domain logic, ports, or adapter implementations.

### Base

An entry-point brick: an HTTP API, a CLI, a scheduler, a worker. A base is where the application meets the outside world.

### Brick

Component or base. Bricks communicate only through declared interfaces; the `poly` tool enforces this.

### Project

A deployable artifact. A project is a `deps.edn` that picks which components and bases compose into one runnable thing.

---

## How the vocabularies fit together

The series uses three overlapping vocabularies — DDD (Evans), Clean Architecture (Martin), and Hexagonal (Cockburn) — alongside our own Polylith implementation language. The unifying pictures:

**Following a single use case through the stack:**

> An actor (filer) initiates a driving conversation with a driving adapter (HTTP). The adapter translates the request into a domain command and invokes the driving port (a use case boundary). Behind the port, the interactor (the use case implementation, living in `filing` commands) orchestrates: it loads state by calling into entities (the company aggregate), applies pure decisions (validators, invariants, fee calculation — all domain logic), then writes results outward by calling driven ports (event-store, message-bus, payment-gateway). Driven adapters (Postgres, Kafka, Stripe) carry those calls out to real infrastructure.

**The test version of the same path:**

> A test plays the role of the driving adapter. It calls the same driving port with the same command, runs the same interactor, exercises the same entities, and drives the same driven ports — but with in-memory adapters in place of Postgres, Kafka, and Stripe. The application doesn't know the difference. The test is just another adapter.

That is the architectural commitment in one sentence: **the test is just another adapter.** Everything else in this series — coupling, cohesion, layering, ports, dependency direction, functional core, anti-corruption, event sourcing, bitemporal time, workflow versioning — is in service of making that sentence true.
