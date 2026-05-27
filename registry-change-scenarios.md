# Two Real-World Changes: A Case Study in Compositional Change

> Companion to the rest of the series. Two realistic scenarios that show whether the architecture from `design-grounding.md` and the implementation from `polylith-registry-iterations.md` actually delivers on its promise of absorbing change.

---

## Why this matters

A common failure mode of long-lived systems is that each new requirement makes the system harder to understand. The first feature is clean. By the tenth, the seams are wrong. By the hundredth, everyone is afraid to touch anything.

The architecture we've built is designed against this failure mode. Each new requirement should be:

- **Locally absorbed** — touching one or two bricks, not many.
- **Compositionally added** — the new behaviour is a composition of existing pieces, not a rewrite.
- **Reversible** — the change can be backed out without disturbing what hasn't changed.

These properties are testable. The two scenarios below — a payment provider migration, and three simultaneous regulatory changes — are realistic registry-shaped demands. They let us measure whether the architecture delivers.

Both scenarios assume the system is the one built up through `polylith-registry-iterations.md` — eighteen iterations, ~33 components, five deployable services.

---

## Scenario 1: Migrate from Stripe to Razorpay

### The change requested

The registry has been operating with Stripe as its payment processor. The customer wants to migrate to Razorpay — perhaps because of changes in payment regulations, vendor pricing, or supported currencies. The migration must:

- Not lose any in-flight transactions.
- Not invalidate any historical receipts.
- Be reversible if Razorpay turns out to have surprises in production.
- Take effect for new charges from a chosen cutover date.

### What we add

One new component:

- `payment-gateway-razorpay` — adapter implementing the `payment-gateway` protocol against Razorpay's API.

Roughly the same shape as `payment-gateway-stripe` from iteration 11, but with Razorpay's specifics inside:

```clojure
;; components/payment-gateway-razorpay/src/registry/payment_gateway_razorpay/interface.clj
(ns registry.payment-gateway-razorpay.interface
  (:require [registry.payment-gateway.interface :refer [PaymentGateway]])
  (:import (com.razorpay RazorpayClient RazorpayException)))

(defrecord RazorpayGateway [client]
  PaymentGateway
  (charge [_ {:keys [amount currency idempotency-key reference]}]
    (try
      (let [order   (-> client .orders
                        (.create (json-object
                                  {:amount   (->paise amount)
                                   :currency (name currency)
                                   :receipt  reference
                                   :notes    {:idempotency-key idempotency-key
                                              :filing-reference reference}})))
            payment (capture-payment client order)]
        {:ok {:receipt-id (.get payment "id")
              :gateway    :razorpay}})
      (catch RazorpayException e
        {:error {:type   (razorpay-error-type e)
                 :detail (.getMessage e)}}))))

(defn create [api-key api-secret]
  (->RazorpayGateway (RazorpayClient. api-key api-secret)))
```

Razorpay differs from Stripe in real ways:

- Razorpay has separate *orders* and *payments*; you create an order, then capture a payment against it.
- Amounts are in paise (1/100 INR) rather than cents.
- Error codes, exception types, and webhook signatures are entirely different.
- Idempotency is supported but with different conventions.

**All of this lives inside `payment-gateway-razorpay`.** That is precisely what the anti-corruption layer (#22) is for. Razorpay's vocabulary, conventions, and quirks are contained to one component.

### What does NOT change

This is the long list:

- `payment-gateway` (the port) — unchanged. Same protocol.
- `payment-gateway-stripe` — unchanged. Stays in the codebase, retired but available for rollback or for legacy operations.
- `filing`, `company`, `director`, `company-invariants`, `filing-validation`, `fee-calculator`, `late-filing-penalty` — unchanged.
- `event-store`, `event-store-postgres`, `message-bus`, `message-bus-kafka`, `clock`, `projections`, `snapshots`, `event-upcasters`, `corrections`, `workflow` — unchanged.
- `gazette-sftp`, `bris-adapter`, `email-sender` — unchanged.
- `auth`, `tracer`, `metrics` — unchanged.
- All five bases — unchanged.
- Every event payload ever recorded — unchanged. (Old events carry `:gateway :stripe`; new ones carry `:gateway :razorpay`; both are valid and meaningful for the lifetime of the registry.)
- All projections — unchanged.

The Polylith dependency check passes the moment the new component compiles. No other brick needed touching.

### The deployment change

Switch the adapter at the project level. In `projects/registry-api-service/deps.edn` and `projects/filing-processor-service/deps.edn`:

```clojure
;; Before
{:deps {...
        poly/payment-gateway-stripe   {:local/root "../../components/payment-gateway-stripe"}
        com.stripe/stripe-java        {:mvn/version "..."}}}

;; After
{:deps {...
        poly/payment-gateway-razorpay {:local/root "../../components/payment-gateway-razorpay"}
        com.razorpay/razorpay-java    {:mvn/version "..."}}}
```

The wire-up code (where `payment-gateway-razorpay/create` is called and the resulting record goes into the deps map) changes by one line per deployable.

### What's actually hard

The architecture localises the *code* change to one component. The harder work is around it:

1. **Migration of in-flight transactions.** Charges already submitted to Stripe before the cutover must be reconcilable after. Solution: keep both adapters registered for a transition period; route by the gateway recorded on the original payment event. The architecture supports this cleanly because the gateway is recorded in the event itself.
2. **Webhook handling.** Stripe and Razorpay sign webhooks differently; the webhook receiver lives in the base, not the domain, so this is a base/adapter change.
3. **Refunds and disputes for historical Stripe transactions.** Stripe APIs must remain reachable for them indefinitely. The Stripe adapter doesn't go away just because new charges go elsewhere.
4. **Reconciliation and reporting.** Finance wants a single view across both processors during the transition. That's a reporting/projection concern.
5. **Operational learning.** New error codes, new outage modes, new support relationship. Real work, not architectural.

### Estimate

For a small team familiar with the codebase:

| Work | Time |
|---|---|
| New adapter, with tests against Razorpay sandbox | 3–5 days |
| Project deps changes and deployment | 0.5 days |
| Webhook handling in the base | 2–3 days |
| Migration plan + reconciliation logic for transition window | 3–5 days |
| Integration testing and parallel-running validation | 1–2 weeks |

**Total: roughly 3–4 weeks of engineering for one mid-level engineer**, dominated by integration testing and the migration plan. The *code change* is maybe a week of that. The rest is verifying that real money does what it should under realistic failure modes.

### The property demonstrated

The domain has no idea Stripe is leaving. The replaceable adapter is exactly what principle #22 (anti-corruption layer) buys. The architecture didn't make Razorpay easy — Razorpay is what Razorpay is — but it ensured that adopting Razorpay does not entangle with anything else in the system.

---

## Scenario 2: Three regulatory changes at once

The legislature passes amendments to the Companies Act. The customer (the national registry authority) needs three changes implemented:

- **2.1 — Pricing**: fees for some application types change; some are reduced, some are increased. Effective 1 March 2027.
- **2.2 — Director-residency rule**: all directors of newly-incorporated and newly-amended companies must have a registered residential address in-country. Effective 1 March 2027.
- **2.3 — Six-eyes rule**: every application must be examined by two different officers, with a third officer making the approval decision. The three must be distinct people. Effective 1 May 2027.

All three changes are time-bounded, must not apply retroactively, and must be auditable for decades.

---

### 2.1 — New pricing for some applications

**What we add**:

A new fee-schedule entry in the policy-parameter store, with `:effective-from #inst "2027-03-01"`, and a `:registry/fee-schedule-changed` event recording the change.

```clojure
(def fee-schedule-2027-03
  {:effective-from   #inst "2027-03-01"
   :effective-to     nil
   :statutory-source "Companies (Amendment) Act 2026 Schedule 4"
   :rates            {:incorporation        100M
                      :director-appointment  25M
                      :director-resignation  25M
                      :registered-office     15M   ;; reduced from 20M
                      :annual-return         50M
                      :dissolution           75M}})
```

**What does NOT change**: literally nothing else. `fee-calculator` already selects the right schedule by valid-time (iteration 4). Historical filings continue to be billed at the historical rates. New filings from 1 March 2027 use the new schedule. A 2025 filing reprocessed in 2030 still costs what it cost in 2025.

**What's actually hard**:

- Negotiating with finance about exactly which fees change, when, and how to communicate to users.
- Updating customer-facing UI copy and the public-register fee page.
- Press release. (Not your job, but part of rollout.)

**Estimate**: **half a day of engineering**, plus whatever the policy team needs.

**The property demonstrated**: policy parameters as effective-dated data (#14). No code changes for a fee change — ever.

---

### 2.2 — Director residency rule

The rule: from 1 March 2027, a director appointed to (or remaining on) a company must have a registered residential address in-country. The rule does not apply retroactively — directors appointed before 1 March 2027 are grandfathered.

**What we add**: a new effective-dated invariant. This is principle #15 (rules versioned) applied to an invariant — the *invariant itself* has a valid-time.

```clojure
;; components/company-invariants/src/registry/company_invariants/interface.clj
(def director-residency-rule-versions
  [{:version          :v2024
    :effective-from   #inst "2024-01-01"
    :effective-to     #inst "2027-02-28"
    :statutory-source "Companies Act 2014 (original)"
    :check            (constantly nil)}                 ;; no residency rule
   {:version          :v2027-03
    :effective-from   #inst "2027-03-01"
    :effective-to     nil
    :statutory-source "Companies (Amendment) Act 2026 s.21"
    :check            (fn [director registered-country]
                        (when-not (= (-> director :residence :country)
                                     registered-country)
                          {:violation        :director-not-resident
                           :director-id      (:id director)
                           :director-country (-> director :residence :country)
                           :required-country registered-country}))}])

(defn check-director-residency [director registered-country as-of-date]
  (let [{:keys [check version statutory-source]}
        (select-rules-for-date director-residency-rule-versions as-of-date)
        violation (check director registered-country)]
    (when violation
      (assoc violation :rule-version version :statutory-source statutory-source))))
```

The relevant `filing/commands` functions consult the invariant on appointment, change-of-address, and incorporation paths:

```clojure
(defn submit-appointment [{:keys [company company-invariants] :as deps} command]
  (let [company-state (company/snapshot deps (:company-id command))
        violation     (invariants/check-director-residency
                       (:new-director command)
                       (:registered-country company-state)
                       (:appointment-date command))]
    (if violation
      {:error {:type :invariant-violated :detail violation}}
      ;; ... proceed
      )))
```

**What does NOT change**:

- The pattern for checking invariants — established in iteration 7.
- The pattern for versioned rules — established in iteration 5.
- The pattern for recording rule versions in events — established.
- All other invariants — unchanged.
- All historical filings — they were correct under their effective rules and stay correct.

**What's actually hard**:

- **Defining "residency"**: PO boxes? Virtual offices? A grace period for relocating directors? The rule is sharp; the implementation needs clear policy. This is legal/policy work, not engineering.
- **Existing director compliance check**: do existing directors who are out-of-country need to be flagged for action before 1 March 2027? That's a one-off projection and a notification campaign — work, but contained.
- **Cross-jurisdictional cases**: a director genuinely resident in two countries.

**Estimate**: **2–3 days of engineering** for the rule and its tests. Plus whatever the policy team needs to nail down the edge cases.

**The property demonstrated**: rules are versioned and effective-dated (#15). A 2026 filing was processed under the 2026 rule (no residency requirement). A 2027 filing is processed under the 2027 rule (residency required). Both are queryable in their respective historical contexts.

---

### 2.3 — The six-eyes rule

The rule: from 1 May 2027, every application must go through:

1. First examiner reviews the application.
2. Second examiner (a different person) reviews independently.
3. Approver (a third, different person) decides whether to accept or reject.

The three people must be distinct. The audit trail must show who did each step and when.

This is a **workflow change** — exactly what iteration 13 (workflow as data, version-pinned) is for. The current `filing-v4` workflow is automated; we now introduce `filing-v5` which routes through the three review steps before completing.

**What we add**:

A new workflow definition, `filing-v5`, in the `workflow` component:

```clojure
;; components/workflow/src/registry/workflow/definitions.clj
(def workflow-definitions
  {"filing-v3" {...}    ;; pre-existing
   "filing-v4" {...}    ;; pre-existing — automated, no human review
   "filing-v5" {:steps          [:validate
                                 :first-examination      ;; NEW — awaits human action
                                 :second-examination     ;; NEW — awaits human action
                                 :approval-decision      ;; NEW — awaits human action
                                 :charge
                                 :process
                                 :gazette :bris :email :archive]
                :effective-from   #inst "2027-05-01"
                :statutory-source "Companies (Amendment) Act 2026 s.34"
                :compensations    {:charge :refund :gazette :gazette-redact}}})
```

Three new event types in the domain:

```clojure
:registry/filing-first-examined   {:examiner-id ... :outcome :pass|:fail :notes ...}
:registry/filing-second-examined  {:examiner-id ... :outcome :pass|:fail :notes ...}
:registry/filing-approval-decided {:approver-id ... :decision :approve|:reject :reasons ...}
```

A new invariant — the three reviewers must be three distinct people:

```clojure
(defn check-six-eyes-distinct
  "Returns nil if OK, or a violation if the proposed actor has already
   acted on this filing."
  [workflow-state command]
  (let [{:keys [first-examiner-id second-examiner-id]} workflow-state
        new-actor (case (:command-type command)
                    :second-examination (:examiner-id command)
                    :approval-decision  (:approver-id command))]
    (when (contains? #{first-examiner-id second-examiner-id} new-actor)
      {:violation        :six-eyes-not-distinct
       :actor-attempting new-actor
       :previous-actors  [first-examiner-id second-examiner-id]})))
```

Three new commands on `filing/interface`:

```clojure
(defn submit-first-examination  [deps cmd] ...)
(defn submit-second-examination [deps cmd] ...)
(defn submit-approval-decision  [deps cmd] ...)
```

Plus matching routes in `registry-api/router`, and integration with the `auth` port from iteration 16: only users with the *examiner* or *approver* role can call these commands. That's a permission check, not a domain invariant.

**What does NOT change**:

- The `workflow` component's mechanics — already supports versioned workflows pinned at start, from iteration 13.
- `filing` and `company` aggregate logic — the new commands are additive.
- All existing events and all already-completed filings — still under `filing-v4`, run to completion.
- All other workflows — unchanged.
- The shape of the audit trail — every transition was always an event with the actor recorded.
- Polylith's dependency check passes after the new content is added; no existing brick was modified.

**What's actually hard**:

- **Queue management UX**: examiners and approvers need a UI showing their work queue. That's a frontend project (probably a separate base + project for the back-office UI). Not in this document, but real work.
- **Role management in `auth`**: who can be an examiner? An approver? Who can assign? Adapter work in `auth`.
- **Assignment policies**: round-robin, load-balanced, specialised by filing type? Domain decision.
- **SLA tracking**: applications can't sit indefinitely. New metrics, possibly an escalation workflow.
- **Examiner unavailability**: reassignment, holiday cover. New commands (`reassign-examination`), new events.
- **In-flight filings on 1 May 2027**: started under `filing-v4`, they stay under `filing-v4`. New filings from 1 May start under `filing-v5`. This is exactly the version-pinning behaviour from iteration 13. **No mass migration is required.**

**Estimate**:

| Work | Time |
|---|---|
| Workflow definition, event types, commands, invariant | 3–5 days |
| Integration with `auth` for examiner/approver roles | 2 days |
| Reassignment and SLA support | 3–5 days |
| Examiner / approver back-office UI (separate project) | 2–4 weeks |

**Total backend engineering: roughly 2 weeks. UI: another 2–4 weeks.**

The UI is the dominant cost — and the architecture doesn't make UI easier. What it does is ensure the domain layer underneath the UI is stable and testable.

**The property demonstrated**: workflows are data (#23); workflow versions are effective-dated; the six-eyes rule is a new workflow version, not a rewrite. In-flight filings from before the cutover are unaffected because each instance pins to its start version.

---

## What the architecture did and didn't do for us

### What it did

1. **Localised every change.** No change touched more than three bricks. Most touched one or two.
2. **Preserved every historical event.** No data migration, no backfill, no rewriting of the event log. Old filings remain processed under their original rules and recorded in their original shapes.
3. **Made the policy changes effectively trivial.** Pricing change: half a day. Director-residency rule: 2–3 days. These are policy changes that in many systems would require coordinated multi-team work; here they are isolated edits to one effective-dated table or one invariant.
4. **Made the workflow change additive.** The six-eyes rule is `filing-v5` alongside `filing-v4`. Nothing previously processed is touched. Nothing currently in flight is migrated.
5. **Made the payment migration reversible.** Stripe and Razorpay coexist for as long as needed. Rolling back is changing one project's deps and redeploying.
6. **Kept the system simple.** After all three change scenarios, the component count went up by maybe two; the line count went up by hundreds, not tens of thousands. Every existing test still passes.

### What it did NOT do

The architecture is not magic. It does not eliminate:

- **Policy clarity work.** *"What counts as residency?"* is a question with no technical answer. Engineering can't skip the policy conversation.
- **UI/UX work.** Examiner queues, role management dashboards, customer-facing announcements — all real, none made easier by Polylith.
- **Integration testing.** Payment migrations need real testing against real sandbox APIs; legislative changes need realistic test data; the six-eyes flow needs end-to-end exercise.
- **Communication and rollout.** Customers, regulators, and internal users still need to be told what's changing and when.
- **Operational complexity during transitions.** During a payment migration, two adapters are active. During a workflow cutover, two workflow versions run in parallel. Operating that is genuinely more complex than operating one — though bounded and temporary.

### The net property

A system that is hard to change is a system that quietly accumulates pressure: every requested feature meets resistance, every estimate creeps, every requirement triggers political negotiation rather than engineering work.

A system that is *easy* to change is one where requirements are answered with *"yes, here's when"* rather than *"that would mean rewriting a lot"*. The architecture earns that property by enforcing the seams. The cost is the up-front discipline; the benefit compounds over the decades the registry will run.

The two scenarios above are the test. They are real-shaped demands — payment vendors change, legislative amendments happen, review processes evolve. Each one was contained. Each one preserved history. Each one left the system materially as simple as it was before.

**The architecture didn't make change cheap. It made change *bounded*.** The cost of any single change is the cost of the change itself — not the cost of working around years of accumulated entanglement. That bounded cost is what makes the system maintainable for the next twenty years.

That is what the architecture is for.
