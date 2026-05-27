# Design Grounding — Card

> One-page reset before a design session. For the explanations behind each principle, see `design-grounding.md`.

---

## Core premise

You are modelling **behaviour**, not state.

A corporate registry is not a database of companies. It is the set of policies that govern how companies come into existence, file information, change form, and dissolve. State at any moment is a projection of accumulated behaviour. Your users are not asking for the contents of a table; they are asking for the temporal life of a company.

Ask first: *what does the business do?* Then: *what rules govern it?* Only then: *what values does it produce, and how do they accumulate?*

---

## State (Hickey)

*State* means **the value of an identity at a moment in time**. Four concepts that OO usually collapses:

- **Value**: a timeless fact (`{status: 'active', asOf: '2018-03-14'}`).
- **Identity**: a continuity over time (*Acme Ltd*, *the registered office of #42*).
- **State**: the value of an identity at a moment.
- **Place**: the mechanism that holds successive states (a row, an atom).

Identities have *a succession of states over time*. *Current* state is one cut. **The full series is what registry users actually need** — not just `now`.

---

## Coupling and cohesion

**Dependency is the key problem in software at all scales.**

Two complementary ideas, both expressed in terms of change:

- **Coupling** (between modules): *two modules are coupled if a change to one forces a change to the other.* Forced co-change.
- **Cohesion** (within a module): *a module is cohesive when it is subject to the same forces of change* — its contents all change for the same reasons.

Duals of the same idea. Low coupling = modules don't share fate when they shouldn't. High cohesion = a module's contents do share fate when they should.

**Layers are the basic tool**: cohesive groupings with directional, one-way dependencies between them. *Ports and adapters*, *Functional core, imperative shell*, and *Anti-corruption layer* are all instances of layering. So is Polylith's components → bases → projects structure.

**Two kinds of "business logic"**: *Domain logic* — rules about the world; pure; changes when the law/business changes (`calculateFee`, `checkInvariants`, projection folds, the company aggregate fold). *Application logic* — sequencing and orchestration; engages effects; changes when architecture/integrations change (`submitFiling`, workflow runner, retry/dispatch, HTTP handlers). They change for different reasons; they should not share a home. (Classic layered-architecture names: *domain model* and *service layer*.)

Every structural decision is made with coupling and cohesion as the primary concerns. Two diagnostics:
- *If I change this, what else must change?* (coupling)
- *What forces of change is this module subject to?* (cohesion)

Ask the change questions first; ask DRY second.

---

## The 23 principles

### Foundations

1. **Behaviour first, state second.** Verbs are the subject matter; nouns are downstream.
2. **Commands over CRUD.** Task-based endpoints preserve intent. The R is fine; the CUD is not.
3. **Make policies explicit, findable, named.** One named home per rule.
4. **Value, identity, state, place** (Hickey). Don't collapse them. Know which you mean at every line.
5. **Decomplect** (Hickey). Don't braid concerns. Complecting is coupling by another name.
6. **Names carry the design** (Tellman). If you can't name it cleanly, it's not yet decomposed.
7. **Make context explicit** (Tellman). Implicit context is invisible coupling.
8. **Simple ≠ easy** (Hickey). Simple = one strand. Easy = familiar. Choose simple.

### Modelling the world

9. **Events are the truth; state at any moment is a projection.** The full temporal series is the model.
10. **Time is data, two clocks.** Valid time + transaction time. Statutory questions are bitemporal.
11. **Schema evolution: events are forever, code is not.** Version events from day one; upcasters at read time.
12. **Read models are disposable; the log is sacred** (CQRS). Specialise without fear.
13. **Reference data is not transactional data.** Different lifecycles; both need effective dates.
14. **Policy parameters drive behaviour.** Effective-dated. Passed in, never global. Changes are events.
15. **Rules themselves are versioned and effective-dated.** Not just parameters — the *logic* changes too. Replay must work under historical rules.

### Architecture

16. **Ports and adapters** (Cockburn). **The significance: dependencies go *inward*.** Application depends only on ports (which it owns); adapters depend on ports; the application *never* depends on any adapter. Why this matters for coupling: forced co-change propagates *against* the dependency arrow, so you point arrows at *stable* things (domain rules) and away from *volatile* things (infrastructure). Adapter churn cannot reach the application. This is *Dependency Inversion* (Martin's SOLID 'D'). Ports are *purposeful conversations* — driving (actor → app) or driven (app → outside).
17. **Functional core, imperative shell** (Bernhardt). Decide purely; effect at the edge. The pure core is most of the application — and because it is pure, it is testable *without mocking*: values in, values out, no test doubles. The shell composes the core with in-memory adapters in tests. TDD at the speed of thought.
18. **Make invariants first-class.** One named home per rule; true at every moment.

### Boundaries

19. **Prefer messages over synchronous calls** (Hickey). Queues decouple time, space, availability.
20. **Idempotence at every boundary.** Every external call safe to retry.
21. **Errors are values, not control flow.** Enumerate failure; don't throw across modules.
22. **Anti-corruption layer at integration seams** (Evans). Translate at the edge.
23. **Model long-running work as data.** Workflows must survive restarts; sagas, not call stacks. Each instance pins its workflow version.

---

## Pre-design questions

1. What behaviours does this system enable? List the verbs.
2. What commands will the API expose? Each a named intent.
3. What policies govern those behaviours? Each one nameable.
4. What values, identities, states, and places are involved?
5. What temporal access do users need? Any moment, not just `now`.
6. What events to record, and what versioning over decades?
7. What read models, now and later?
8. What is reference data, what is transactional? Effective dates?
9. Which reference data is policy parameter? Passed in? Change history recorded?
10. What ports does the domain need?
11. What are the invariants? Where do they live?
12. Which clocks matter? Bitemporal?
13. Where can communication be asynchronous?
14. Where are the integration boundaries? ACL? Idempotence? Failure modes?
15. What are the long-running processes? Workflow survives restarts?
16. What is coupled to what — what would force what to change? Walk the change-propagation graph.
17. What context am I assuming silently?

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

---

For *why* each principle matters, the consequences, and the registry-specific elaborations, see `design-grounding.md`. For the architectural escape hatch when coupling is already hurting, see the Polylith section there.
