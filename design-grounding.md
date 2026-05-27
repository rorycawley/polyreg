# Grounding Document — Full

> The comprehensive reference with explanations behind each principle. For the one-page version to read before a design session, see `design-grounding-card.md`. This document is for the deeper read: each principle's *why*, the cross-references, the registry-specific elaborations, and the architectural escape hatches.

---

## Core premise

You are modelling **behaviour**, not state.

A corporate registry is not a database of companies. It is the set of policies that govern how companies come into existence, file information, change form, and dissolve. State at any moment — who the directors *are*, who they *were*, where the registered office *is*, where it *was* — is a projection of accumulated behaviour: every appointment, resignation, address change, and resolution ever filed.

If you start from tables and fields, you have already missed the point. Your users are not asking for the contents of a table; they are asking for the temporal life of a company.

> Ask first: *what does the business do?*
> Then: *what rules govern it?*
> Only then: *what values does it produce, and how do they accumulate into the temporal life users actually consume?*

---

## A note on state (Hickey)

Throughout this document, *state* is used in Rich Hickey's sense: **the value of an identity at a moment in time**. Not "the contents of a database". Not "what an object currently holds". State is a *value* — immutable, comparable, nameable — anchored to a moment.

Hickey's framework distinguishes four things that OO codebases tend to collapse:

- A **value** is a timeless fact. `{status: 'active', registeredOffice: '...', asOf: '2018-03-14'}` is true forever.
- An **identity** is a continuity over time. "The company Acme Ltd" persists across decades of changes — it has no fixed contents, only a name and a thread of changes.
- A **state** is the value of an identity at a moment. The state of Acme Ltd on 2018-03-14 is one value; its state at `now` is another. *Current* state is just one cut.
- A **place** (a database row, a memory cell, a Clojure atom) is the mechanism that holds the successive states of an identity.

Identities don't have *a* state. They have *a succession of states over time*. Values across a temporal dimension.

For a registry this distinction is foundational, not philosophical. When someone asks *"what is the registered office of company #42?"*, they are asking for the state at `now`. When they ask *"what was the registered office on 1 January 2018?"*, they are asking for the state at that moment. Both questions have the same shape; both are first-class. A system that can only answer the first one — that treats *current* state as primary and history as an afterthought — has the wrong model.

**The full series of states is what users actually need.** Customers, regulators, litigators, journalists, and BRIS consumers all want the temporal life of a company available, the same way they want today's snapshot. *Current* state is one slice through a much richer temporal structure; it is a convenience, not a foundation.

Read this into every later use of the word *state* in this document. When you see "state", read "state-at-a-moment". When you see "current state", that's the special case where the moment is `now`. The default plural — states over time, the temporal series — is what the registry is *for*.

---

## The primary lens: coupling and cohesion

**Dependency is the key problem in software development at all scales.**

Two ideas, both expressed in terms of *change*, sit at the heart of every structural decision:

**Coupling** is what happens *between* modules. **Two modules are coupled if a change to one forces a change to the other.** That is the operational test, and it's sharper than it sounds. Coupling is not "module A imports module B". Coupling is not "module A references module B's types". Coupling is *"I cannot change A without also touching B"*. It is about forced co-change, not reference count. Two modules can name each other freely and be loosely coupled if changes to one don't propagate. Two modules can never name each other and be tightly coupled if a schema, a protocol, an assumed ordering, or an implicit contract braids their fates together.

**Cohesion** is what happens *within* a module. **A module is cohesive when it is subject to the same forces of change** — when the things inside it all change for the same reasons, in response to the same external pressures. A module that contains things that change for different reasons (a "user record" carrying billing settings, notification preferences, and login credentials, say) is *incohesive*: it is pulled in different directions whenever any of its disparate concerns changes.

The two are duals of the same idea. Both are about *which things share fate*:

- **Low coupling** = modules *don't* share fate when they shouldn't.
- **High cohesion** = a module's contents *do* share fate when they should.

The failure modes mirror each other. A badly factored module either has things in it that should be separate (low cohesion: this module is pulled in too many directions at once) or pieces outside it that belong inside (often manifesting as high coupling: a change here forces a change there because they actually belong together).

Coupling kills software. It is a worse problem than DRY violations, worse than duplication, worse than most other design deficiencies — because forced co-change is exactly what makes every change expensive and every refactor dangerous. Low cohesion produces the same disease in a different shape: a module becomes a junk drawer, every change crosses concerns, and the meaning of *"I changed X"* becomes unclear because *X* has no single coherent purpose.

**Layers are the most basic tool for achieving low coupling and high cohesion at scale.** A layer is a boundary across which dependencies flow in *one direction only*. Within a layer, things share a concern and change for the same reasons (cohesion). Across a layer boundary, the dependent side depends on the more abstract side; the abstract side is unaware of its dependents (coupling, controlled). The mechanism is worth naming: **forced co-change propagates *against* the dependency arrow**. If A depends on B, a breaking change to B forces a change to A — never the reverse. So you point dependency arrows at the *most stable* things in the system and away from the least stable. Several principles below are specific instances of layering: *Ports and adapters* makes the domain the stable abstract layer with infrastructure adapters depending on it; *Functional core, imperative shell* layers pure logic inside an effectful shell; *Anti-corruption layer* is named for what it is — a layer between your domain and an external partner's model. Polylith's components / bases / projects form a layered structure too: bases depend on components, never the reverse. The discipline is the same across all of these: dependencies flow one way, and crossing the boundary requires a contract.

**A useful categorical distinction sits underneath much of what follows: domain logic versus application logic.** Both are colloquially called "business logic", but they change for different reasons and belong in different places.

*Domain logic* is about the domain itself — the rules, the calculations, the constraints, the meanings. *"What is the late-filing penalty for an annual return filed sixty days overdue in 2027?"* is domain logic. *"Does this director's residence satisfy the in-country rule?"* is domain logic. *"What is the company's state given this sequence of events?"* is domain logic. Domain logic is overwhelmingly pure — same inputs, same outputs, no I/O. It answers questions *about the world*. It changes when the law changes, when business policy changes, when the domain itself evolves.

*Application logic* is about the *responsibilities* of the application — sequencing, coordination, workflow. *"Validate, then check invariants, then calculate the fee, then append the event, then publish to the bus"* is application logic. *"Subscribe to the filing stream, retry on transient failure, dispatch by event type"* is application logic. *"When a filing is accepted, send a confirmation email and publish to the gazette and notify BRIS"* is application logic. Application logic engages with effects and orchestrates across components. It decides *what the system does in response*. It changes when the architecture changes, integrations change, operational requirements change.

This is the classic **service-layer / domain-model** split from layered architecture. Fowler's *Patterns of Enterprise Application Architecture* names them explicitly; Evans's *Domain-Driven Design* calls the service layer the *application layer*. The vocabulary differs across texts; the underlying split is the same. The service layer (application logic) coordinates use cases by calling into the domain model (domain logic); the domain model contains the rules and meanings that make the business what it is.

The two kinds of logic should not share a home. Mixing them is one of the most common design mistakes: the fee calculator that sends an email; the HTTP handler that performs business validation; the workflow that hard-codes a tax rate. Each braids two concerns into one place, producing forced co-change between things that change for entirely different reasons (high coupling) and low cohesion (one module pulled in two directions).

In the corporate registry built up through `polylith-registry-iterations.md`, domain logic lives in pure components (`fee-calculator`, `late-filing-penalty`, `filing-validation`, `company-invariants`, `event-upcasters`, the company aggregate fold, projection folds). Application logic lives in orchestrating components and bases (the `filing` commands that coordinate domain functions with effects, the `workflow` component, the HTTP and worker bases, retry and dispatch logic). The ports between them (`event-store`, `message-bus`, `payment-gateway`, `email-sender`, `tracer`) are the seams.

This distinction is closely related to but not the same as *Functional core, imperative shell* below: that principle is about *where* I/O happens (in the shell, not the core); this distinction is about *what kind of reasoning* happens (rules about the world versus orchestration of the system). The functional core typically holds the domain logic; the imperative shell typically runs the application logic. But the two distinctions are orthogonal — a workflow definition is pure (it lives in the functional core) and yet is application logic, not domain logic.

Every structural decision in this system is made with coupling and cohesion as the primary concerns.

Many of the principles below are tools for managing both. *Decomplect* targets coupling within a function. *Make policies explicit, findable, named* is cohesion at the level of business rules: one policy, one home. *Make context explicit* surfaces hidden coupling to global state. *Ports and adapters* keeps the domain independent of infrastructure (low coupling) while making each adapter responsible for one external system (high cohesion). *Functional core, imperative shell* separates by cohesive concern (pure here, effectful there) and unhooks each from the other. *Anti-corruption layer* concentrates one external partner's vocabulary in one place (cohesive translator, decoupled domain). *Commands over CRUD* keeps callers from coupling to your storage shape. *Events over state* keeps consumers from coupling to a particular projection. *Messages over sync calls* decouples components in time, space, and availability.

When you weigh two designs, ask the change questions first. Two diagnostics, used together:

- *If I change this, what else must change?* — the coupling question.
- *What forces of change is this module subject to?* — the cohesion question.

Ask DRY second. Ask cleverness last.

---

## Quick reference

### Foundations

#### 1. Behaviour first, state second
- A company is not a row. It is the consequence of `incorporate`, `appointDirector`, `changeRegisteredOffice`, `dissolve`.
- A filing is not a record. It is the projection of `submit`, `validate`, `accept`, `gazette`.

#### 2. Commands over CRUD; intent over state-mutation
- The `R` is fine. The `CUD` is not.
- ❌ `PUT /companies/42` with a body of fields. Anonymous state change.
- ✅ `POST /companies/42/change-registered-office`. Named intent.
- Commands name what the user is *trying to do*. Events name what *happened*. They are duals.

#### 3. Make policies explicit, findable, named
- ❌ `if (filing.daysLate > 0) fee += filing.daysLate * 3` buried in a controller.
- ✅ `LateFilingPenaltyPolicy.apply(filing) → Fee`. One place to read, change, test.

#### 4. Value, identity, state, place (Hickey)
- A *value* is a timeless fact. An *identity* is a continuity. A *state* is the value of an identity at a moment. A *place* is the mechanism that holds successive states.
- OO codebases collapse all four into "object". Don't.
- `{companyId: 42, asOf: '2026-05-27'}` — a value. `Acme Ltd` — an identity. `Acme on 2018-03-14` — a state. The `companies` row — a place.

#### 5. Decomplect (Hickey)
- Don't braid the *decision* "is this filing valid?" with the *action* "persist it and notify BRIS".
- Don't braid identity (this company, over decades) with state (this snapshot of it).
- Complecting is coupling by another name.

#### 6. Names carry the design (Tellman)
- ❌ `process(filing)` — hides everything.
- ✅ `applyFilingValidationRules(filing, ruleSet) → ValidationOutcome`.

#### 7. Make context explicit (Tellman)
- ❌ `calculateFee(filing)` that reads a global `currentFeeSchedule`.
- ✅ `calculateFee(filing, feeSchedule, asOfDate)`.

#### 8. Simple ≠ easy (Hickey)
- Simple = one strand, unbraided.
- Easy = familiar, near-to-hand. They are different. Choose simple.

### Modelling the world

#### 9. Events are the truth; state at any moment is a projection
- ❌ Updating a `directors` table when a resignation is filed.
- ✅ Recording a `DirectorResignationFiled` event. "Directors at any moment" — current or historical — is a query over the event log.
- The *full temporal series* is the user-facing reality. Current state is just one cut.

#### 10. Time is data, and there are two clocks
- *Valid time*: when something happened in the world ("resigned 1 March").
- *Transaction time*: when the system learned about it ("filed 15 March").
- Store both. Statutory questions are bitemporal questions.

#### 11. Schema evolution: events are forever, code is not
- ❌ Migrating event payloads when the shape changes.
- ✅ Version events from day one. `DirectorAppointedV1`, `V2`. Upcasters translate old → new at read time.

#### 12. Read models are disposable; the log is sacred (CQRS)
- One event log, many projections: "current directors", "directors as of any date", "filings due in 30 days", "BRIS export", "audit trail".
- A read model is rebuildable from events. An event is not rebuildable from a read model.
- Don't be afraid to specialise.

#### 13. Reference data is not transactional data
- Reference: codes, taxonomies, classifications (currencies, countries, NACE, share-class types). Slowly changing, externally sourced, versioned by effective date.
- Transactional: filings, payments, status changes. Event-driven.
- Different lifecycles, different storage, different validity semantics. Don't conflate them.

#### 14. Policy parameters: reference data that drives behaviour
- Some reference data *labels* things. Some *drives* — tax rates, fee schedules, fraud thresholds, refund windows, shipping zones, late-filing penalties, payment-provider-by-country tables.
- Always versioned by effective date.
- Always passed *in* to the function that uses it — never read from a global.
- Change is policy- or law-driven. Record those changes as events.

#### 15. Rules themselves are versioned and effective-dated
- Not just parameter values change — the *logic* of policies does too. Validation rules, calculation algorithms, decision trees.
- A 2020 filing must be processable under 2020 rules, not today's.
- Strategies: keep historical rule versions in code; encode rules as data with effective dates; record rule changes as events.
- Replay through historical rules is the test that proves you got this right.

### Architecture

#### 16. Ports and adapters: the domain owns its interface (Cockburn)
- **The whole point is the direction of dependency.** Dependencies go *inward*, toward the application. The application depends only on **ports** (which it owns). Adapters depend on ports. The application *never* depends on any adapter — that arrow does not exist.
- **Why this matters: forced co-change propagates *against* the arrow.** If A depends on B, a breaking change to B forces A to change. So you point arrows at *stable* things and away from *volatile* things. The application (domain rules) is stable; adapters (infrastructure) are volatile. Hexagonal points adapters at ports, never the reverse — so adapter churn is contained. This is *Dependency Inversion* (Martin, SOLID): details depend on abstractions, never the reverse.
- A variation of layered architecture that explicitly separates **application** (the rules) from **adapters** (input/output abstraction).
- **Ports** are *purposeful conversations* between actors and the application — named exchanges with intent, not pipes.
  - *Driving ports*: what actors say *to* the application (`submit a resignation`, `directors as of 2018-03-14`).
  - *Driven ports*: what the application says *outward* (`persist event`, `charge card`, `push to BRIS`, `what time is it`).
- **Adapters** translate between the outside world's vocabulary and the port's intent. HTTP adapter, Postgres adapter, Stripe adapter, SFTP adapter — each one technology-specific. Adapters depend on ports; ports never depend on adapters.
- **The payoff: the application layer has no I/O of its own, so testing it requires no mocking.** Pure parts of the application (calculators, validators, deciders, folds) need no adapters at all — values in, values out. Orchestration parts wire in in-memory adapters that are *real working implementations* (a `HashMap` for the event store, an atom for the bus), not test doubles with rigged behaviour. Tests run in microseconds; TDD on the domain becomes routine.

#### 17. Functional core, imperative shell (Bernhardt)
- ❌ Inside `acceptFiling()`: validate → query DB → charge payment → email customer → write to event store → notify BRIS.
- ✅ Pure `decide(filing, state, rules) → Decision`. A thin shell carries out the Decision.

#### 18. Make invariants first-class
- "An active company has ≥ 1 director" is not a defensive check scattered through services. It is a named, owned, single-source-of-truth rule — true at every moment of the company's life.

### Boundaries

#### 19. Prefer messages over synchronous calls (Hickey)
- ❌ Filing handler synchronously calls payment, then BRIS, then email service. Coupled in time, space, availability.
- ✅ Filing handler emits messages. Payment, BRIS, email each consume independently when ready.
- In-process queues (channels, core.async) or out-of-process buses (Kafka, RabbitMQ, SQS) — same principle, different scope.
- Trade-off: eventual consistency. Be honest about it.

#### 20. Idempotence at every boundary
- ❌ "Charge €40."
- ✅ "Charge €40 for filing-receipt #12345." The receipt id is the idempotency key.
- Same principle for email, SFTP gazette push, BRIS notifications.

#### 21. Errors are values, not control flow
- ❌ Payment gateway throws `TimeoutException`, bubbles four layers up, ends as a 500.
- ✅ `charge(...) → Result<Receipt, ChargeFailure>` with enumerated failure modes.

#### 22. Anti-corruption layer at integration seams (Evans)
- Every external system has its own model. Don't let it into yours.
- ❌ `Company.brisStatusCode = 'ACTV'` in your core.
- ✅ A `BrisTranslator` at the edge. Core speaks domain; translator handles BRIS.

#### 23. Model long-running work as data
- A filing is not a method call. It is a process: minutes to days long.
- Persist the workflow itself. When a customer asks "where is my annual return?", you must be able to answer.

---

## The why

### 1. Behaviour first, state second
Schema-first design freezes your assumptions about state before you understand what changes it. You design a `companies` table with columns for `status`, `registered_office`, `directors_csv`(!), and then spend the next ten years bolting on `status_history`, `previous_offices`, `director_changes` to recover the history you discarded.

If you start from behaviour, the questions are: *what can happen to a company?* and *what rule governs each one?* The schema falls out of those answers, not the other way round.

In a registry this matters most because the *temporal life* of a company is the legal record. A filing is not a state update; it is an event in the life of the company. Designing around *current* state makes history a second-class citizen. Designing around behaviour makes the full temporal series primary; current state is just one slice.

### 2. Commands over CRUD; intent over state-mutation
A `PUT /companies/42` with a JSON body strips every piece of business meaning at the door. The system sees "fields changed"; it does not see *why*. Was this an address change? A regulatory correction? A merger consequence? A typo fix? Each of those has different rules, different fees, different downstream effects (gazette? BRIS? notify shareholders?). CRUD discards that information before any policy can act on it.

Task-based endpoints preserve intent. `POST /companies/42/change-registered-office`, `POST /filings/{id}/submit`, `POST /companies/42/appoint-director`. The endpoint *is* the verb. The body carries the data for that verb. The handler can validate the right rules for that specific intent, emit a meaningful event (`RegisteredOfficeChanged`, not `CompanyFieldsUpdated`), calculate the right fee, and route to the right downstream processes.

This is the API-shaped form of *events are the truth*. Just as you do not store state mutations, you do not *accept* state mutations. You accept commands — named intents — and produce events. Commands and events are duals: one says *"do this"*, the other says *"this happened"*. Both should be in the ubiquitous language of the domain. `AppointDirector`, not `InsertDirectorRow`.

It is also a coupling decision. A CRUD API couples every caller to your storage shape: change a field, and every client breaks. A command API couples callers to *intents* — far more stable, because the verbs of the business change much more slowly than its tables.

Reads remain straightforward. `GET /companies/42` is fine. Queries have no intent. CRUD's R survives intact; the CUD does not.

### 3. Make policies explicit, findable, named
When a fee schedule changes — and it will, every budget — you want exactly one file to edit. When a regulator asks *"how does your system enforce the rule that a sole director cannot also be the company secretary?"*, you want to point at a single named function and run its tests in front of them.

Buried conditionals are the opposite. They scatter the rules across handlers, services, validators, and templates. The rule lives nowhere; it exists only as the emergent behaviour of dozens of branches. That is not a system you can audit, and a registry is, fundamentally, an auditable system.

This is cohesion in its purest form: one rule, one home, one set of forces of change. When the Finance Act amends the rule, exactly one file moves.

### 4. Value, identity, state, place (Hickey)
These four concepts are the most often confused in OO codebases, and the confusion is the source of most temporal bugs. A `Company` object that you mutate is a place pretending to be a value, conflated with an identity, holding successive states that are silently overwritten. The bug is that you can no longer reason about "the company" without knowing *when* — what code ran before this line, what the world looked like at that moment.

The discipline is to know which of the four you mean at every line:

- A **value** is a timeless fact. `{status: 'active', registeredOffice: '...', asOf: '2018-03-14'}` is true forever. You can pass it to another thread, log it, compare it, cache it. It will not change under you.
- An **identity** is a continuity over time. *Acme Ltd*, *the directorship of person #7 in company #42*, *the registered office of company #42*. An identity has no fixed contents — it has a thread of changes.
- A **state** is the value of an identity at a moment. `Acme on 2018-03-14` is a state; `Acme at now` is another state of the same identity. Identities don't *have a* state; they have *a succession of states*.
- A **place** is the implementation mechanism that holds the successive states — a database row, a memory cell, a Clojure atom. The place is *not* the identity, and a particular state is *not* the place's contents.

When you say "the company" in design discussion, force the question: *the identity, a particular state, the temporal series, or the place where states are stored?* The vocabulary makes the distinction free.

For a registry, this is what enables you to say *"the company as it was on 1 January 2020"* — and have that be a value (the state at that moment), not a database query whose answer depends on which migration has run since. It is also what enables the user-facing requirement: the full temporal series of an identity, available on demand.

### 5. Decomplect (Hickey)
*Complect* means "to braid together". Once braided, two concerns share fate: you can't change one without touching the other. Complecting is what coupling looks like at the level of a single function or module.

In a filing pipeline, the common braids are: *policy* with *mechanism* (the rule for late fees is mixed with how fees are stored); *decision* with *action* (the code that decides "this filing is valid" is the same code that writes it to disk and calls BRIS); *identity* with *state* (the function takes a `Company` that is both a long-lived identity and a snapshot at a moment).

Each braid costs you optionality. Unbraiding has a cost up front — more types, more functions, more glue — but the payoff is that you can change one strand without touching the others.

### 6. Names carry the design (Tellman)
Tellman's point in *Elements of Clojure* is that a name is a contract. `process(filing)` promises nothing; the reader must read the body to understand it. `applyFilingValidationRules(filing, ruleSet) → ValidationOutcome` names a role, a subject, a configuration, and a shape of answer. The signature alone tells you most of what you need.

If you cannot name a function cleanly, the function is probably doing more than one thing. The naming pain is information: it is your design telling you it is not yet decomposed.

### 7. Make context explicit (Tellman)
Hidden context is the most expensive kind of bug. A `calculateFee(filing)` that silently reads `currentFeeSchedule` from a singleton is fine — until you need to recalculate a fee as it would have been on the day of filing, or run the calculation under a future schedule for impact analysis, or test it deterministically.

In a registry, where the "as of" date is always part of the question, context-as-argument is non-negotiable. If `asOfDate` is implicit, you cannot honestly answer historical questions. If `feeSchedule` is implicit, you cannot test a fee change without rebuilding the world.

Implicit context is invisible coupling. Every silent global a function reads is a dependency the type system cannot see and the caller cannot control.

### 8. Simple ≠ easy (Hickey)
Hickey's distinction: *easy* is what is near to hand, familiar, fast to start. *Simple* is what is not braided — one concern, one strand, one job. An ORM is easy. A class hierarchy that "is-a"s its way into the domain is easy. A shared mutable cache is easy. None of these are simple.

Easy compounds — every easy decision today is harder to unwind tomorrow. Simple compounds the other way — every simple decision today is easier to recompose tomorrow. The registry will outlive your tenure on it. Choose simple.

### 9. Events are the truth; state at any moment is a projection
This is the most consequential idea on this list for your domain.

A registry's job is to record events: incorporations, appointments, resignations, address changes, charges created and satisfied, dissolutions. Those events are the legal record. *Any* state — current, historical, hypothetical — is a projection of the events up to a chosen moment.

When you store *current* state as primary and events as a side table, you make history second-class. You lose ordering. You struggle to reconstruct "what did the registry believe on day X". When a court asks for the directors as of a specific moment in 2019, your answer will involve excuses.

When events are primary, the temporal series is the model. `currentDirectors = fold(events) at now`. `directorsOn(2019-03-10) = fold(events) at 2019-03-10`. Both are the same operation; only the cut-off changes. The *full series* of states — every snapshot from incorporation to today — is derivable. And that series is what your users actually consume: the public register page, the BRIS export, the audit trail, the litigation bundle, the historical timeline. *Current* state is just the most common cut, not the only one and not the primary one.

### 10. Time is data, and there are two clocks
Most systems collapse *valid time* (when did it happen in the world?) and *transaction time* (when did we learn?) into a single timestamp. For a registry, that collapse is a lie.

A director resigns on 1 March. The form is filed on 15 March. The system processes it on 16 March. The gazette publishes on 20 March. Each of those is a real, separate, legally-meaningful date. "Who were the directors on 10 March, as known on 12 March?" and "who were the directors on 10 March, as known today?" are different questions with different answers, and both may matter — to BRIS consumers, to litigation, to retroactive corrections.

Bitemporal modelling is the discipline of keeping both clocks visible. It is uncomfortable at first — every fact is a 4-dimensional thing — but it is what your domain actually is. The alternative is to lie quietly until someone catches you.

### 11. Schema evolution: events are forever, code is not
Events are the record. They are immutable not as a programming preference but as a legal fact: the filing recorded on 14 March 2015 said what it said. Altering it is forgery.

But the *shape* of events will change. New fields appear. Concepts are renamed. Old concepts are deprecated. Over the lifetime of a registry — measured in decades — schema change is inevitable, recurrent, and never finished.

The discipline is: events are immutable, but the code that reads them is not.

- Version events explicitly from day one. `DirectorAppointedV1` is a distinct type from `DirectorAppointedV2`.
- Use *upcasters* — small functions that read an old event version and produce a new shape in memory, without rewriting what is stored.
- Or keep code that handles all historical versions in parallel and converges late.
- Never break readers of versions older than the data they consume.

This is the operational consequence of "events are the truth". The cost of planning for it on day one is small. The cost of retrofitting it five years in — when the event log has tens of millions of records and three external systems consume your published events — is enormous. Plan for it now.

### 12. Read models are disposable; the log is sacred (CQRS)
The event log is the source of truth. A read model is a derived view — a projection of events up to some moment, in some shape, for some query. CQRS — Command Query Responsibility Segregation — is the name often given to the architectural shape that follows from taking this seriously.

You will need many read models, and many of them will be temporal:

- A "current directors" view for the public register (state at `now`).
- A "directors as of any date" view for historical lookups (state at any moment).
- A "filings due in the next 30 days" view for reminder emails.
- A BRIS export view, in BRIS-shaped data structures.
- An audit-trail view that joins events differently.
- A fee-revenue dashboard.

Each is a different projection of the same events. None is sacred. If a read model is wrong, you rebuild it by replaying events. If a read model is slow, you optimise or replace it. If a new query arrives, you build a new projection for it; you do not contort an existing one to serve two masters.

The trap is treating a read model as primary. It becomes a source of truth in practice — services start writing to it, code starts depending on its schema as if it were stable — and you are back to schema-first thinking under a different label. Discipline: the log is the only thing you cannot rebuild. Treat it accordingly.

### 13. Reference data is not transactional data
Reference data is the slowly-changing context against which transactional data is interpreted. It splits into two kinds (see #14 for the second). The first is *labelling* reference data: codes, taxonomies, classifications. Currency codes (ISO 4217), country codes (ISO 3166), NACE industry codes, share class types, the gazette publication calendar. These identify and categorise but do not drive decisions on their own.

Transactional data is generated by behaviour in your system: filings, payments, appointments, resignations, address changes. The principles already laid out (events, bitemporal, idempotence) apply to it.

The mistake is conflating them. Two common shapes:

- Treating reference data as transactional — "we'll just keep updating the currency-code table" — and losing the temporal series. What did `EUR` mean on 1 January 2000? What did `IEP` mean before that? Reference data also has a series of states over time; throwing that away is the same mistake as throwing away company history.
- Treating transactional data as reference — "filings rarely change" — and assuming you can do casual schema migrations on something that is actually a legal record.

For a registry, almost all reference data needs both *effective-from* / *effective-to* dates (when the value applied in the world) AND *ingestion* dates (when you imported it). A NACE classification a company chose in 2010 must be interpreted against the NACE codes as they stood in 2010, not as they stand today. Bitemporal reference data is normal, not exotic. Storage, validation, and joins must all be aware of effective dates.

### 14. Policy parameters: reference data that drives behaviour
Some reference data labels things; some drives behaviour. Country codes label. *Policy parameters* drive — tax rates, fee schedules, late-filing penalties, fraud thresholds, refund windows, shipping zones, payment-provider-by-country tables. These are the values that make a policy concrete for a particular period. They are inputs to the rules from principle 3.

Three properties matter, all sharper here than for labelling reference data:

**Effective dating is mandatory.** A late-filing penalty calculation in 2019 must use the 2019 penalty table, not today's. With every Finance Act, every regulation change, the table moves. Using the wrong version is not a rounding error; it is wrong by amount. Every policy parameter needs `effective_from` and (where applicable) `effective_to`, with the same bitemporal care as transactional data — and for the same reason: historical recomputation must be possible.

**They must flow through the functional core as data, never as globals.** A `calculateFilingFee(filing)` that silently reads `currentFeeSchedule` is fine until the day you must recompute fees as they would have been on 1 January 2020. A `calculateFilingFee(filing, feeSchedule, asOfDate)` answers that question without rebuilding the world. This is principle 7 (Make context explicit) and principle 17 (Functional core, imperative shell), applied with extra force. The schedule passed in is the schedule that should have been in force on `asOfDate`.

**Changes to policy parameters are themselves events.** *"The late-filing penalty changed from €3/day to €5/day effective 2024-01-01, per Finance Act 2024 s.42"* is a fact worth recording — alongside its legal source. The history of policy-parameter changes is itself an audit trail, often a more important one than people expect: when a regulator or a court asks why a particular fee was charged in 2019, the answer is *"because this parameter set was in force at that moment, by way of this regulation"*. Don't smuggle these through schema migrations or silent table updates.

For corporate registries specifically: fee schedules, statutory deadline tables, late-filing penalty rates, BRIS export rules, beneficial-ownership disclosure thresholds, strike-off escalation timings, currency-conversion rules — all policy parameters. Each will change. Each change is policy- or law-driven. The auditor will eventually want to know which version was in force when, and why it changed.

### 15. Rules themselves are versioned and effective-dated
Principle 14 covered the *values* policies consume — tax rates, fee tables, thresholds — and the discipline of effective-dating them. But the *logic* of policies also changes. In 2020 the validation rule for a Form B1 might require seven fields with one cross-check; in 2024 it requires nine fields with three cross-checks and a referral to manual review under certain conditions. That is not a parameter change; it is a logic change. And historical correctness still requires that a 2020 filing was processed under 2020 logic.

This is bitemporality applied to behaviour itself. Rules have *valid-time* (when they were in force in the world) and *transaction-time* (when the system was updated to apply them). A regulator asking *"why did we process this filing the way we did in 2020?"* expects the answer to be *"because these rules, with this logic, were in force at that date — under these statutory instruments"*. Today's code is not the answer; today's code is a fact about today.

Three practical strategies, in increasing order of strictness:

**Keep all rule versions in code.** `B1ValidationV1`, `B1ValidationV2`, `B1ValidationV3` as separate namespaces or modules. A dispatcher picks the right version based on the date of the event being processed. The cost is code accumulation — old logic stays in the codebase forever. The benefit is exact replay and an honest answer to the regulator.

**Encode rules as data.** Where rules are structurally simple — decision tables, predicate sets, validation schemas — express them as data values with effective-from / effective-to dates. Versioning becomes a data-evolution exercise, not a code-evolution exercise: one engine takes a rule-set value and a filing, and the rule-set values are stored bitemporally. This is the same trick as principle 14 (policy parameters as data) extended up one level — to the structure of rules, not just their numbers.

**Treat rule changes as events.** *"RuleSet B1-validation V3 became effective 2024-01-01, per Companies (Amendment) Act 2023 s.14"* is itself a fact worth recording. The audit trail then includes not just what was decided but which rule version was applied and what statutory change brought it into force.

The strategies compose. Serialise rule-sets as data, store them in your reference-data store with effective dates, treat rule-set updates as events. The dispatcher becomes: *"give me the rule-set in force at this valid-time, as known at this transaction-time, and apply it."* Same query shape as everything else in a bitemporal registry.

For a corporate registry, expect to need this for: filing validation rules, fee calculation algorithms, late-filing penalty formulae, beneficial-ownership disclosure thresholds, strike-off escalation timelines, BRIS export rules, currency conversion rules. Each will be amended. Each amendment must be effective-dated. Each historical filing must continue to be processable under the rules that applied to it when it was filed.

**Workflows are a special case.** A process manager (#23) is a rule that spans time — a filing's processing takes hours or days, not microseconds. That means a workflow definition can change *while an instance is in flight*. The discipline is the same as above (version, effective-date, treat changes as events), but with one extra question: do in-flight instances stay pinned to their start version, or migrate forward? See #23 for the resolution.

A connection to your test suite: replaying events through historical rules is the test that proves you have done this right. If you can take a 2018 event log and produce the same 2018 audit results today, you have a system that survives policy change. If you cannot, your audit history is a fiction.

### 16. Ports and adapters: the domain owns its interface (Cockburn)

**The significance of ports and adapters is the direction of dependency, and the reason it matters is coupling.** Everything points inward, toward the application. The application depends only on ports (which it owns). Adapters depend on ports. **Nothing in the application depends on any adapter** — that arrow does not exist, ever. This is the *inversion* that gives hexagonal architecture its name and its power, and it is what distinguishes it from classic top-down layered architecture.

**Why direction matters: changes propagate against the dependency arrow.** If module A depends on module B, then when B changes in a breaking way, A is forced to change too. The arrow shows where *change pressure* comes from. To minimise coupling — the central concern of the whole design — you point dependency arrows at the **most stable** things in the system and away from the least stable. Coupling is asymmetric: it flows one way along the arrow, so the direction is everything.

In classic top-down layering the application depends *downward* on infrastructure. Infrastructure is the *least* stable thing in the system: databases are upgraded, message brokers replaced, payment processors swapped, government interfaces revised. Pointing the application's dependency arrow at infrastructure means every churn there propagates upward through the entire stack — the worst possible direction for coupling. One Postgres upgrade can crack a thousand domain modules.

Hexagonal flips it. Adapters depend on ports. Ports are owned by the application and named in domain vocabulary, which is the *most* stable thing in the system — the law changes, but it changes far more slowly than the database. Now adapter churn cannot propagate. When Stripe changes its API, the Stripe adapter changes. The port doesn't (its abstraction is in domain terms: *"charge this amount for this filing"*, not Stripe's request shape). And because nothing in the application depends on the adapter, nothing in the application is forced to change. The Stripe-related change is contained to one component.

This is the **Dependency Inversion Principle** — the *D* in Robert Martin's SOLID: *depend on abstractions, not concretions; abstractions should not depend on details, details should depend on abstractions*. Ports are the abstractions. Adapters are the details. By making details depend on abstractions and never the reverse, infrastructure churn is structurally prevented from reaching the application.

Ports and adapters does not eliminate the dependency between the application and the database — we still need a database. It changes *who depends on whom*. The application defines what it needs; the adapter is responsible for delivering it; coupling flows from adapter to port to application's needs, in that order. The hexagonal arrangement chooses the direction that minimises the cost of inevitable infrastructure change — and the cost of infrastructure change, over the decades a registry runs, is enormous.

A common shape of bad code is the application importing concrete infrastructure: `import postgres`, `import stripe`, `import smtp`. Once that import happens, the application is welded to the tech. Testing requires Postgres. Refactoring the database touches the rules. Replacing the payment processor means rewriting the validator. Ports and adapters makes that import architecturally impossible — and tools like Polylith make it physically impossible at build time.

Cockburn introduced ports and adapters explicitly as **a variation of the layered architectural style**, one that makes the separation between three things clear and enforceable:

- **The application** — what contains the rules. In our vocabulary, this is both the domain logic (the business rules) and the application logic (the orchestration). Both halves of "business logic" live inside the hexagon.
- **Adapters** — the modules that abstract the inputs to and outputs from the application. An HTTP adapter handles inbound web requests. A Postgres adapter implements persistence. A Stripe adapter handles payment. An SFTP adapter publishes the gazette. Each adapter holds technology-specific vocabulary so the application doesn't have to.
- **Ports** — Cockburn's evocative phrase: ports are *purposeful conversations* between actors and the application. Not pipes. Not just interfaces. *Named exchanges with intent.* Every port answers the question *"what is the conversation, and why?"* before it answers *"what is the type signature?"*.

Ports come in two directions, depending on who initiates the conversation:

- **Driving ports** are conversations *actors initiate*: a user submitting a resignation, a scheduler triggering the daily gazette run, an admin requesting a backfill. The application is acted upon. A driving port is the application's *intent surface*: the set of things it can be asked to do.
- **Driven ports** are conversations *the application initiates*: persisting an event, charging a card, sending an email, asking what time it is, pushing a manifest to BRIS. The application reaches outward. A driven port is the application's *needs surface*: the set of things it needs the outside world to do.

The dependency rule holds for both kinds. Driving adapters (HTTP, CLI, scheduler) depend on driving ports. Driven adapters (Postgres, Stripe, SFTP) depend on driven ports. The application depends only on its own ports — never on any adapter, driving or driven.

Three things fall out of this one rule:

**TDD becomes trivial because the application has no I/O concerns of its own.** With I/O delegated entirely to ports — and with the application depending only on those ports, never on the adapters that implement them — the application layer is *plain code you can test by feeding inputs and asserting outputs*. You do not *mock* anything in the traditional sense: no `when().thenReturn()`, no expectation-setting frameworks, no rigged test doubles. For the pure parts of the application (the calculators, validators, deciders, projection folds, aggregate folds — most of it) you do not need adapters at all: values in, values out. For the orchestration parts (the command handlers that compose decisions with effects) you wire in **in-memory adapters** — *real, working implementations* of the port that happen to use a `HashMap` instead of Postgres, an atom instead of Kafka, a fixed `Instant` instead of a wall clock. The application does not know which adapter it has; the test does. Tests run in microseconds; an entire decade of filings can be exercised in a single test suite. This is what genuine TDD on the domain looks like.

**Infrastructure decisions are deferrable — and changeable.** You can build, validate, and use the application before deciding whether the repository is Postgres or DynamoDB, whether the message bus is Kafka or RabbitMQ, whether the gazette publisher is SFTP or HTTP. The port defines the contract; the adapter is a choice you make later, and a choice you can change without touching the application. This is genuinely how long-lived systems survive vendor switches and platform migrations.

**Clients couple to ports, not implementations.** When the application is consumed by web layers, schedulers, batch jobs, and CLIs, those clients depend on the application's *driving ports* — its commands, its queries — not on the concrete services behind them. Replacing the implementation of any driven port leaves callers untouched.

A small risk: over-doing it. Not every dependency needs to be a port. Don't wrap `String.toUpperCase()`. Use ports for *meaningful conversations* — boundaries where infrastructure begins, where you might plausibly want to swap implementations, or where you need to substitute a fake for testing. If the answer to *"would I want to substitute this in a test?"* is no, use the thing directly.

This is the same idea as the anti-corruption layer (#22), applied to your own infrastructure rather than to external partners. It is the architectural complement to functional core, imperative shell (#17): ports define the seams, functional core lives behind them, imperative shell wires the adapters in. And it ties back to the lens: ports are how the *application layer* and the *adapter layer* communicate; the layering of the system is what ports make navigable. **Everything that works about this architecture works because the dependency direction is fixed.**

### 17. Functional core, imperative shell (Bernhardt)
A pure function — same inputs, same outputs, no effects — is the easiest thing in the world to test, reason about, parallelise, and reuse. An effectful function — one that touches a database, sends an email, charges a card, opens an SFTP connection — is the hardest.

The discipline is to push as much logic as possible into pure functions, and keep the effectful code as thin as possible. The pure core decides what should happen (a `Decision` value: events to emit, effects to dispatch). The shell carries it out: write the events, send the emails, call BRIS, charge the card.

In your domain this means a filing handler should look like: load state → call pure decider → interpret the decision into effects. Not: validate-while-querying-while-calling-payment-while-emailing. The latter is impossible to unit-test without dragging in half your infrastructure. The former runs in a millisecond on a laptop and lets you simulate a year of filings in a test suite.

**The practical consequence is that the application becomes testable without mocking.** The pure core takes values and returns values — feed it inputs in a test, assert the output. No database involved, no message broker, no test doubles, no `when().thenReturn()`, no `Mockito.mock(...)`. The pure core is the bulk of the application, and you test it the way you test arithmetic: input/output. The shell — small by construction — composes the core with real in-memory adapters (a `HashMap` for the event store, an atom for the bus) when tests exercise full command paths. There is nothing to mock because there is nothing in the pure core that does I/O. This is the difference between TDD that runs at the speed of thought and TDD that requires a Docker compose file. Combined with ports and adapters (#16), it is what makes a registry's whole decade-spanning domain testable in seconds.

This is the cleanest form of coupling control inside the system: the pure core is coupled to nothing but data; all coupling to the outside world lives in a thin, named, replaceable shell. It pairs with ports and adapters (#16): the shell is where adapters live and the core sees only ports.

### 18. Make invariants first-class
An invariant is something that must always be true — at every moment of an identity's life. *An active company has at least one director.* *A filing fee equals the sum of its line items.* *A beneficial-ownership percentage is between 0 and 100.* *Two filings cannot share a submission number.* *A dissolved company cannot file an annual return.*

If invariants live in five places, four of them will drift out of sync, and the fifth will be wrong. If invariants live in zero places, you will discover their violation in production, often years later, often when someone is angry.

The remedy is to make each invariant a named, owned, single-source-of-truth construct. In DDD terms this often means an aggregate boundary. In functional terms it often means a smart constructor — the only way to produce a valid value. Either way, the invariant has a home, and the rest of the system can trust that home.

This is cohesion applied to rules: an invariant and its enforcement are subject to the same forces of change, so they live in the same place.

### 19. Prefer messages over synchronous calls (Hickey)
A synchronous call braids three things together: the producer, the consumer, and the moment they meet. If the consumer is slow, the producer waits. If the consumer is down, the producer fails. If the consumer is overloaded, the producer cannot back off. The two are coupled in time, in space, and in availability.

A queue unbraids them. The producer emits a message and moves on. The consumer pulls when it is ready. The queue absorbs bursts, buffers during outages, and lets new consumers be added without changing the producer. Hickey's framing in *The Language of the System* and *Design, Composition, and Performance*: queues are the conveyor belts of software, and most components become much simpler once they are connected by queues rather than direct calls.

The same principle applies at two scales. *In-process* queues (Go channels, core.async channels, an internal `BlockingQueue`) decouple modules within a single service. *Out-of-process* buses (Kafka, RabbitMQ, SQS, NATS) decouple services across machines. Start in-process where you can; reach for the broker when you need durability or cross-process delivery.

For your domain the benefits compound:

- **Variable downstream latency.** A BRIS notification, an SFTP gazette push, a bank reconciliation can take milliseconds or minutes. A queue lets the filing handler return in milliseconds regardless.
- **Multiple consumers of the same event.** The current-directors projection, the BRIS export, the audit trail, the email service — all consume `DirectorAppointed`. With a queue, none of them know about the others.
- **Reliability.** Gazette publication should not be lost because SFTP was down for ten minutes. The message sits in the queue until the consumer is healthy.
- **Backpressure and smoothing.** Filings arrive in bursts (especially around statutory deadlines). The queue lets processing rates be controlled independently of submission rates.
- **Adaptability.** A new downstream — say, a new EU-wide register, or a fraud-detection consumer — can be added without touching the producer at all.

The cost is honesty about consistency. "When a filing is accepted, the email confirmation is sent" is a synchronous claim. "When a filing is accepted, an email confirmation is *eventually* sent" is the async truth. UX, monitoring, and customer expectations must be designed around eventual consistency, not against it.

Async also forces discipline on the rest of this section. Idempotence (#20) becomes non-negotiable: messages may be redelivered, re-ordered, or replayed during recovery. Errors-as-values (#21) becomes necessary: there is no stack trace across a queue. Long-running work as data (#23) is the natural shape: a multi-step process is a sequence of messages, not a call stack.

### 20. Idempotence at every boundary
Every external call can fail in the worst possible way: the request was received, the work was done, but the response was lost. Did the payment go through? Did BRIS get the notification? Did the email send? You cannot tell from the client side. So you retry.

Without idempotence, you double-charge customers, send duplicate gazette entries, and notify BRIS twice for the same event. With idempotence — an idempotency key on every external call, deduplication on receivers, operations designed to tolerate replay — retries become boring.

For your domain specifically: every payment must carry a stable idempotency key tied to the filing it pays for. Every gazette SFTP push must be deduplicable on the receiver (a manifest with stable ids). Every BRIS exchange must tolerate replay. Every outbound email must have a stable `Message-Id` you generate. The cost is a column or two in your event store. The benefit is sleep.

### 21. Errors are values, not control flow
Exceptions cross module boundaries invisibly. They turn the type system off. The caller does not know what can be thrown, so they catch nothing, or catch everything, or catch the wrong thing.

In integration-heavy code — payments, BRIS, SFTP, email, banks — making failure a value means writing functions whose return type *enumerates the things that can go wrong*. `charge(...) → Result<Receipt, ChargeFailure>` where `ChargeFailure` is `Declined | Timeout | InvalidCard | GatewayError`. The caller has to think about each case, or pass a specific failure upward intentionally. The compiler is on your side.

This pairs with idempotence: a `Timeout` is not a "failure"; it is *"unknown outcome, retry safely"*. The right type forces you to design that retry rather than wrap-and-hope.

### 22. Anti-corruption layer at integration seams (Evans)
Every external system has its own model: its own terminology, its own status codes, its own quirks, its own ideas about what "active" means. BRIS has a legal-entity status taxonomy. Your payment processor has a transaction-state machine. Your bank has account types and message formats. Your email provider has bounce categories. Each is fine within its own world and would be a corruption inside yours.

The *anti-corruption layer* — Evans, *Domain-Driven Design* — is a small, dedicated translation boundary per integration. Your domain code speaks domain concepts. The ACL translates to and from the external model. The external system's vocabulary never crosses the line into your core.

Without it, every BRIS schema change becomes a refactor through your codebase. Every payment-processor migration touches everything. Every change to your gazette XML format affects services that should not care. With it, each external system's churn is contained to one module.

This is coupling control at its most concrete: every external system you integrate with is a potential dependency that can change without warning. The ACL is the firewall. It is also cohesion at its most concrete: each ACL is subject to the forces of change emanating from exactly one external partner — when BRIS amends its protocol, the BRIS adapter changes, and nothing else. Note the symmetry with ports and adapters (#16): ports protect the domain from your *own* infrastructure choices; ACLs protect it from *external partners'* choices. Both keep the domain pure.

This overlaps with *make context explicit* and *decomplect*, but it earns its own slot because integration is *most* of what registry systems do. You integrate with payment processors, BRIS, banks, email, SFTP partners, identity providers, document-signing services, archival systems, and other government partners. Each is a potential source of corruption. Each deserves its own translator.

### 23. Model long-running work as data
A filing is not a method call returning in milliseconds. It is: receive → validate → request payment → wait for payment confirmation → process → publish to gazette → notify BRIS → email confirmation → archive. That spans seconds in the happy case and days when something is down.

If that process lives only in the call stack of one request, it dies when the process restarts, when the payment gateway is slow, when BRIS has a bad afternoon. And there is no answer to "what happened to my filing?"

The remedy is to make the workflow itself a persisted value — a saga, a state machine, a process manager, however you implement it. Each transition is an event. The workflow is queryable: which step is it on? Which steps have failed? When was the last retry? Customers can be told. Operators can intervene. The system can recover. The workflow becomes a thing you can reason about, not a thread you have to chase through logs.

**A workflow is itself a rule (principle 15) — but a rule that spans time.** It says *what steps must happen, in what order, with what dependencies, with what retry and compensation behaviour*. Those rules change: new steps are added, old steps are removed, retry policies are revised, the gazette step stops waiting for BRIS to acknowledge, and so on. Workflows are versioned and effective-dated, exactly like the rules in #15 — but with one wrinkle pure rules do not have: **a workflow instance can be in flight when its definition changes.**

Three strategies, in increasing order of effort:

- **Pin to start version.** Each workflow instance records the `workflow-version-id` it began under and runs that version to completion. New filings start under the new version. Old logic must remain executable. Simple to reason about and audit.
- **Migrate in-flight.** When the new version is deployed, in-flight instances are migrated forward at a safe transition point. Requires explicit migration code per version change, and a way to inspect each instance's current state to decide whether migration is safe.
- **Pin then re-evaluate.** Pin to the start version through the current step; re-evaluate version at each transition. Useful when changes are mostly additive (new optional steps that pre-existing instances can skip).

For a registry the right default is pin-to-start. Silently migrating an in-flight statutory filing to a new process invites the regulator's question *"under which version of the rules was this filing processed?"* and the answer should be one version, not a mixture.

Concretely: each workflow instance carries a `workflow-version-id` in its persisted state. Each transition event includes that version. The dispatcher loads the version *this instance is pinned to*, not the latest. Replay works the same way as for rules — feed the historical events through the historical workflow definition, and the same path is taken today as in 2018.

---

## The nuclear option: Polylith

If you reach the point where coupling is *already* causing major friction — refactors are dangerous, modules that should be independent are forced to co-change, the dependency graph is a knot — the principles in this document may not be enough on their own. They are guidance; they assume the person at the keyboard is willing to apply them. When the system is large enough, or the team is large enough, that goodwill alone will not keep coupling at bay, you need *enforcement*.

**Polylith** (Joakim Tengstrand, publicly announced 2018, originally for Clojure) is a software architecture and a tool that enforce decoupling at the build level. The system is built from small, Lego-like *components*, each with a declared public interface (its *interface namespace*) and a private implementation. Components compose into *bases* (entry points: HTTP APIs, CLIs, schedulers) and *projects* (deployable artifacts assembled from any subset of components and bases). The whole codebase lives as a single workspace — a monorepo with a prescribed layout.

The point of interest is the enforcement. The Polylith tool reads the workspace and statically checks that components only reach into each other through their declared interfaces. Any access to the internals of another component is a violation, and the tool refuses to validate the workspace — which, wired into CI, refuses to build. Coupling cannot grow accidentally. Adding a new component that reaches into the guts of an existing one fails fast, in the build, not in production six months later.

A few honest qualifications:

- **It is most mature in Clojure.** The official `poly` tool is Clojure-native and integrates with `tools.deps` and Leiningen. Polylith-inspired implementations exist elsewhere (e.g. David Vujic's Python port), but the level of tool-enforced guarantee varies by ecosystem.
- **It is heavyweight.** You commit to a workspace layout, a component model, an interface-first style of code, and a build pipeline that enforces all of the above. For a small system this is overkill. For a small team, it can be over-engineering. The principles in this document are usually enough below a certain scale.
- **It is most useful precisely when the other principles are slipping.** When the team is too large, the system too old, or the dependency graph too knotted to trust people to enforce the principles by hand, the tool does the enforcing.

In the vocabulary of this document, Polylith is the most opinionated possible answer to *Ports and adapters* (#16). Every component is a port. Every cross-component call is through a port. The tool refuses to let you cheat. Tengstrand himself has written on the relationship between Polylith and hexagonal architecture; if you have internalised principle #16, Polylith is what that principle looks like when it is mechanically enforced rather than left to discipline.

If you are starting a new system today: keep this option in mind, but build with the principles first. If you are already feeling the friction of coupling on an existing system: investigate Polylith seriously. The cost of adopting it incrementally is real but bounded; the cost of *not* is whatever you are paying right now in dangerous refactors.

---

## Pre-design questions

Before you draw a box or open a file:

1. **What behaviours does this system enable?** List the verbs.
2. **What commands will the API expose?** Each one a named intent, not a generic mutation.
3. **What policies govern those behaviours?** List the rules — each one nameable.
4. **What values, identities, states, and places are involved?** Be specific — don't let one word cover all four.
5. **What temporal access do users need?** Can they query the state of any identity at any moment in its history, not just `now`?
6. **What events do I need to record, and what versioning will those events need over decades?**
7. **What read models will I need now, and what shape might I need later?**
8. **What is reference data here, and what is transactional?** Do my reference tables have effective dates?
9. **Which reference data is policy parameter** — values that drive behaviour rather than label it? Are these passed in to the functions that use them, and is their change history recorded?
10. **What ports does the domain need?** List the interfaces (repositories, gateways, publishers, clocks) the domain must define so infrastructure can be plugged in later.
11. **What are the invariants?** What must always be true, and where will that rule live?
12. **Which clocks matter?** Where do you have to track both valid time and transaction time?
13. **Where can communication be asynchronous?** Which sync calls are genuinely required, and which are sync only out of habit?
14. **Where are the integration boundaries?** What needs an anti-corruption layer? What needs to be idempotent? What can fail, and how?
15. **What are the long-running processes?** Which workflows must survive restarts and partial failures?
16. **What is coupled to what — what would force what to change?** Walk the change-propagation graph: if I change this field, this rule, this schema, this contract — what else must move with it? Is that coupling necessary?
17. **What context am I assuming silently?** Time, currency, user, tenant, fee schedule, locale.

---

## When in doubt

- Ask coupling and cohesion first; ask DRY second.
- Coupling test: *if I change this, what else must change?*
- Cohesion test: *what forces of change is this module subject to?*
- Prefer one-way layered dependencies to a flat web of mutual references.
- Prefer dependencies pointing *inward* toward the application; the application never depends on an adapter.
- Prefer a domain interface to a direct dependency on infrastructure.
- Prefer state-at-any-moment to current-state-only.
- Prefer a message to a synchronous call.
- Prefer a command to a mutation.
- Prefer an event to a state update.
- Prefer a value to a reference.
- Prefer a function to a method.
- Prefer data to code.
- Prefer named rules to scattered conditionals.
- Prefer explicit context to implicit context.
- Prefer a translator at the boundary to leaked external concepts.
- Prefer fewer dependencies to more.
- Prefer two simple things to one easy thing.
