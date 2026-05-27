# Tracing a Use Case: Filing a Director's Resignation

> Companion to the rest of the series. A concrete walk through the registry from the moment an HTTP request arrives until the use case is fully complete — every brick the request touches, every port and adapter it crosses, every event it produces, every consumer that responds.

This document grounds the rest of the series in a single concrete path. **The test version of this trace is identical except for which adapters are wired in.** That sentence is the architectural commitment the whole series exists to make true.

---

## The use case

> **As a company secretary, I want to file a director's resignation, so that the register reflects the company's current board within statutory deadlines.**

**Acceptance criterion** (one of several): *given a company with two or more active directors, when a resignation is submitted with a valid resignation date and a valid director id, then the filing is accepted, the fee is calculated and charged, the event is recorded, and confirmation messages are sent to the affected parties and to the gazette.*

The actor is the **company secretary** (or their software), communicating with the registry over HTTP.

---

## The bricks involved

For reference, organised by role in the trace:

- **Driving adapters** (where actors enter): `registry-api` HTTP base; `filing-processor`, `email-notifications`, `gazette-publisher`, `bris-exporter` bases for async consumers.
- **Driving ports** (use case boundaries): `filing/submit-resignation`, `workflow/advance`, queries against `projections`.
- **Interactors** (use case implementations): functions in `filing` and `workflow` components.
- **Entities** (domain logic, pure): `company`, `company-invariants`, `filing-validation`, `fee-calculator`, `projections`, `event-upcasters`.
- **Driven ports**: `event-store`, `message-bus`, `payment-gateway`, `email-sender`, `gazette-publisher`, `bris-exporter`, `auth`, `tracer`, `metrics`, `clock`.
- **Driven adapters** (production wiring): `event-store-postgres`, `message-bus-kafka`, `payment-gateway-stripe`, `email-sender-smtp`, `gazette-sftp`, `bris-adapter`, `auth-keycloak`, `tracer-otel`, `metrics-prometheus`.

---

## The shape of the flow

```
                  Client (company secretary's software)
                              │
                              ▼ HTTPS POST
                  ┌───────────────────────┐
                  │ Ingress (NGINX/Traefik)│
                  └───────────┬───────────┘
                              ▼
   ┌──────────────────────────────────────────────────────────┐
   │ registry-api-service (pod)                                │
   │                                                            │
   │   [DRIVING ADAPTER]  HTTP base (registry-api)              │
   │        │                                                   │
   │        ├──▶ auth port  ─────▶ auth-keycloak                │
   │        ├──▶ tracer port ────▶ tracer-otel                  │
   │        │                                                   │
   │        ▼                                                   │
   │   [INTERACTOR]  filing/submit-resignation                  │
   │        │                                                   │
   │        ├──▶ [ENTITY]  company.snapshot                     │
   │        │       └──▶ event-store port ─▶ Postgres adapter   │
   │        │                                                   │
   │        ├──▶ [ENTITY]  company-invariants  (pure)           │
   │        ├──▶ [ENTITY]  filing-validation   (pure)           │
   │        ├──▶ [ENTITY]  fee-calculator      (pure)           │
   │        ├──▶ clock port ─▶ system clock                     │
   │        │                                                   │
   │        ├──▶ event-store.append! ─▶ Postgres ◀── committed  │
   │        └──▶ bus.publish!         ─▶ Kafka    ◀── published │
   │                                                            │
   └────────────────────┬───────────────────────────────────────┘
                        ▼ HTTP 202 Accepted

           ┌────────────── Kafka topic: registry.filings ──────────────┐
           │                                                            │
           ▼                       ▼                       ▼            ▼
   filing-processor      email-notifications      gazette-publisher    bris-exporter
   (workflow runner)     (sends confirmations)    (scheduled batch)    (scheduled batch)
        │                       │                       │                  │
        ▼                       ▼                       ▼                  ▼
   payment-gateway         email-sender             gazette-sftp        bris-adapter
   ─▶ Stripe              ─▶ SMTP relay            ─▶ SFTP partner     ─▶ BRIS protocol
```

---

## Phase 1 — Synchronous request handling

The synchronous path runs in roughly 20–80 ms: parse the request, load state, decide, record the decision, publish for async work, respond.

### Step 1 — Request arrives at the ingress

A `POST /companies/ACME-LTD/filings/resignations` request hits the Kubernetes ingress controller (`NGINX`, `Traefik`, or whatever the platform provides). TLS is terminated; the request is forwarded to a `registry-api-service` pod.

Nothing in our codebase yet — this is infrastructure.

### Step 2 — The HTTP driving adapter receives the request

```clojure
;; bases/registry-api/src/registry/registry_api/core.clj
(defn submit-resignation-handler [{:keys [auth tracer filing] :as deps}]
  (fn [{:keys [user-id headers body-params]}]
    (tracer/with-span tracer "submit-resignation"
      ...)))
```

The base is a **driving adapter** (Cockburn) / **input boundary** (Martin). It does exactly three things:

1. Parse the HTTP request into a domain-shaped command.
2. Authorise the request through the `auth` port.
3. Invoke the `filing/submit-resignation` driving port — in our codebase, just a function on the `filing` component's `interface` namespace.

It does **not** validate the filing against domain rules, calculate fees, check invariants, or persist anything. All of that is inside the application, behind the port.

### Step 3 — Authorisation (driven port → adapter)

```clojure
(let [{:keys [allow deny]} (auth/authorise auth user-id
                                            :submit-resignation
                                            (:company-id body-params))]
  (if-not allow
    {:status 403 :body deny}
    ;; ... continues
    ))
```

`auth` is a driven port; `auth-keycloak` is the production adapter. In tests, an in-memory `auth` adapter returns `{:allow true}` for any user. The base doesn't know which is which.

### Step 4 — The interactor receives the command

```clojure
;; components/filing/src/registry/filing/commands.clj
(defn submit-resignation
  [{:keys [event-store clock bus company company-invariants
           filing-validation fee-calculator] :as deps}
   command]
  ...)
```

This is the **interactor** for the use case. Its function signature names every port and every domain component it depends on — through the `deps` map. Nothing is global; nothing is implicit.

Principle #7 (*make context explicit*) in concrete form: the interactor's needs are a parameter list.

### Step 5 — Load aggregate state (entity → port → adapter)

```clojure
(let [company-state (company/snapshot deps (:company-id command))]
  ...)
```

`company/snapshot` is a function in the `company` entity. It calls `event-store/read-stream` (a driven port) to fetch the company's event history, then folds those events into the company's current state.

The driven port goes through `event-store-postgres` to Postgres in production; through `event-store-in-memory` in tests. The interactor and the entity do not know which.

`company/snapshot` is pure: events in, state out. **Functional core**.

### Step 6 — Check invariants (entity, pure)

```clojure
(let [violation (or (invariants/check-cannot-file-when-dissolved
                     company-state command)
                    (invariants/check-resignation-leaves-directors
                     company-state command))]
  (when violation
    {:error {:type :invariant-violated :detail violation}}))
```

`company-invariants` is a pure entity. The checks are pure functions: state in, violation-or-nil out. No ports involved. No I/O. Hundreds of property-test cases run through here per second.

Principles #16 (*invariants first-class*) and #17 (*functional core*) in one step.

### Step 7 — Apply rule version, validate the filing (entity)

```clojure
(let [validation-result (filing-validation/validate-resignation
                         command
                         (:resignation-date command))]
  ...)
```

`filing-validation` picks the rule version for the resignation's *valid time* (the date the resignation happens in the world) and applies it. A 2018 resignation gets the 2018 rules; a 2027 resignation gets the 2027 rules. The interactor doesn't have to know which version applies — the entity figures it out.

Principle #15 (*rules versioned and effective-dated*).

### Step 8 — Calculate the fee (entity)

```clojure
(let [fee (fee-calculator/calculate-resignation-fee
           fee-schedule
           command
           (:resignation-date command))]
  ...)
```

Pure function. The schedule and the command go in; a fee value comes out. The schedule is passed in by the wiring; never read from a global.

Principle #14 (*policy parameters drive behaviour*).

### Step 9 — Compose events (the decision)

```clojure
(let [filing-id (random-uuid)
      events [{:type             :registry/director-resignation-filed
               :filing-id        filing-id
               :company-id       (:company-id command)
               :director-id      (:director-id command)
               :valid-time       (:resignation-date command)
               :transaction-time (clock/now clock)
               :rule-version     (:rule-version validation-result)
               :statutory-source (:statutory-source validation-result)
               :fee              fee
               :schema-version   1}]]
  ...)
```

The interactor composes the event(s) the decision produces. `clock/now` is a driven port call — even time is injected, never read from `System/currentTimeMillis`. In tests the clock returns a fixed instant.

At this point we have a fully formed **Decision** (a value describing what should happen). Nothing irreversible has happened yet.

### Step 10 — Persist the events

```clojure
(event-store/append! event-store
                      (str "filing-" filing-id)
                      0
                      events)
```

Driven port → `event-store-postgres` → Postgres. Append uses optimistic concurrency on `(stream-id, version)`; conflict comes back as a value, not an exception (principle #21).

**This is the first moment of irreversibility.** After this point the filing has happened.

### Step 11 — Publish to the bus

```clojure
(bus/publish! bus :registry.filings events)
```

The same events are published to Kafka. The adapter handles serialisation, partitioning, retries. The interactor does not care.

Principle #19 (*messages over synchronous calls*) in operation. Everything downstream — payment, gazette, BRIS, email — runs asynchronously off this publish.

### Step 12 — Respond to the client

```clojure
{:status 202
 :body   {:filing-id filing-id
          :status    :accepted
          :next-steps "/filings/{filing-id}/status"}}
```

`202 Accepted` with the filing id. **Total elapsed: 20–80 ms.**

The client has confirmation. The full use case is not complete — payment, gazette, BRIS, emails still pending — but the filing is durable (in Postgres) and queued (on Kafka). Nothing can be lost.

---

## Phase 2 — Asynchronous fan-out

The event published at step 11 is consumed independently by four downstream services. Each is a separate Polylith project. Each runs in its own pod. Each handles failure independently. None knows about the others.

### Step 13 — `filing-processor-service` consumes

```clojure
;; bases/filing-processor/src/registry/filing_processor/core.clj
(defn start [{:keys [bus workflow] :as deps}]
  (bus/subscribe! bus :registry.filings
    (fn [event]
      (case (:type event)
        :registry/director-resignation-filed
        (workflow/start-filing-workflow deps event)
        ...))))
```

The Kafka subscriber is the **driving adapter** for this service. It calls `workflow/start-filing-workflow` (an interactor), which begins a `filing-v5` workflow instance — the six-eyes review flow if that's the version effective at the time, or `filing-v4` automated flow otherwise (workflow-version-id pinned at start, principle #23).

### Step 14 — Charge the fee (driven port → ACL → Stripe)

```clojure
(let [{:keys [ok error]}
      (payment-gateway/charge payment-gateway
                               {:amount         (:fee event)
                                :currency       :eur
                                :idempotency-key (str "filing-" (:filing-id event))
                                :reference      (:filing-id event)})]
  ...)
```

`payment-gateway` is a driven port; `payment-gateway-stripe` is the **anti-corruption layer** for Stripe (principle #22). Stripe's vocabulary lives entirely inside this one component. The workflow gets back `{:ok ...}` or `{:error ...}` — domain results, not Stripe error codes.

Idempotency is enforced by the `idempotency-key` field — if the workflow retries due to a transient failure, Stripe sees the same key and does not double-charge (principle #20).

The successful charge becomes a `:registry/filing-charged` event, appended to the workflow's stream and published to the bus.

### Step 15 — `email-notifications-service` consumes (independent subscriber)

Running in a separate pod, the email service subscribes to the same `:registry.filings` topic. It sees the `:registry/director-resignation-filed` event from step 11 and sends confirmations:

```clojure
(email-sender/send! email
  {:to        (:secretary-email event)
   :subject   "Resignation filing received"
   :message-id (str "filing-receipt-" (:filing-id event))
   :body      ...})
```

`email-sender` is a driven port; the SMTP adapter implements it. The stable `message-id` ensures retries don't send duplicates.

This service runs independently of `filing-processor`. If SMTP is down for ten minutes, emails wait; meanwhile the workflow can continue charging payment and the gazette publisher can continue its work. **No service blocks another.** This is the multi-consumer payoff of an event bus.

### Step 16 — `gazette-publisher-service` runs on schedule

The gazette publisher runs daily (say at 14:00). When it runs, it queries all relevant events since the last successful run, composes the daily gazette manifest, and pushes via SFTP:

```clojure
(let [todays-filings (projections/filings-for-gazette-date deps today)
      manifest       (compose-gazette-manifest todays-filings)]
  (gazette-publisher/publish! gazette manifest))
```

`gazette-publisher` is the driven port; `gazette-sftp` is the adapter. The manifest carries stable IDs so the receiving system can detect duplicates if the push retries.

### Step 17 — `bris-exporter-service` runs on its schedule

Similarly, the BRIS exporter picks up filings that need exporting to BRIS, translates them through the BRIS anti-corruption layer (`bris-adapter`), and sends them via the BRIS protocol.

### Step 18 — Workflow advances to `archive`

Back in `filing-processor-service`, after payment succeeds the workflow advances through its remaining steps: `process` → `gazette` (await ack) → `bris` (await ack) → `email` (await ack) → `archive`. Each transition is an event in the workflow's own stream. The workflow's `workflow-version-id` is pinned at start, so a filing started under `filing-v4` runs to completion under `filing-v4` even if `filing-v5` is deployed in the middle of its execution.

---

## Phase 3 — The use case is complete

The use case is *complete* when the workflow reaches `archive`, the company secretary has received their confirmation email, the company's director list (a projection) reflects the resignation, the gazette has published the entry, and BRIS has been notified.

**Total elapsed**: minutes in the happy case (most of it waiting for the scheduled gazette and BRIS runs); can be days when an external system is degraded. But the user got their confirming response in tens of milliseconds at step 12. Everything else happens reliably behind the scenes — every step is durable in Postgres, every message queued in Kafka, no event lost.

---

## What this trace shows

Several architectural commitments become concrete when laid out as a single path.

**The application has no I/O of its own** (#16, #17). Every step that touched the outside world went through a driven port. Even time went through a port (`clock`). The interactor and the entities are pure or near-pure throughout.

**Dependency direction is fixed and inward** (#16). At no point did the interactor or any entity `import postgres` or `import stripe`. Every adapter sits at the edge; the application code in the middle is unaware of which adapter is which.

**Coupling is contained**. Replace `payment-gateway-stripe` with `payment-gateway-razorpay`: only one component changes. Replace `event-store-postgres` with `event-store-mysql`: only one component changes. Replace the HTTP base with a CLI base: the interactor doesn't change. The trace is the same shape.

**Events are the truth** (#9). At step 10, the filing became durable as soon as the event was appended. Everything else — payment, gazette, BRIS, email, projections — is derived from that event. If any consumer is down or slow, it catches up later; no event is lost.

**Multi-consumer fan-out** (#19, #12). One event published in step 11 is consumed by four independent services. None of them know about the others. Adding a fifth consumer (an SMS notifier, a fraud-detection feed, an internal dashboard) is a new base and a new project — no change to the producer.

**Bitemporal correctness** (#10). The event at step 9 carries both `:valid-time` (when the resignation happened) and `:transaction-time` (when the system learned). Future queries can ask either *"what did the registry believe about 2018 in 2018?"* or *"what does the registry now believe about 2018?"*.

---

## The test version of this trace

In a unit test, the same interactor (`filing/submit-resignation`) is called with the same command. The `deps` map contains in-memory adapters:

```clojure
(deftest submit-resignation-records-event
  (let [event-store (in-memory-event-store)
        bus         (in-memory-bus)
        clock       (fixed-clock #inst "2026-05-27T14:00:00Z")
        auth        (always-allow-auth)
        deps        {:event-store event-store
                     :bus         bus
                     :clock       clock
                     :auth        auth
                     :company company company-invariants company-invariants
                     :filing-validation filing-validation
                     :fee-calculator    fee-calculator
                     :fee-schedule      fee-schedule-2026}
        result      (filing/submit-resignation deps
                      {:company-id       "ACME-LTD"
                       :director-id      "PERSON-7"
                       :resignation-date #inst "2026-05-01"})]
    (is (= :accepted (-> result :ok :status)))
    (is (= 1 (count (es/read-stream event-store
                                     (str "filing-" (-> result :ok :filing-id))))))))
```

The interactor doesn't know. The entities don't know. The test sits exactly where the HTTP base sits — **just another adapter**.

The whole trace from step 4 through step 11 runs in microseconds, with no mocks, no Docker, no real infrastructure. The pure parts (steps 5, 6, 7, 8, 9) are exercised at the speed of arithmetic. The adapter parts (steps 10, 11) hit a `HashMap` and an atom.

The acceptance-test version of the same scenario goes one step further: it drives the test as if it were the HTTP base, asserting the use case's behaviour rather than implementation details:

```clojure
(testing "Resignation is accepted when the company has multiple directors"
  (given (a-company-with-directors ["P1" "P2" "P3"]))
  (when (a-resignation-is-submitted "P2" #inst "2026-05-01"))
  (then (the-filing-is-accepted))
  (then (the-event-store-contains-a :registry/director-resignation-filed))
  (then (the-bus-received-a :registry/director-resignation-filed)))
```

Same interactor. Same entities. Same ports. Different driving adapter. Identical use case.

---

## In one sentence

> *Phase 1 is the synchronous use case execution behind the application's port. Phase 2 is the application's effects propagating through its driven ports to the outside world. The test is just another phase-1 — exercised by a different driving adapter, against the same ports.*

That is the architecture, made concrete. Everything else in the series — coupling, cohesion, layering, ports and adapters, the dependency direction, the functional core, the anti-corruption layer, event sourcing, bitemporal time, workflow versioning, Polylith enforcement — is in service of this single trace being possible, fast, testable, and stable across decades of change.
