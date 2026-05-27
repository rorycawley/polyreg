# A Corporate Registry in Polylith: Iterating by Composition

> A walk through building a corporate registry system in Clojure with Polylith, one small composition at a time. Each iteration adds one or two bricks. The system grows by combining existing pieces, not by rewriting them.

This document is the fourth in a series:

- `design-grounding-card.md` — the one-page card of principles
- `design-grounding.md` — the full grounding with explanations
- `polylith-registry-guide.md` — the Polylith architecture and patterns for this domain
- **`polylith-registry-iterations.md`** — *this document*: eighteen iterations applying it all

---

## A note on composition

The single recurring observation across the iterations below is that **almost no work happens at the system level**. New capabilities arrive by adding a small, focused brick and wiring it into a project. Existing bricks rarely change. New behaviour comes from *composing* what's already there, not from rewriting or extending it.

This is what Polylith's enforcement buys you. Components cannot reach into each other's internals, so adding one cannot quietly entangle with the others. The cost of the next feature stays roughly constant; it does not balloon as the system grows. **The system stays simple because the *combinations* grow, not the *parts*.**

Each brick has high *cohesion* (one set of forces of change shapes it) and low *coupling* to its neighbours (interactions only through declared interfaces). When a new force of change arrives — a new payment provider, a new fee schedule, a new workflow — it acts on the brick subject to that force, and on no other. The change is bounded because the seams are cohesive.

The eighteen iterations below cover the journey from an empty workspace to a registry that supports the full breadth of a real system: multiple filing types, bitemporal corrections, schema evolution, multi-consumer event-driven workflows, cross-cutting concerns, snapshots, and the operational discipline that holds it all together. By the end, the workspace has ~33 components and 5 deployable services. The largest single component is well under 500 lines. The most recently added feature touched two bricks and one base; nothing else changed.

This is *simple ≠ easy* (principle #8) over the long term. Each component is simple — one strand, one job. The system is simple — a clear graph of interface dependencies. The work goes into choosing the seams. The implementation, once the seams are right, is almost incidental.

The iterations are grouped into four phases:

- **Phase A — Domain bedrock** (1–7): the language of the business and the rules that govern it, with no infrastructure.
- **Phase B — Distributed shape** (8–11): persistence, asynchrony, integrations.
- **Phase C — Advanced patterns** (12–15): schema evolution, long-running workflows, bitemporal corrections, multi-deployable.
- **Phase D — Production reality** (16–18): cross-cutting concerns, performance, the development workflow.

---

## Phase A — Domain bedrock

### Iteration 1 — Bedrock: clock, event-store, filing

**Goal**: file a director resignation in a test, with no infrastructure at all.

**Bricks added**:
- `clock` — port for time, with an in-memory `fixed` implementation
- `event-store` — port for the event log, with an in-memory implementation
- `filing` — domain component: command functions that produce events

**Key code:**

```clojure
;; components/filing/src/registry/filing/commands.clj
(ns registry.filing.commands
  (:require [registry.event-store.interface :as event-store]
            [registry.clock.interface :as clock]))

(defn submit-resignation [{:keys [event-store clock]} command]
  (let [filing-id (random-uuid)
        event {:type             :registry/director-resignation-filed
               :filing-id        filing-id
               :company-id       (:company-id command)
               :director-id      (:director-id command)
               :valid-time       (:resignation-date command)
               :transaction-time (clock/now clock)
               :schema-version   1}]
    (event-store/append! event-store (str "filing-" filing-id) 0 [event])
    {:ok {:filing-id filing-id}}))
```

**Test:**

```clojure
(deftest submit-resignation-records-event
  (let [deps (test-deps)
        {:keys [ok]} (filing/submit-resignation deps
                       {:company-id       "ACME-LTD"
                        :director-id      "PERSON-7"
                        :resignation-date #inst "2026-05-01"})]
    (is (some? (:filing-id ok)))))
```

**Composition note**: three bricks, one behaviour. `filing` is composed of `event-store` + `clock`. Both are interfaces. The implementations are in-memory and live next to the interfaces. Nothing else exists yet.

**Principles exercised**: #1 behaviour-first, #2 commands, #9 events as truth, #10 bitemporal, #16 ports & adapters, #17 functional core.

**What's now possible**: the entire domain can be driven through tests. No HTTP, no Postgres, no Kafka.

---

### Iteration 2 — HTTP entry point

**Goal**: file a resignation over HTTP, still entirely in memory.

**Bricks added**:
- `registry-api` (base) — Reitit router exposing the command endpoint
- `registry-api-service` (project) — composes the base with the domain and in-memory adapters

**Key code:**

```clojure
;; bases/registry-api/src/registry/registry_api/core.clj
(ns registry.registry-api.core
  (:require [registry.filing.interface :as filing]
            [reitit.ring :as ring]))

(defn submit-resignation-handler [deps]
  (fn [{:keys [body-params]}]
    (let [{:keys [ok error]} (filing/submit-resignation deps body-params)]
      (if ok
        {:status 202 :body ok}
        {:status 400 :body error}))))

(defn router [deps]
  (ring/router
   [["/companies/:company-id/filings/resignations"
     {:post (submit-resignation-handler deps)}]]))
```

**Composition note**: the base does three things — parse the request, dispatch to `filing`, format the response. All registry logic still lives in `filing`. Swapping HTTP for AWS Lambda or gRPC would be a new base, not a change to the domain.

**Principles exercised**: #2 commands over CRUD (the URL shape encodes intent — `POST /resignations`, not `PUT /companies/...`).

**What's now possible**: `curl -X POST http://localhost:3000/companies/ACME-LTD/filings/resignations -d '{...}'`. Still no database.

---

### Iteration 3 — Reading: projections and "as-of" queries

**Goal**: query the current directors of a company; query them as they were on any historical date.

**Bricks added**:
- `projections` — read models computed by folding events

**Key code:**

```clojure
;; components/projections/src/registry/projections/interface.clj
(ns registry.projections.interface
  (:require [registry.event-store.interface :as es]))

(defn- fold-directors [events]
  (reduce
   (fn [directors {:keys [type director-id]}]
     (case type
       :registry/director-appointed          (conj directors director-id)
       :registry/director-resignation-filed  (disj directors director-id)
       directors))
   #{}
   events))

(defn current-directors [{:keys [event-store]} company-id]
  (->> (es/read-stream event-store (str "company-" company-id))
       (fold-directors)))

(defn directors-as-of [{:keys [event-store]} company-id valid-time]
  (->> (es/read-stream-as-of event-store
                              (str "company-" company-id)
                              valid-time
                              (java.time.Instant/now))
       (fold-directors)))
```

The base adds two endpoints:

```clojure
["/companies/:company-id/directors"                {:get current-handler}]
["/companies/:company-id/directors/as-of/:valid-time" {:get as-of-handler}]
```

**Composition note**: `projections` depends only on `event-store`. It is rebuildable, disposable, and pure. Adding a new projection ("filings due in 30 days", "BRIS export view") is one new function in this component, or one new component entirely.

**Principles exercised**: #9 state at any moment, #10 bitemporal, #12 CQRS read models.

**What's now possible**: `GET /companies/ACME-LTD/directors` and `GET /companies/ACME-LTD/directors/as-of/2018-01-01`. The full temporal series is exposed.

---

### Iteration 4 — Fees and policy parameters

**Goal**: calculate a fee for each filing, parameterized by an effective-dated schedule.

**Bricks added**:
- `fee-calculator` — pure component; takes a `fee-schedule` value and a filing, returns a fee
- `late-filing-penalty` — pure component; same shape

**Key code:**

```clojure
;; components/fee-calculator/src/registry/fee_calculator/interface.clj
(ns registry.fee-calculator.interface)

(defn- select-schedule-for-date [schedules as-of-date]
  (->> schedules
       (filter #(not (.isAfter (:effective-from %) as-of-date)))
       (filter #(or (nil? (:effective-to %))
                    (.isAfter (:effective-to %) as-of-date)))
       first))

(defn calculate-resignation-fee
  "Pure. fee-schedule is a value passed in by the caller.
   as-of-date is the date the fee applies to — typically the filing's
   valid-time (date of the event in the world)."
  [fee-schedule filing as-of-date]
  (let [applicable (select-schedule-for-date fee-schedule as-of-date)]
    (:resignation-fee applicable)))
```

The fee schedule is now an input to `filing/submit-resignation`. In tests:

```clojure
(def fee-schedule-2026
  [{:effective-from #inst "2026-01-01"
    :effective-to   #inst "2026-12-31"
    :resignation-fee 40M}])

(deftest fee-uses-schedule-for-date-of-resignation
  (let [deps   (test-deps :fee-schedule fee-schedule-2026)
        result (filing/submit-resignation deps
                {:company-id "ACME" :director-id "P7"
                 :resignation-date #inst "2026-05-01"})]
    (is (= 40M (-> result :ok :fee)))))
```

**Composition note**: `fee-calculator` is a one-function pure component. The schedule is passed in. The `filing` component now takes the calculator's interface as a dep and the schedule as data. Nothing in `event-store`, `clock`, or `projections` changed.

**Principles exercised**: #3 explicit policies, #7 make context explicit, #14 policy parameters.

---

### Iteration 5 — Rule versioning

**Goal**: validate a 2020 filing under 2020 rules even if today's rules are different.

**Bricks added**:
- `filing-validation` — validation rules with multiple effective-dated versions

**Key code:**

```clojure
;; components/filing-validation/src/registry/filing_validation/interface.clj
(ns registry.filing-validation.interface
  (:require [registry.filing-validation.v2020 :as v2020]
            [registry.filing-validation.v2024 :as v2024]))

(def rule-set-versions
  [{:version              :v2020
    :effective-from       #inst "2020-01-01"
    :effective-to         #inst "2023-12-31"
    :statutory-source     "Companies Act 2014 s.43 (original)"
    :validate-resignation v2020/validate-resignation}
   {:version              :v2024
    :effective-from       #inst "2024-01-01"
    :effective-to         nil
    :statutory-source     "Companies (Amendment) Act 2023 s.14"
    :validate-resignation v2024/validate-resignation}])

(defn- select-rules-for-date [rule-sets valid-time]
  (->> rule-sets
       (filter #(not (.isAfter (:effective-from %) valid-time)))
       (filter #(or (nil? (:effective-to %))
                    (.isAfter (:effective-to %) valid-time)))
       first))

(defn validate-resignation
  "valid-time is the date the event happened in the world (the resignation date),
   NOT the date the filing was submitted. Statutory questions use valid-time."
  [filing valid-time]
  (let [{:keys [validate-resignation version statutory-source]}
        (select-rules-for-date rule-set-versions valid-time)]
    (assoc (validate-resignation filing)
           :rule-version version
           :statutory-source statutory-source)))
```

The `filing` component records which rule version applied:

```clojure
{:type :registry/director-resignation-filed
 ...
 :rule-version     :v2020
 :statutory-source "Companies Act 2014 s.43 (original)"}
```

**Composition note**: v2020 and v2024 are sibling namespaces in one component. The interface picks the right one by valid-time (the date in the world, not the filing date). Nothing else in the system knows there is more than one version. Adding v2027 is one new namespace plus one entry in the table.

**Principles exercised**: #15 rules versioned, #11 schema evolution.

---

### Iteration 6 — Multiple filing types and the company aggregate

**Goal**: support more than just director resignations. Incorporations, appointments, changes of registered office, annual returns, dissolutions — each a named command, each producing the right event.

**Bricks added**:
- `company` — domain component for the company aggregate (a fold of events for a single company)
- `director` — domain component for the director aggregate
- New command functions on `filing/interface` for each filing type

**Key code:**

```clojure
;; components/filing/src/registry/filing/interface.clj
(ns registry.filing.interface
  (:require [registry.filing.commands :as cmd]))

(defn incorporate-company     [deps cmd] (cmd/incorporate-company deps cmd))
(defn submit-appointment      [deps cmd] (cmd/submit-appointment deps cmd))
(defn submit-resignation      [deps cmd] (cmd/submit-resignation deps cmd))
(defn submit-change-of-office [deps cmd] (cmd/submit-change-of-office deps cmd))
(defn submit-annual-return    [deps cmd] (cmd/submit-annual-return deps cmd))
(defn submit-dissolution      [deps cmd] (cmd/submit-dissolution deps cmd))
```

```clojure
;; components/company/src/registry/company/interface.clj
(ns registry.company.interface
  (:require [registry.event-store.interface :as es]))

(defn- fold-company [events]
  (reduce
   (fn [company event]
     (case (:type event)
       :registry/company-incorporated
       (merge company (select-keys event [:name :registered-office])
              {:status :active :incorporated-on (:valid-time event)})

       :registry/director-appointed
       (update company :directors (fnil conj #{}) (:director-id event))

       :registry/director-resignation-filed
       (update company :directors (fnil disj #{}) (:director-id event))

       :registry/registered-office-changed
       (assoc company :registered-office (:new-address event))

       :registry/company-dissolved
       (assoc company :status :dissolved :dissolved-on (:valid-time event))

       company))
   {}
   events))

(defn snapshot [{:keys [event-store]} company-id]
  (fold-company (es/read-stream event-store (str "company-" company-id))))

(defn snapshot-as-of [{:keys [event-store]} company-id valid-time]
  (fold-company
   (es/read-stream-as-of event-store
                          (str "company-" company-id)
                          valid-time
                          (java.time.Instant/now))))
```

**Composition note**: the new filing types are new functions in existing components. `company` is a pure fold of events; no new infrastructure. The bus, event-store, clock, projections — all unchanged. Each filing type appends a different event to the same stream and publishes to the same bus.

**Principles exercised**: #1 behaviour-first (each filing is a verb), #2 commands over CRUD, #4 value/identity/state/place (company is an identity; `snapshot` returns its state at a moment), #9 events are the truth.

**What's now possible**: a company's full life cycle — incorporate, appoint directors, change address, file annual returns, dissolve — expressible as a sequence of commands. Every state of the company at every moment is derivable from the event log.

---

### Iteration 7 — Invariants enforced via aggregates

**Goal**: enforce a structural rule like *"an active company must have at least one director"*. A resignation that would leave the company with zero directors must be rejected.

**Bricks added**:
- `company-invariants` — pure functions enforcing structural invariants
- Invariant checks plugged into `filing.commands/submit-resignation` and related commands

**Key code:**

```clojure
;; components/company-invariants/src/registry/company_invariants/interface.clj
(ns registry.company-invariants.interface)

(defn check-resignation-leaves-directors
  "Pure. Returns nil if OK, or a violation map if the resignation would leave
   the company without any directors."
  [company-state command]
  (let [remaining (disj (:directors company-state) (:director-id command))]
    (when (and (= :active (:status company-state))
               (empty? remaining))
      {:violation          :would-leave-no-directors
       :company-id         (:id company-state)
       :resigning-director (:director-id command)})))

(defn check-cannot-file-when-dissolved [company-state _command]
  (when (= :dissolved (:status company-state))
    {:violation :company-dissolved
     :dissolved-on (:dissolved-on company-state)}))
```

```clojure
;; components/filing/src/registry/filing/commands.clj
(defn submit-resignation
  [{:keys [event-store clock company company-invariants] :as deps} command]
  (let [company-state (company/snapshot deps (:company-id command))
        violation (or (invariants/check-cannot-file-when-dissolved company-state command)
                      (invariants/check-resignation-leaves-directors company-state command))]
    (if violation
      {:error {:type :invariant-violated :detail violation}}
      ;; ... proceed: validate, calculate fee, append event, publish
      )))
```

**Composition note**: `company-invariants` is pure — same inputs, same outputs, no I/O. It lives in its own component because invariants are invoked from multiple commands (resignation, mass-resignation, dissolution that hasn't appointed a liquidator). The invariant has *one named home*; the `filing` commands compose it.

**Principles exercised**: #16 make invariants first-class; #17 functional core (the invariant check is pure); #21 errors as values (the violation is returned data).

**What's now possible**: structural rules about the registry are testable in isolation. A property-based test can generate thousands of random filing sequences and assert that no path ever produces an active company with zero directors.

---

## Phase B — Distributed shape

### Iteration 8 — Real persistence: Postgres

**Goal**: stop losing the event log when the JVM restarts.

**Bricks added**:
- `event-store-postgres` — adapter implementing `EventStore` against Postgres
- A `migrations` directory under the adapter component for the schema

**Key code:**

```clojure
;; components/event-store-postgres/src/registry/event_store_postgres/interface.clj
(ns registry.event-store-postgres.interface
  (:require [registry.event-store.interface :refer [EventStore]]
            [next.jdbc :as jdbc]
            [next.jdbc.sql :as sql]))

(defrecord PostgresEventStore [datasource]
  EventStore
  (append! [_ stream-id expected-version events]
    (jdbc/with-transaction [tx datasource]
      ;; optimistic concurrency on (stream_id, version)
      ;; INSERT events with valid_time, transaction_time, schema_version
      ))
  (read-stream [_ stream-id] ...)
  (read-stream-as-of [_ stream-id valid-time transaction-time] ...)
  (subscribe! [_ stream-prefix handler] ...))

(defn create [datasource] (->PostgresEventStore datasource))
```

The project for the API service picks the Postgres adapter:

```clojure
;; projects/registry-api-service/deps.edn
{:deps {...
        poly/event-store-postgres         {:local/root "../../components/event-store-postgres"}
        com.github.seancorfield/next.jdbc {:mvn/version "..."}}}
```

**Composition note**: *zero* domain components changed. Every `filing`, `projections`, `fee-calculator`, `company-invariants` test still passes against the in-memory event store. The deployable service runs against Postgres. Same code, different composition at the project level.

**Principles exercised**: #16 ports and adapters — the textbook payoff.

---

### Iteration 9 — Async: messages and a worker

**Goal**: stop blocking the HTTP request on side-effects that should happen later (gazette, BRIS, email).

**Bricks added**:
- `message-bus` — port + in-memory adapter
- `message-bus-kafka` — Kafka adapter
- `filing-processor` (base) — async worker
- `filing-processor-service` (project) — second deployable

**Key code (`filing` now publishes):**

```clojure
(defn submit-resignation [{:keys [event-store bus] :as deps} command]
  ;; decide → write to event store
  (event-store/append! event-store stream-id 0 events)
  (bus/publish! bus :registry.filings events)
  {:ok {:filing-id filing-id}})
```

**Key code (worker subscribes):**

```clojure
;; bases/filing-processor/src/registry/filing_processor/core.clj
(defn start [{:keys [bus] :as deps}]
  (bus/subscribe! bus :registry.filings
    (fn [event]
      (case (:type event)
        :registry/director-resignation-filed
        (process-resignation deps event)
        ;; ...
        ))))
```

**Composition note**: the API and the worker share `filing`, `event-store`, `clock`, `projections`, `company`. They differ only in their base and chosen adapters. Two deployables, one domain.

**Principles exercised**: #19 messages over sync calls; #20 idempotence at the bus boundary; #21 errors as values (the worker handles failure as data).

---

### Iteration 10 — Email and the multi-consumer pattern

**Goal**: when a filing is accepted, send confirmation emails to the affected parties. These emails happen independently of, and asynchronously from, the gazette publication.

**Bricks added**:
- `email-sender` — port + SMTP adapter (with idempotency via stable `Message-Id`)
- `email-notifications` (base) + `email-notifications-service` (project) — subscriber

**Key code:**

```clojure
;; components/email-sender/src/registry/email_sender/interface.clj
(defprotocol EmailSender
  (send! [this {:keys [to from subject body message-id]}]
    "Idempotent by message-id. Returns {:ok ...} or {:error ...}"))
```

```clojure
;; bases/email-notifications/src/registry/email_notifications/core.clj
(defn start [{:keys [bus] :as deps}]
  (bus/subscribe! bus :registry.filings
    (fn [event]
      (case (:type event)
        :registry/director-resignation-filed
        (send-resignation-confirmations deps event)
        :registry/company-incorporated
        (send-incorporation-welcome deps event)
        ;; ...
        ))))
```

**Composition note**: this is the critical *multi-consumer* moment. The email worker subscribes to the *same* event stream as the (eventual) gazette publisher, BRIS exporter, audit-trail projector, and any future consumer. None of them know about the others. Adding an SMS notifier later means another base and another project — nothing in `filing`, `event-store`, or the existing workers changes.

This is the payoff of "events over state" (#9) at the system level: one event, many readers, each independently failing and retrying.

**Principles exercised**: #19 messages over sync calls; #20 idempotence (stable `Message-Id`); #22 anti-corruption layer (SMTP-specific concerns contained to one component).

**What's now possible**: independent failure handling per consumer. SMTP outage delays emails but does not block the gazette. A new consumer can be added without notifying anyone who owns the producer.

---

### Iteration 11 — Payments with anti-corruption

**Goal**: charge the filing fee through Stripe (or any payment processor) without Stripe's vocabulary entering the domain.

**Bricks added**:
- `payment-gateway` — port; protocol with `charge` returning a `Result`
- `payment-gateway-stripe` — adapter; translates Stripe's API to the domain

**Port:**

```clojure
(defprotocol PaymentGateway
  (charge [this {:keys [amount currency idempotency-key reference]}]
    "Returns {:ok {:receipt-id ...}}
          or {:error {:type :declined | :timeout | :gateway-error
                      :detail ...}}"))
```

**Adapter:**

```clojure
;; components/payment-gateway-stripe/...
(defrecord StripeGateway [stripe-client]
  PaymentGateway
  (charge [_ {:keys [amount currency idempotency-key reference]}]
    (try
      (let [resp (stripe-api/create-charge stripe-client
                  {:amount          (->cents amount)
                   :currency        (name currency)
                   :idempotency_key idempotency-key
                   :metadata        {:filing-reference reference}})]
        {:ok {:receipt-id (:id resp)}})
      (catch StripeException e
        {:error {:type   (stripe-error-type e)
                 :detail (.getMessage e)}}))))
```

**Composition note**: `filing` (and the worker) depends on `payment-gateway` — the port. Neither depends on `payment-gateway-stripe`. Stripe's idiosyncratic exception types, error codes, and idempotency mechanics all live in one component. Replacing Stripe with another provider is a one-component change.

**Principles exercised**: #20 idempotence, #21 errors as values, #22 anti-corruption layer.

---

## Phase C — Advanced patterns

### Iteration 12 — Schema evolution via upcasters

**Goal**: change the shape of a recorded event without forging history. V1 events stored a single `:director-name`; V2 wants `:first-name` and `:last-name` separately.

**Bricks added**:
- `event-upcasters` — pure functions that read an old event shape and return a new one in memory
- A small change in the `event-store` interface to apply upcasters on read

**Key code:**

```clojure
;; components/event-upcasters/src/registry/event_upcasters/interface.clj
(ns registry.event-upcasters.interface
  (:require [clojure.string :as str]))

(defmulti upcast (fn [event] [(:type event) (:schema-version event 1)]))

(defmethod upcast :default [event] event)

(defmethod upcast [:registry/director-appointed 1]
  [event]
  (let [[first-name last-name] (str/split (:director-name event) #" " 2)]
    (-> event
        (assoc :first-name first-name :last-name last-name)
        (dissoc :director-name)
        (assoc :schema-version 2))))

(defmethod upcast [:registry/director-appointed 2]
  [event]
  ;; V2 is the current canonical shape; identity upcast
  event)

(defn upcast-stream [events] (map upcast events))
```

The event-store consumers apply upcasting on read:

```clojure
(defn read-stream [event-store upcasters stream-id]
  (->> (es/read-stream event-store stream-id)
       (upcasters/upcast-stream)))
```

**Composition note**: V1 events are not migrated on disk. They are stored as written. The upcasting happens *in memory, on read*. The event from 2018 still contains its original V1 shape; consumers see V2 because the upcaster sits between the store and the consumer. Adding V3 is one new defmethod; existing code keeps working.

This is the operational consequence of "events are forever". Historical records are immutable; the code that reads them evolves.

**Principles exercised**: #11 schema evolution; #9 events are the truth (the truth is the V1 events on disk; V2 is derived).

**What's now possible**: backward-compatible schema changes without rewriting history. The same pattern extends to V3, V4, etc., over the lifetime of the registry.

---

### Iteration 13 — Workflow as data, with version pinning

**Goal**: the full multi-step filing process — validate → charge → process → publish to gazette → notify BRIS → email — must be a persisted, queryable, resumable thing.

**Bricks added**:
- `workflow` — defines and runs sagas; persists each instance's state including its `workflow-version-id`

**Key code:**

```clojure
;; components/workflow/src/registry/workflow/definitions.clj
(def workflow-definitions
  {"filing-v3" {:steps         [:validate :charge :process :gazette :bris :email]
                :compensations {:charge :refund :gazette :gazette-redact}}
   "filing-v4" {:steps         [:validate :charge :process :gazette :bris :email :archive]
                :compensations {:charge :refund :gazette :gazette-redact}}})
```

```clojure
;; components/workflow/src/registry/workflow/interface.clj
(defn start-filing-workflow [{:keys [event-store clock] :as deps} filing]
  (let [version-id "filing-v4"
        instance   {:id                  (random-uuid)
                    :type                :filing-workflow
                    :workflow-version-id version-id
                    :state               {:step :validate :filing filing}}
        event {:type                :registry/workflow-started
               :workflow-id         (:id instance)
               :workflow-version-id version-id
               :initial-state       (:state instance)
               :transaction-time    (clock/now clock)}]
    (event-store/append! event-store (str "workflow-" (:id instance)) 0 [event])
    instance))

(defn advance [{:keys [event-store clock] :as deps} instance step-result]
  (let [definition (get workflow-definitions (:workflow-version-id instance))
        next-state (transition definition instance step-result)
        event {:type                :registry/workflow-transitioned
               :workflow-id         (:id instance)
               :workflow-version-id (:workflow-version-id instance)
               :from-state          (:state instance)
               :to-state            next-state
               :transaction-time    (clock/now clock)}]
    (event-store/append! event-store
                          (str "workflow-" (:id instance))
                          (:version instance)
                          [event])
    (assoc instance :state next-state)))
```

A filing started under `filing-v3` runs `filing-v3` to completion, even if `filing-v4` is deployed mid-flight. New filings start under `filing-v4`. The `workflow-version-id` is part of every transition event, so replay produces identical paths.

**Composition note**: this is the same pattern as rule versioning (#15) extended to processes that span time. No new infrastructure, just one new component orchestrating the existing ones. The bricks that perform the actual work (`filing`, `payment-gateway`, `email-sender`, `gazette-sftp`, etc.) are unchanged. The workflow definitions are *data* — adding a new workflow or a new version is a data exercise.

**Principles exercised**: #23 long-running work as data, with the workflow-versioning subtlety; #15 rules versioned (workflows are rules that span time).

---

### Iteration 14 — Bitemporal corrections

**Goal**: a 2018 filing recorded the wrong resignation date. The registry knows about this in 2024. How do we fix history without forging the past?

The answer: **you don't change the past. You add a correction event.**

**Bricks added**:
- `corrections` — domain component handling the correction protocol
- A new event type `:registry/filing-corrected` carrying the original filing id and corrected fields
- Updates to projections so they understand correction events when folding

**Key code:**

```clojure
;; components/corrections/src/registry/corrections/interface.clj
(ns registry.corrections.interface
  (:require [registry.event-store.interface :as es]
            [registry.clock.interface :as clock]))

(defn submit-correction
  "Submit a correction to a previously filed event. The original remains.
   A correction event is appended with its own valid-time and transaction-time."
  [{:keys [event-store clock]} {:keys [original-event-id corrected-fields reason source]}]
  (let [event {:type              :registry/filing-corrected
               :id                (random-uuid)
               :original-event-id original-event-id
               :corrected-fields  corrected-fields
               :reason            reason
               :statutory-source  source
               :transaction-time  (clock/now clock)
               :schema-version    1}]
    (es/append! event-store (str "corrections-" original-event-id) nil [event])))
```

Projections must distinguish "what the registry believed at transaction-time T" from "what we believe today about valid-time V":

```clojure
(defn directors-as-of
  "If transaction-time is omitted, defaults to 'now' (today's belief).
   With an explicit transaction-time, you get the registry's view as of that moment."
  ([deps company-id valid-time]
   (directors-as-of deps company-id valid-time (java.time.Instant/now)))
  ([{:keys [event-store]} company-id valid-time transaction-time]
   (let [events (es/read-stream-as-of event-store
                                       (str "company-" company-id)
                                       valid-time
                                       transaction-time)
         corrections (es/read-stream-as-of event-store
                                            (str "corrections-prefix")
                                            valid-time
                                            transaction-time)]
     (-> events
         (apply-corrections corrections)
         (fold-directors)))))
```

**Composition note**: the original event is never altered. The correction is its own event with `:filing-corrected` type. Projections now answer two distinct questions:

- *"What did we believe in 2018 about 2018?"* — events known at transaction-time = 2018, no correction applied.
- *"What do we now believe about 2018?"* — events known at transaction-time = now, correction applied.

Both are first-class queries. The base can expose both: `GET /companies/X/directors/as-of/2018-01-01` (today's view) and `GET /companies/X/directors/as-of/2018-01-01?as-known-on=2018-06-01` (historical view).

**Principles exercised**: #9 events are the truth; #10 bitemporal (valid-time vs transaction-time for both original and correction); #2 commands over CRUD (a correction is its own named intent — `submit-correction` — not a `PUT`).

**What's now possible**: honest answers to historical questions. A regulator asking *"what did the register show on day X?"* gets a different answer from *"what does the register today show about day X?"* — and both answers are correct from their respective vantage points.

---

### Iteration 15 — Gazette and BRIS

**Goal**: publish daily gazette entries via SFTP; export filings to BRIS on schedule.

**Bricks added**:
- `gazette-sftp` — adapter; pushes gazette manifest files via SFTP with idempotency
- `bris-adapter` — adapter; translates filings to BRIS XML; exchanges over the BRIS protocol
- `gazette-publisher` (base) + `gazette-publisher-service` (project) — scheduled deployable
- `bris-exporter` (base) + `bris-exporter-service` (project) — scheduled deployable

**Composition note**: these two projects each pull in the *same* `event-store`, `event-store-postgres`, `projections`, `clock`, `event-upcasters`, and `corrections` components used by the API and the worker. They add their own adapter and their own base. The gazette publisher has no Kafka, no Stripe; the BRIS exporter has no SMTP. Each deployable has *only* the dependencies it needs, and the domain is unified across all deployables.

This is the multi-consumer pattern from iteration 10 applied at the deployable level. The BRIS exporter and the gazette publisher consume the same events; neither knows the other exists; both run on their own schedule with their own failure characteristics.

**Principles exercised**: #22 anti-corruption layer (each external system gets its own translator); the multi-deployable shape from #19.

---

## Phase D — Production reality

### Iteration 16 — Cross-cutting concerns as ports

**Goal**: add authentication, distributed tracing, and metrics. The temptation is to make these "framework" things and reach for ambient middleware everywhere. The discipline is: they are ports, just like everything else.

**Bricks added**:
- `auth` — port for *"is this caller authorised for this action on this resource?"*
- `tracer` — port for distributed tracing (start span, end span, record attribute)
- `metrics` — port for counters and histograms
- In-memory implementations for tests; OpenTelemetry / Prometheus adapters for production

**Key code:**

```clojure
;; components/auth/src/registry/auth/interface.clj
(defprotocol Auth
  (authorise [this user-id action resource]
    "Returns {:allow true} or {:deny reason}"))
```

Usage in the base:

```clojure
(defn submit-resignation-handler [{:keys [auth tracer] :as deps}]
  (fn [{:keys [user-id body-params]}]
    (tracer/with-span tracer "submit-resignation"
      (let [{:keys [allow deny]} (auth/authorise auth user-id
                                                  :submit-resignation
                                                  (:company-id body-params))]
        (if allow
          (filing/submit-resignation deps body-params)
          {:status 403 :body deny})))))
```

**Composition note**: cross-cutting concerns are not special. They are ports passed through the deps map. The domain code does not import a tracing library. The base does. Adding a new cross-cutting concern (an audit logger, a rate limiter, a feature flag service) is exactly the same pattern.

The temptation in many systems is to make tracing / metrics "ambient" — accessed via globals or thread locals. That makes code easier to write today and impossible to test honestly tomorrow. Polylith's enforcement is the friend here: if you tried to import an OpenTelemetry client from inside `filing`, `poly check` fails the build.

**Principles exercised**: #7 make context explicit — the most important application: *all* dependencies are explicit, no exceptions; #16 ports and adapters extended to cross-cutting concerns.

---

### Iteration 17 — Performance: snapshots and partial replays

**Goal**: when the event store grows to tens of millions of events, rebuilding read models from event zero takes hours. We need snapshots.

**Bricks added**:
- `snapshots` — port + Postgres adapter; stores a snapshot of a projection at a specific event-store offset
- Changes in `projections` to start from a snapshot when one exists

**Key code:**

```clojure
;; components/snapshots/src/registry/snapshots/interface.clj
(defprotocol Snapshots
  (latest-snapshot [this projection-id]
    "Returns {:state s, :up-to-offset n} or nil")
  (store! [this projection-id state offset]
    "Atomically persist the projection state at this offset"))
```

```clojure
;; components/projections/src/registry/projections/interface.clj
(defn current-directors [{:keys [event-store snapshots]} company-id]
  (let [projection-id (str "current-directors-" company-id)
        snapshot     (snapshots/latest-snapshot snapshots projection-id)
        start-state  (or (:state snapshot) #{})
        start-offset (or (:up-to-offset snapshot) 0)
        new-events   (es/read-stream-from event-store
                                           (str "company-" company-id)
                                           start-offset)]
    (reduce apply-event start-state new-events)))
```

A background process periodically snapshots projections at safe checkpoints. Replay then starts from the latest snapshot, not from event zero.

**Composition note**: the snapshot strategy is its own component. The projections component composes it. The event store is unchanged. Snapshots are *derived*: they can always be discarded and rebuilt from the event log. The log is sacred (#12); the snapshot is convenience.

**Principles exercised**: #12 read models are disposable; #9 events are the truth (the log is the source; snapshots are projections of projections).

**What's now possible**: rebuilds in minutes instead of hours. New projections still start from event zero (no snapshot yet), but mature projections benefit from incremental progress.

---

### Iteration 18 — Development workflow and CI

**Goal**: tie together the operational discipline that makes the architecture survive day-to-day work.

**Bricks added** (no new bricks; configuration and process):
- The `development/` project, which composes *all* bricks for REPL work
- `poly check` as a CI step (or pre-commit hook)
- `poly test :project` to test all bricks used by a specific deployable
- `poly diff` to see which bricks have changed since the last stable tag

**Key configuration (`workspace.edn`):**

```clojure
{:top-namespace "registry"
 :interface-ns  "interface"
 :default-profile-name "default"
 :compact-views #{}
 :vcs           {:name "git" :auto-add false}
 :tag-patterns  {:stable "stable-*" :release "v[0-9]*"}
 :projects {"development"                  {:alias "dev"}
            "registry-api-service"         {:alias "api"}
            "filing-processor-service"     {:alias "fp"}
            "email-notifications-service"  {:alias "em"}
            "gazette-publisher-service"    {:alias "gz"}
            "bris-exporter-service"        {:alias "br"}}}
```

**CI workflow (sketch):**

```yaml
# .github/workflows/check.yml
- name: Polylith dependency check
  run: clojure -M:poly check

- name: Run tests for changed bricks and their downstreams
  run: clojure -M:poly test :all-bricks  # or :changed-bricks on PRs

- name: Verify each project builds in isolation
  run: |
    for proj in api fp em gz br; do
      clojure -M:$proj -P  # download deps for the project
    done
```

**Composition note**: this is where the architecture pays off operationally. `poly test :changed-bricks` runs only the tests for the bricks that changed *and the bricks that depend on them*. Adding a new component does not slow the test suite; it adds work only when that component changes. The `development/` project lets you exercise the whole system in one REPL — load all components, build an in-memory `deps` map, start a system, drive commands interactively, see the full event log in real time.

**Principles exercised**: not a new principle, but the operational reality that makes the previous 22 principles maintainable. Without this discipline the architecture decays; with it, the architecture compounds.

**What's now possible**: a developer can edit a single component, run its tests in milliseconds, and have confidence that *only* affected downstreams need re-testing. The build refuses to merge code that violates the component boundaries. A new team member can `poly libs` and `poly info` to see the entire architecture in seconds.

---

## What the composition has bought us

After eighteen iterations:

- **~33 components**, each focused on one concern.
- **5 bases**, each a thin entry point.
- **5 projects**, each a minimal deployable.
- The largest single component is well under 500 lines.
- The most recently added feature (snapshots) touched one component and added one; nothing else changed.
- Tests run in milliseconds because the domain composes with in-memory adapters.
- Replacing Postgres with anything else is a single-component change.
- Replacing Stripe with anything else is a single-component change.
- Adding a new deployable means a new base and a new project; the domain is unchanged.
- Adding a new filing type is two-to-three lines in two components.
- Adding a new rule version is one entry in a table.
- Correcting historical data uses the same vocabulary as recording new data.

**The work was not building monolithic capabilities. The work was choosing the right seams.** Once the seams are right, capabilities are compositions of small things, and compositions are easy to reason about because each part does one thing.

This is what *simple ≠ easy* (#8) looks like over the long term:

- Each component is **simple** — one strand, one job.
- The system is **simple** — a small set of components composed through interfaces.
- The system is **easy to reason about** — the worst-case explanation of any behaviour is the sum of one component's logic and the interfaces it depends on. Nothing reaches sideways into anything else; the `poly` tool refuses to let it.

---

## Where the logic lives

The eighteen iterations also illustrate the categorical distinction between **domain logic** (rules about the world) and **application logic** (orchestration of the system). The two live in different places in the workspace.

**Domain logic** is pure. Same inputs, same outputs, no I/O. It answers questions *about the world*. It lives in these components:

- `fee-calculator`, `late-filing-penalty` — calculation of money owed under a given schedule
- `filing-validation` — applying versioned validation rules
- `company-invariants` — structural rules (≥1 director, distinct examiners, in-country residency)
- `company`, `director` — aggregate folds (events → state)
- `projections` — read-model folds (events → view)
- `event-upcasters` — V1 → V2 event-shape translation
- `corrections` — the decision part: how a correction relates to the original event
- `workflow` definitions — the data: steps, transitions, compensations

**Application logic** orchestrates. It engages with effects and sequences across components. It decides *what the system does in response* to events. It lives here:

- `filing` commands — *"validate, check invariants, calculate fee, append event, publish to the bus"*
- `workflow` runner — advancing instances, handling step results, retries, compensations
- Bases (`registry-api`, `filing-processor`, `email-notifications`, `gazette-publisher`, `bris-exporter`) — wiring HTTP / queue / scheduler to commands
- `snapshots` strategy — when to take a snapshot, when to rebuild from one

The ports (`event-store`, `message-bus`, `payment-gateway`, `email-sender`, `auth`, `tracer`, `metrics`) are the seams between the two — the contract through which application logic engages with the world.

**Why this split matters.** Domain logic changes when the law or business rule changes. Application logic changes when integrations, infrastructure, or operational requirements change. In a registry that runs for decades, you will see far more application-logic changes (new integrations, new workflows, new event consumers, new SLAs) than domain-logic changes (statutory amendments). Keeping them in separate components ensures that one kind of change does not drag the other along.

**Why this is testable.** The bulk of the test suite runs against domain components — pure functions, no fixtures, sub-millisecond per test. Application logic is tested against in-memory adapters of the ports. The whole system can be exercised end-to-end without ever touching real infrastructure.

**Mapping to classic layered architecture.** In the vocabulary of Fowler's *Patterns of Enterprise Application Architecture* and Evans's *Domain-Driven Design*, the registry's bricks correspond to the conventional layers:

| Classic layer | What it does | Where it lives here |
|---|---|---|
| Presentation / entry | Receive requests, render responses, schedule jobs | The bases: `registry-api`, `filing-processor`, `email-notifications`, `gazette-publisher`, `bris-exporter` |
| Service / application layer | Coordinate use cases — sequence steps, dispatch, retry | The `filing` commands; the `workflow` runner |
| Domain model / domain layer | Business rules, meanings, calculations, invariants | Pure components: `fee-calculator`, `filing-validation`, `company-invariants`, `company`, `director`, `projections`, `event-upcasters`, workflow *definitions* |
| Infrastructure layer | Persistence, messaging, external integrations | Port adapters: `event-store-postgres`, `message-bus-kafka`, `payment-gateway-stripe`, `gazette-sftp`, `bris-adapter`, `email-sender` SMTP adapter |

**A note on dependency direction.** In the *classic top-down layered architecture*, dependencies flow downward: presentation → service → domain → infrastructure. In this system — following hexagonal architecture (Cockburn) and clean architecture (Martin) — the dependencies *invert* at the domain / infrastructure boundary: the domain defines abstract **ports**, and infrastructure adapters depend on those ports rather than the domain depending on infrastructure. The result is the same service-layer / domain-model split, but with the domain insulated from any specific persistence or messaging technology. Polylith's `poly check` enforces this direction at build time.

---

## What still remains

A real registry will continue to grow. Areas not covered in these eighteen iterations but reachable by the same patterns:

- **Document handling.** PDF generation for filings; document signing; archival storage. Each is a port with one or more adapters.
- **Public register UI.** A second base (HTTP, server-rendered or API-only) sharing the same `projections` and `event-store-postgres`. No domain change.
- **Reference data ingestion.** ISO country codes, currency codes, NACE codes imported from external authorities. A scheduled base; a `reference-data` component; bitemporal storage.
- **Multi-region or multi-tenant.** Tenancy as explicit context (#7); region-specific adapters for the same ports.
- **Disaster recovery.** Event log replication; projection rebuild from backups.
- **Compliance reporting.** New projections; possibly new bases for scheduled reports.

Each of these arrives as a new component or a new port. Each is small. Each is tested in isolation. None of them change the existing domain.

The work is not finished after eighteen iterations. But the *shape* of the work — small bricks, clear ports, composed at the project level — does not change. That is the value of the architecture. The system is open to extension without being open to corruption.

Each new requirement reduces to the same question: *which component owns this, what port does it expose, and which project composes it in?* If the answer is clean, the change is small. If the answer is messy, the seams are wrong — and Polylith makes that visible before the code ships, not after the audit fails.

That is what the principles in `design-grounding.md` add up to in practice. Polylith just refuses to let you drift away from them.
