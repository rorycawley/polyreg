# Polylith for a Corporate Registry (in Clojure)

> A companion to `design-grounding.md` and `design-grounding-card.md`. How the Polylith architecture enforces the grounding principles for a corporate registry system, with concrete Clojure examples.

---

## Why Polylith for this domain?

A corporate registry is the kind of system that benefits most from tool-enforced decoupling:

- **Long-lived.** Decades, not years. Whatever architectural discipline you start with will erode unless the build enforces it.
- **Integration-heavy** (payments, BRIS, SFTP, email, banks). Each integration is a candidate for an isolated component with a single port to the domain.
- **Many deployables.** The public HTTP API, the async filing processor, the gazette publisher, the BRIS exporter, batch utilities, scheduled jobs. Polylith's project model composes these from shared bricks without code duplication or shared-library hell.
- **Rule-heavy.** Each policy (validation, fee calculation, late-filing penalty, beneficial-ownership thresholds) wants to live in a single, named, testable place. Components fit that shape exactly.

In the language of `design-grounding.md`, Polylith is what *ports and adapters* (#15) looks like when the discipline is mechanically enforced rather than left to discipline.

---

## Vocabulary

Three terms recur throughout this guide; they are the building blocks of every Polylith system:

- **Component** — a reusable brick with a declared public **interface** namespace and a private implementation. Components contain domain logic or infrastructure adapters.
- **Base** — an entry point: an HTTP API, a CLI, a scheduler, a worker. A base is where the system meets the outside world.
- **Project** — a deployable artifact. A project is just a `deps.edn` that picks which components and bases to compose into one runnable thing.

Components and bases together are called *bricks*. The `poly` tool enforces that bricks only talk to each other through declared interfaces — never by reaching into another brick's internals.

Together these form a natural layering. Bases (entry points) depend on components; domain components depend only on port interfaces; adapter components implement those ports. Projects compose bricks from across the layers into a deployable. Dependencies always flow one way — and `poly check` enforces it.

---

## Workspace layout

```
registry/
├── deps.edn                       # development project deps
├── workspace.edn                  # poly tool config
├── development/                   # all bricks composed for REPL work
│   └── src/...
├── bases/
│   ├── registry-api/              # HTTP API
│   ├── filing-processor/          # async workflow worker
│   ├── gazette-publisher/         # scheduled batch job
│   └── bris-exporter/             # BRIS scheduled exporter
├── components/
│   ├── company/                   # company aggregate
│   ├── filing/                    # filing aggregate
│   ├── director/                  # director aggregate
│   ├── filing-validation/         # validation rules (pure)
│   ├── fee-calculator/            # fee policy parameters + calc (pure)
│   ├── late-filing-penalty/       # late-filing penalty policy (pure)
│   ├── workflow/                  # long-running work as data (#22)
│   ├── projections/               # read models (CQRS) (#12)
│   ├── event-store/               # PORT + in-memory adapter
│   ├── event-store-postgres/      # ADAPTER
│   ├── message-bus/               # PORT + in-memory adapter
│   ├── message-bus-kafka/         # ADAPTER
│   ├── payment-gateway/           # PORT
│   ├── payment-gateway-stripe/    # ADAPTER
│   ├── gazette-sftp/              # ADAPTER (SFTP push)
│   ├── bris-adapter/              # ADAPTER (BRIS protocol)
│   ├── email-sender/              # PORT + SMTP adapter
│   └── clock/                     # PORT (time abstraction)
└── projects/
    ├── registry-api-service/
    ├── filing-processor-service/
    ├── gazette-publisher-service/
    └── bris-exporter-service/
```

Three things to notice:

1. **Domain components speak the language of the business** (`company`, `filing`, `director`, `late-filing-penalty`). They have *no* infrastructure dependencies. The `poly` tool refuses to build if they grow one.
2. **Infrastructure ports and adapters are paired.** The port (`event-store`, `message-bus`, `payment-gateway`) lives close to the domain; the concrete adapter (`event-store-postgres`, `message-bus-kafka`, `payment-gateway-stripe`) is a separate component that depends on the port.
3. **Each project is a minimal deployable.** The HTTP API project doesn't pull in the BRIS adapter. The gazette publisher doesn't need Stripe. Projects pick exactly the bricks they need.

---

## Component anatomy 1: `event-store` (a port)

The `event-store` component defines a **port** — in Cockburn's vocabulary, a *purposeful conversation* between the application and an event log. The conversation is named in domain terms (*"append these events to this stream"*, *"read this stream as of valid-time X and transaction-time Y"*) rather than typed in technology terms (*"call this database function with these parameters"*). The component declares the conversation in `interface.clj` and ships an in-memory implementation for tests; production adapters (like `event-store-postgres`) implement the same conversation against real technology.

```clojure
;; components/event-store/src/registry/event_store/interface.clj
(ns registry.event-store.interface)

(defprotocol EventStore
  "The sole interface between the domain and any event-persistence
   technology. (#9 Events are the truth; #15 Ports and adapters.)"

  (append! [this stream-id expected-version events]
    "Append events to a stream. Returns the new version, or
     {:error :concurrency-conflict :current-version n}.")

  (read-stream [this stream-id]
    "Read all events for an identity. Returns a sequence.")

  (read-stream-as-of [this stream-id valid-time transaction-time]
    "Bitemporal read (#10). Returns events known at transaction-time
     about facts effective at or before valid-time.")

  (subscribe! [this stream-prefix handler]
    "Subscribe to events whose stream-id starts with the prefix."))
```

```clojure
;; components/event-store/src/registry/event_store/in_memory.clj
(ns registry.event-store.in-memory
  (:require [registry.event-store.interface :refer [EventStore]]))

(defrecord InMemoryEventStore [streams subscribers]
  EventStore
  (append! [_ stream-id expected-version events]
    (let [current-version (count (get @streams stream-id []))]
      (if (and expected-version (not= expected-version current-version))
        {:error :concurrency-conflict :current-version current-version}
        (let [versioned (map-indexed
                         (fn [i e]
                           (assoc e :version (+ current-version i)
                                    :stream-id stream-id))
                         events)]
          (swap! streams update stream-id (fnil into []) versioned)
          (doseq [handler @subscribers, e versioned]
            (handler e))
          (+ current-version (count events))))))

  (read-stream [_ stream-id]
    (get @streams stream-id []))

  (read-stream-as-of [_ stream-id valid-time transaction-time]
    (->> (get @streams stream-id [])
         (filter #(not (.isAfter (:transaction-time %) transaction-time)))
         (filter #(not (.isAfter (:valid-time %) valid-time)))))

  (subscribe! [_ _stream-prefix handler]
    (swap! subscribers conj handler)))

(defn create []
  (->InMemoryEventStore (atom {}) (atom [])))
```

The Postgres adapter is a separate component:

```clojure
;; components/event-store-postgres/src/registry/event_store_postgres/interface.clj
(ns registry.event-store-postgres.interface
  (:require [registry.event-store.interface :refer [EventStore]]
            [next.jdbc :as jdbc]))

(defrecord PostgresEventStore [datasource]
  EventStore
  (append! [_ stream-id expected-version events]
    ;; INSERT INTO events (stream_id, version, type, payload,
    ;;                     valid_time, transaction_time) ...
    ;; with optimistic concurrency on (stream_id, version)
    )
  (read-stream [_ stream-id] ...)
  (read-stream-as-of [_ stream-id valid-time transaction-time] ...)
  (subscribe! [_ stream-prefix handler]
    ;; LISTEN/NOTIFY or a polling thread
    ))

(defn create [datasource]
  (->PostgresEventStore datasource))
```

Notice the dependencies. The domain only ever requires `registry.event-store.interface`. The Postgres adapter requires `registry.event-store.interface` AND `next.jdbc`. The `next.jdbc` dependency is contained to exactly one component. **If you change databases, you change one adapter, not the domain.**

---

## Component anatomy 2: `filing` (a domain component)

```clojure
;; components/filing/src/registry/filing/interface.clj
(ns registry.filing.interface
  (:require [registry.filing.commands :as commands]
            [registry.filing.queries :as queries]))

;; Commands (#2 Commands over CRUD)
(defn submit-resignation
  "Submit a director-resignation filing.
   Returns {:ok {:filing-id ..., :fee ...}}
        or {:error :invalid-filing, :details ...}."
  [deps command]
  (commands/submit-resignation deps command))

(defn submit-change-of-office
  [deps command]
  (commands/submit-change-of-office deps command))

(defn submit-appointment
  [deps command]
  (commands/submit-appointment deps command))

;; Queries
(defn filing-status [deps filing-id]
  (queries/filing-status deps filing-id))
```

```clojure
;; components/filing/src/registry/filing/commands.clj
(ns registry.filing.commands
  (:require [registry.event-store.interface :as event-store]
            [registry.message-bus.interface :as bus]
            [registry.filing-validation.interface :as validation]
            [registry.fee-calculator.interface :as fees]
            [registry.clock.interface :as clock]))

(defn- decide-resignation
  "Pure: takes deps that supply policy parameters + clock,
   and a command. Returns a Decision (events to append, messages
   to publish) or an Error.
   (#14 functional core: pure decision-making.)"
  [{:keys [fee-schedule clock]} command]
  (let [validation-result (validation/validate-resignation command)]
    (if (validation/valid? validation-result)
      (let [filing-id      (random-uuid)
            now            (clock/now clock)
            fee            (fees/calculate-resignation-fee
                            fee-schedule command now)
            event {:type            :registry/director-resignation-filed
                   :id              (random-uuid)
                   :filing-id       filing-id
                   :company-id      (:company-id command)
                   :director-id     (:director-id command)
                   :payload         command
                   :valid-time      (:resignation-date command)
                   :transaction-time now
                   :fee             fee
                   :schema-version  1}]
        {:decision/events       [event]
         :decision/publish-on   :registry.filings
         :decision/filing-id    filing-id
         :decision/fee          fee})
      {:error :invalid-filing :details validation-result})))

(defn submit-resignation
  "Shell: takes a decision and carries out the effects.
   (#14 imperative shell.)"
  [{:keys [event-store bus] :as deps} command]
  (let [outcome (decide-resignation deps command)]
    (if (:error outcome)
      outcome
      (let [{:decision/keys [events publish-on filing-id fee]} outcome
            stream-id (str "filing-" filing-id)]
        (event-store/append! event-store stream-id 0 events)
        (bus/publish! bus publish-on events)
        {:ok {:filing-id filing-id :fee fee}}))))
```

`filing` depends on five interfaces: `event-store`, `message-bus`, `filing-validation`, `fee-calculator`, `clock`. All of them are ports. **It depends on zero pieces of infrastructure.** If you `require` a Postgres adapter or a Kafka client from inside `filing`, the `poly check` step will fail the build.

Note also the separation: `decide-resignation` is a pure function (it does no I/O — it just reads the clock, applies validation, calculates a fee). `submit-resignation` is the shell — it takes the pure decision and persists / publishes. This is principle #16 (Functional core, imperative shell) in tangible form.

---

## Wiring up: the `registry-api` base

A base is the entry point. Here it's an HTTP API; in other projects it could be a CLI, a scheduler, a Kafka consumer.

```clojure
;; bases/registry-api/src/registry/registry_api/core.clj
(ns registry.registry-api.core
  (:require [registry.filing.interface :as filing]
            [registry.company.interface :as company]
            [reitit.ring :as ring]
            [muuntaja.core :as m]))

(defn submit-resignation-handler [deps]
  (fn [request]
    (let [command (-> request :parameters :body)
          result  (filing/submit-resignation deps command)]
      (if-let [ok (:ok result)]
        {:status 202 :body ok}
        {:status 400 :body (:error result)}))))

(defn company-as-of-handler [deps]
  ;; (#5 Q5 temporal access; #9 state at any moment)
  (fn [{:keys [path-params]}]
    (let [{:keys [company-id valid-time]} path-params
          snapshot (company/snapshot-as-of deps company-id valid-time)]
      {:status 200 :body snapshot})))

(defn router [deps]
  (ring/router
   [["/companies/:company-id"
     ;; Read: current state
     {:get (company-snapshot-handler deps)}]
    ["/companies/:company-id/as-of/:valid-time"
     ;; Read: state at any moment (the temporal series, exposed)
     {:get (company-as-of-handler deps)}]
    ["/companies/:company-id/filings"
     ;; Commands, not CRUD
     ["/resignations"      {:post (submit-resignation-handler deps)}]
     ["/changes-of-office" {:post (change-of-office-handler deps)}]
     ["/appointments"      {:post (appointment-handler deps)}]]]))
```

The base is thin: parse the request, build a command, call the domain through its interface, format the response. All the rules and decisions live in the domain components.

---

## Composing the deployable

```clojure
;; projects/registry-api-service/deps.edn
{:deps
 {;; Base
  poly/registry-api             {:local/root "../../bases/registry-api"}

  ;; Domain components (shared across all projects)
  poly/filing                   {:local/root "../../components/filing"}
  poly/company                  {:local/root "../../components/company"}
  poly/director                 {:local/root "../../components/director"}
  poly/filing-validation        {:local/root "../../components/filing-validation"}
  poly/fee-calculator           {:local/root "../../components/fee-calculator"}
  poly/late-filing-penalty      {:local/root "../../components/late-filing-penalty"}
  poly/projections              {:local/root "../../components/projections"}
  poly/workflow                 {:local/root "../../components/workflow"}

  ;; Port components (interfaces only — selected adapters below)
  poly/event-store              {:local/root "../../components/event-store"}
  poly/message-bus              {:local/root "../../components/message-bus"}
  poly/clock                    {:local/root "../../components/clock"}

  ;; Adapters chosen for THIS deployable
  poly/event-store-postgres     {:local/root "../../components/event-store-postgres"}
  poly/message-bus-kafka        {:local/root "../../components/message-bus-kafka"}

  ;; Libraries — only used by adapters
  com.github.seancorfield/next.jdbc {:mvn/version "..."}
  org.apache.kafka/kafka-clients    {:mvn/version "..."}
  metosin/reitit                    {:mvn/version "..."}}}
```

Now compare with `projects/gazette-publisher-service/deps.edn`:

```clojure
{:deps
 {poly/gazette-publisher        {:local/root "../../bases/gazette-publisher"}
  ;; Reads the event log to find filings to publish
  poly/event-store              {:local/root "../../components/event-store"}
  poly/event-store-postgres     {:local/root "../../components/event-store-postgres"}
  poly/clock                    {:local/root "../../components/clock"}
  ;; The thing this service does
  poly/gazette-sftp             {:local/root "../../components/gazette-sftp"}
  poly/projections              {:local/root "../../components/projections"}
  ;; No Kafka, no Stripe, no email — this deployable doesn't need them
  com.github.seancorfield/next.jdbc {:mvn/version "..."}
  com.jcraft/jsch                   {:mvn/version "..."}}}
```

The gazette publisher service is its own deployable, with its own dependencies, but it shares the *exact same* `event-store`, `clock`, and `projections` components with the HTTP API. No code duplication. No shared-library version skew. The compose-at-build-time model means each deployable is minimal but the domain is unified.

---

## TDD against the domain

This is the payoff. The domain has no Postgres, no Kafka, no SFTP, no Stripe. With in-memory adapters and a controllable clock, the entire filing flow tests in milliseconds:

```clojure
;; components/filing/test/registry/filing/commands_test.clj
(ns registry.filing.commands-test
  (:require [clojure.test :refer :all]
            [registry.event-store.in-memory :as event-store-mem]
            [registry.message-bus.in-memory :as bus-mem]
            [registry.clock.in-memory :as clock-mem]
            [registry.filing.interface :as filing]
            [registry.fee-calculator.fixtures :as fee-fixtures]))

(defn- test-deps [& {:as overrides}]
  (merge
   {:event-store  (event-store-mem/create)
    :bus          (bus-mem/create)
    :clock        (clock-mem/fixed #inst "2026-05-27")
    :fee-schedule fee-fixtures/schedule-2026}
   overrides))

(deftest valid-resignation-records-event-and-publishes
  (let [{:keys [event-store bus] :as deps} (test-deps)
        command {:company-id       "ACME-LTD"
                 :director-id      "PERSON-7"
                 :resignation-date #inst "2026-05-01"}
        result  (filing/submit-resignation deps command)]

    (let [filing-id (-> result :ok :filing-id)
          events    (event-store-mem/read-all event-store
                                              (str "filing-" filing-id))]
      (is (= 1 (count events)))
      (is (= :registry/director-resignation-filed (-> events first :type)))
      ;; Bitemporal (#10): valid-time from the world, transaction-time from clock
      (is (= #inst "2026-05-01" (-> events first :valid-time)))
      (is (= #inst "2026-05-27" (-> events first :transaction-time))))

    (is (= 1 (count (bus-mem/published-on bus :registry.filings))))))

(deftest fee-uses-schedule-as-of-resignation-date
  ;; (#14 Policy parameters: passed in, never global.
  ;;  Historical recomputation must be possible.)
  (let [deps   (test-deps :fee-schedule fee-fixtures/schedule-2020
                          :clock         (clock-mem/fixed #inst "2020-06-01"))
        result (filing/submit-resignation
                deps
                {:company-id "ACME-LTD"
                 :director-id "PERSON-7"
                 :resignation-date #inst "2020-05-01"})]
    (is (= 25M (-> result :ok :fee)))))

(deftest invalid-resignation-returns-error-not-throws
  ;; (#20 Errors are values, not control flow.)
  (let [deps    (test-deps)
        command {:company-id  "ACME-LTD"
                 :director-id nil}  ;; missing
        result  (filing/submit-resignation deps command)]
    (is (= :invalid-filing (:error result)))
    (is (contains? (:details result) :director-id))))

(deftest concurrency-conflict-is-a-value
  ;; (#20 Errors as values; #15 the port surfaces the conflict.)
  (let [{:keys [event-store] :as deps} (test-deps)
        cmd {:company-id "ACME-LTD" :director-id "PERSON-7"
             :resignation-date #inst "2026-05-01"}]
    (filing/submit-resignation deps cmd)
    ;; Inject a conflicting event behind the scenes
    (event-store-mem/inject-conflict! event-store "filing-...")
    (let [result (filing/submit-resignation deps cmd)]
      (is (= :concurrency-conflict (:error result))))))
```

A few things to notice:

- **No mocks, no stubs.** The in-memory adapters are real implementations of the same protocols. The domain behaves identically against in-memory or Postgres.
- **Time is controlled.** `clock-mem/fixed` is a deterministic clock. The test passes the same way at 3 a.m. on a CI server as at midday on your laptop.
- **Policy parameters are arguments.** Swapping `schedule-2026` for `schedule-2020` is a one-line change in the test, with no global state to reset.
- **Errors are returned, not thrown.** Tests assert on `(:error result)`, not `(thrown? ...)`.

The Polylith `development/` project composes *all* bricks so you can drive the whole system from one REPL. You can spin up a `(def system (start-with-in-memory-adapters))` and exercise commands interactively — no Docker, no migrations, no waiting.

---

## How each principle is enforced

| Principle | How Polylith enforces it |
|---|---|
| #1 Behaviour first | Commands are interface functions; events are records flowing through the store; tables follow |
| #2 Commands over CRUD | Bases expose `POST /resignations`, `POST /appointments` — each calling a named domain function |
| #3 Explicit policies | Each policy is its own component (`fee-calculator`, `late-filing-penalty`, `filing-validation`) |
| #4 Value/identity/state/place | Identities ↔ stream-ids; states ↔ folds of events to a moment; places ↔ adapters |
| #5 Decomplect | Tool-enforced: cross-brick access only via interface namespaces |
| #6 Names | Each component's name is its concept; each interface function is its contract |
| #7 Make context explicit | Deps map passed to every function; no global state, ever |
| #8 Simple ≠ easy | Componentisation is *not* easy. It is genuinely simpler over decades |
| #9 Events are the truth | The `event-store` port is the only way to persist; state is always a query over events |
| #10 Bitemporal | The protocol carries both clocks in `read-stream-as-of` |
| #11 Schema evolution | Events are versioned in payload; upcasters live in a `schema-evolution` component |
| #12 Read models / CQRS | `projections` component(s) — queries against the event store, rebuildable |
| #13 Reference data | `reference-data` component with effective-dated lookups |
| #14 Policy parameters | Pure components take parameter sets as arguments; changes to parameters are events |
| #15 Rules versioned | Rule logic encoded as data (decision tables, predicates) or kept as `RulesV1`, `RulesV2` namespaces; dispatch by effective date |
| #16 Ports and adapters | Port = interface namespace; adapter = separate component implementing the protocol |
| #17 Functional core, imperative shell | Domain components are pure; bases and adapter components carry the effects |
| #18 Invariants | One named component per invariant; smart constructors / aggregate boundaries inside |
| #19 Messages over sync | `message-bus` port; in-memory or Kafka adapter, swapped at project level |
| #20 Idempotence | Each adapter component owns its idempotency key strategy; receipts at the boundary |
| #21 Errors are values | Domain functions return `{:ok ...}` or `{:error ...}`; no exceptions cross components |
| #22 ACL | `bris-adapter`, `payment-gateway-stripe`, `gazette-sftp` translate at the boundary |
| #23 Long-running work | `workflow` component persists saga state including `workflow-version-id`; each transition is an event; in-flight instances pin to their start version |

---

## Things that are harder than they look

A few honest qualifications.

**Defining the right components is the hard work.** Polylith does not make this easier; it just makes the mistakes visible earlier. The first month of a Polylith project should be spent listing the *behaviours* (#1) and *commands* (#2) at a whiteboard before committing to component boundaries. Renaming or restructuring a component later is straightforward; it's the wrong split that hurts.

**Cross-cutting concerns.** Logging, tracing, authentication, observability — these want to be everywhere. Resist the urge to make them "shared globals". Instead, define small ports (`tracer/interface`, `auth/interface`) and pass them through the deps map like any other dependency. The discipline pays off later.

**Replays at scale.** When the event store grows past tens of millions of events, rebuilding read models becomes painful. Plan snapshots, partial replays, or projection checkpoints from the start. The `projections` component should know how to start from a snapshot, not always from event 0.

**Polylith only covers your Clojure code.** If the registry has a Java legacy system to integrate with, or a TypeScript front-end, the Polylith workspace contains only the Clojure side. Other parts live in their own repos and are accessed through their own adapter components (with anti-corruption layers — principle #21).

**The `poly` tool is friendly but new to most teams.** Plan for some onboarding time. Read the docs at <https://cljdoc.org/d/polylith/clj-poly>. Watch Joakim Tengstrand's *Around the Campfire with Polylith* talk. The mental model takes a week or two to settle.

---

## A suggested first month

A practical starting sequence:

1. **Day 1–2.** `poly create workspace name:registry top-ns:registry dialects:clj`. Get the empty workspace under git.
2. **Day 3–7.** Create the first three components: `clock`, `event-store` (with in-memory adapter only), `filing`. Write a failing test for `submit-resignation`. Make it pass. Notice: no database yet.
3. **Day 8–10.** Add `filing-validation`, `fee-calculator`, `message-bus` (in-memory only). Test more filings end to end in milliseconds.
4. **Day 11–15.** Add the first base: `registry-api`. Add the first project: `registry-api-service`. Run it locally with in-memory adapters. Submit a curl POST.
5. **Day 16–20.** Add `event-store-postgres` as a *second* adapter for `event-store`. Wire it into the project. The same tests still pass against the in-memory store at the component level.
6. **Day 21–30.** Add the first external integration: `payment-gateway` (port) and `payment-gateway-stripe` (adapter). Use the anti-corruption layer to keep Stripe vocabulary out of the domain.

After a month you have a runnable HTTP API with bitemporal events, payment integration, the discipline of pure decisions, and a test suite that runs in seconds. From there, the same pattern extends to BRIS, the gazette, email, BRIS exports, scheduled work, and beyond.

The principles in `design-grounding.md` apply to every step. Polylith just makes the build reject the temptation to cheat.
