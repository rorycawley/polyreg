# Hosting Infrastructure for the Registry: On-Prem

> Companion to the other documents. What you actually need to run the Polylith corporate registry in production, on your own hardware (or your own private cloud).

This is an architectural overview, not a procurement list. It gives the *categories* of infrastructure you need, names the canonical options in each, flags trade-offs, and notes the questions you must answer before choosing.

The architecture from `design-grounding.md` and the implementation from `polylith-registry-iterations.md` is deliberately infrastructure-neutral — every adapter component is replaceable. The choices below are about how to *host* it, not about the system itself.

---

## What you have to run

Five Polylith projects (deployables), as built up through `polylith-registry-iterations.md`:

| Service | Shape | Scale characteristics |
|---|---|---|
| `registry-api-service` | HTTP API (sync, low-latency) | Horizontally scale on request rate |
| `filing-processor-service` | Async worker (subscribes to the bus) | Horizontally scale on event throughput |
| `email-notifications-service` | Async worker | Light; scale on email volume |
| `gazette-publisher-service` | Scheduled batch (SFTP push) | Single instance; runs at scheduled times |
| `bris-exporter-service` | Scheduled batch (BRIS protocol) | Single instance; runs at scheduled times |

Plus the stateful dependencies that all five share:

- Event store (Postgres)
- Message bus (Kafka or alternative)
- Snapshot store (same Postgres or separate)
- Object storage (if you handle document attachments)

Plus supporting services (auth, observability, secrets, mail relay), and external integrations the registry talks to (BRIS, payment processor, gazette SFTP partner). External integrations are not on-prem but need outbound network and probably IP allowlisting on the other side.

---

## The core platform: choose one

For a 5-service, mostly-stateless workload on-prem in 2026, three realistic options:

**1. Kubernetes (the default).** Distributions worth considering:

- **Red Hat OpenShift** — vendor-supported with strong RBAC and security defaults; common in EU government.
- **Rancher RKE2** — vendor-neutral with commercial support available; lighter than OpenShift.
- **Talos Linux** — minimal, immutable infrastructure; everything is API-driven; sharp learning curve but excellent operational story.
- **Plain `kubeadm`** — most control, least batteries-included.

For a long-lived statutory system, **OpenShift or RKE2** are the most defensible choices. Both give you operators (Postgres, Kafka, observability), HA control plane, a clear upgrade story, and a commercial support relationship you can lean on at 3 a.m.

**2. HashiCorp Nomad.** Simpler than Kubernetes, supports both containers and raw binaries. Smaller community, fewer operators, lower operational cost if your team is small. Worth considering if you don't need k8s's full ecosystem.

**3. Plain VMs with systemd.** For a 5-service system this is genuinely viable. Each service runs as a systemd unit on a fleet of VMs (or bare metal). Deployments are tarballs or RPMs. Database and broker live on their own dedicated VMs with traditional HA tooling. Lowest tech, fewest moving parts. Worth considering if your operations team is small *and* the deployment tempo is slow (which a corporate registry's tends to be).

> **If you have to ask which to pick, Kubernetes via OpenShift or RKE2 is the right default for a long-lived statutory system.** The operational learning curve is real but is paid off many times over the decades the system will run.

---

## The Clojure services

Each of the five services is a JVM application. A few production-shaped notes:

- **Containerisation**: build OCI images from your Polylith workspace, one per project. Use a small JRE base (e.g., `eclipse-temurin:21-jre-alpine` or a Distroless variant). Multi-stage build: tools.deps fetches dependencies, builds an uberjar; final image is the JRE plus the jar.
- **JVM sizing** (rough starting points; tune from real measurements):

  | Service | Heap | CPU | Replicas |
  |---|---|---|---|
  | API service | 1–2 GB | 1–2 cores | 2–4 |
  | Filing processor | 1–2 GB | 1–2 cores | 2–4 |
  | Email worker | 512 MB | 0.5–1 core | 1–2 |
  | Gazette / BRIS schedulers | 1 GB | 1 core | 1 each (HA not needed) |

- **JVM flags**: G1 (default in recent JDKs) is fine for the registry's load profile; reach for ZGC if you observe pause-driven SLO violations. Set `-XX:MaxRAMPercentage=75` so containers size correctly; modern JDKs have `-XX:+UseContainerSupport` on by default.
- **Health checks**: `/health` and `/ready` endpoints on every base. Implement once as a `health` component used by every base.
- **Startup time**: native compilation with GraalVM is an option to shorten cold-start, at the cost of build complexity and reflection caveats. Probably not worth it for a registry — instances live for days, not seconds.

---

## Postgres

The event store is **the most important piece of state in the system**. Treat it accordingly.

- **HA**: Postgres 16+ with streaming replication. On Kubernetes, **CloudNativePG (CNPG)** is the modern operator of choice; the **Zalando** operator is mature; **Patroni** is the classic option on VMs. Run primary + 2 replicas across at least 2 failure domains.
- **Disk**: SSD or NVMe; the event log is append-heavy and read-by-id-heavy. ext4 or xfs with crash-consistent fsync. Avoid network filesystems for the data directory.
- **Backups**: continuous WAL archiving plus periodic base backups. **pgBackRest** is the production-grade choice; **Barman** is the simpler alternative. Test restores periodically — *test the restore, not the backup*. An untested backup is a guess.
- **Sizing**: for a small national registry, the event log grows ~10–100 GB/year. After 20 years you're at 1–2 TB. Modest by modern standards. Provision generously and you will outlast the hardware.
- **Bitemporal queries**: index on `(stream_id, version)` for stream reads; consider partial indexes on `(stream_id, valid_time)` and `(stream_id, transaction_time)` for the as-of queries from iteration 14.

> One Postgres cluster can serve both the event store and the projection/snapshot stores. Separating them is unnecessary at small-to-medium scale and adds operational cost. Keep them in distinct schemas in the same cluster.

---

## Message bus

The event bus from iterations 9, 10, 15. Choose one:

- **Apache Kafka via Strimzi** (k8s operator). Highest throughput, strongest ecosystem, most operational complexity. Three brokers minimum for HA. Add Schema Registry if you want runtime validation of event payloads.
- **Redpanda**. Kafka-compatible, single binary, no ZooKeeper/KRaft management. Simpler ops; commercial support available; smaller community than Kafka.
- **RabbitMQ**. Different semantics (smart broker, dumb consumers) but easier to operate at low-to-mid scale. Less natural for event sourcing — Kafka's log-as-truth model fits the registry better.
- **NATS JetStream**. Lightweight, growing ecosystem. Consider if you want simpler operations than Kafka.

For a registry's throughput (modest by modern standards), any of these works technically. **Kafka or Redpanda** is the most defensible choice because the *log* semantics line up with principle #9 (events are the truth). Three brokers, replicated topics, retain everything for at least N days — long enough for any consumer to recover from any reasonable outage.

> The `message-bus` port from iteration 9 means switching brokers is a one-adapter change. The choice is reversible at the cost of a single component.

---

## Object storage (for documents)

If the registry handles document attachments (signed PDFs, scanned filings), you need blob storage:

- **MinIO** — S3-compatible, on-prem, k8s-native. The standard open-source choice.
- **Ceph RGW** — if you already run Ceph for block/file storage, RGW gives S3-compatible object storage in the same cluster.
- **NAS with a thin S3 gateway** — viable but rarely worth it over MinIO.

Documents are immutable once stored. Versioning is cheap; deletion is hard (statutory retention). Use object lock or WORM features for legal-hold scenarios.

---

## Observability

Three pillars, all with strong open-source options:

- **Metrics**: Prometheus + Grafana. Scrape JVM, application, database, and Kafka metrics. Long-term storage via **Thanos** or **VictoriaMetrics**.
- **Logs**: **Loki** (k8s-native, label-indexed) or the **Elastic** stack (heavyweight but rich). Centralised logging is non-negotiable for a statutory system.
- **Traces**: **Tempo** or **Jaeger**, fed by OpenTelemetry from each service. The `tracer` port from iteration 16 plugs directly in.

Instrumentation is via the OpenTelemetry Java agent (auto-instrumentation for HTTP, JDBC, Kafka) plus explicit spans where the domain wants them. **Don't** import OTel libraries from inside `filing` — they're injected through the `tracer` port, with an OTel adapter at the base. `poly check` enforces this.

---

## Secrets

- **HashiCorp Vault** — industry standard. Dynamic database credentials, transit encryption, audit logging. Heavier to operate; pays off at scale.
- **External Secrets Operator** + a backing store (Vault, AWS Secrets Manager, even sealed files for small scale).
- **Sealed Secrets** (Bitnami) — the simplest k8s-native option for encrypted secrets in git. Adequate for many deployments.

Whatever you choose, the rule is the same: secrets never live in container images or in repo plaintext. They're injected at deploy time.

---

## Identity and authentication

The `auth` port from iteration 16 needs a real adapter in production:

- **Keycloak** — the standard open-source identity provider. Supports OIDC, SAML, LDAP federation. Postgres-backed; run HA with at least 2 replicas behind a load balancer.
- **External / national IdP** — government registries often integrate with a national identity service (e.g., MyGovID in Ireland, or a sector-specific equivalent). The `auth` adapter wraps that.
- **Internal LDAP / AD** — for back-office users only; never for public-facing endpoints.

The `auth` port makes this swappable. You can start with internal Keycloak and integrate with the national IdP later by writing one adapter.

---

## Mail relay

The `email-sender` port (iteration 10) needs an SMTP backend:

- **Postfix** as an internal relay, talking to an upstream commercial mail gateway (SES, SendGrid, or a national-government-approved relay). Don't run an internet-facing mail server yourself — modern email deliverability is its own full-time job.
- **Mailpit** or **MailHog** for non-production environments — captures sent mail locally; integrates with your test harness.

---

## Networking

A few essentials for a statutory on-prem deployment:

- **Ingress**: NGINX, Traefik, or HAProxy. TLS terminated at the ingress with certificates from your internal CA (e.g., `step-ca`) or from a public CA where the endpoint is publicly reachable. Modern ciphers, HSTS, proper SNI.
- **Egress allowlists**: outbound to BRIS, the payment processor, the SFTP gazette partner, and the mail gateway, all via an outbound proxy with explicit allowlists. BRIS in particular likely requires connections from specific registered IPs.
- **Internal mesh** (optional): Linkerd or Istio for mTLS between services and richer observability. For five services it's overkill; reconsider at scale.
- **DNS**: internal DNS (CoreDNS in k8s) plus public DNS for external endpoints. Short TTLs during incidents.
- **Time sync**: **NTP or PTP on every host**, multiple stratum-1 sources, alert on clock drift. Bitemporal correctness (#10) depends on the system clock being right. This is non-negotiable for a registry.

---

## Backup, archival, and disaster recovery

The event log is the system. Lose it and you've lost the registry — that's a national-scale incident.

- **Postgres**: continuous WAL archiving (pgBackRest) to a separate site or storage system. Daily base backups; weekly full restore tests.
- **Event-stream archival**: in addition to Postgres, consider periodically exporting the event log to immutable object storage (MinIO bucket with object lock, or write-once tape). A second copy in a different format defends against a bug or operational mistake that replicates faithfully into your replicas.
- **DR site**: a warm-standby second site is the standard target. Recovery time objective (RTO) of 1–4 hours and recovery point objective (RPO) of minutes are typical for statutory systems; set yours.
- **Retention**: statutory retention is likely *forever* for filings and decades for supporting records. Plan storage growth and tiering — hot Postgres for recent, archival object storage for old. The bitemporal model (#10) means you can age out the snapshot store but never the event log.

---

## CI/CD

- **Source control**: git, hosted on-prem (Gitea, GitLab CE, Bitbucket Data Center).
- **CI**: GitLab CI, Jenkins, Drone, or Buildkite. Runs `poly check`, `poly test :changed-bricks`, builds OCI images, scans them.
- **Image registry**: **Harbor** is the standard on-prem registry; integrates with image scanning (Trivy or Clair).
- **CD**: **Argo CD** or **Flux** for GitOps deployment to k8s. Promote images through environments by changing manifests in git.

The Polylith side of this is iteration 18: `poly check` in CI, incremental tests, separate project builds. The orchestration side is generic.

---

## Sizing for a small-to-medium national registry

Rough starting point for a registry handling, say, 200k–500k companies and 500k–2M filings/year.

> **These are order-of-magnitude estimates.** Real sizing requires load testing with realistic data shapes. Treat the numbers below as a starting place to right-size against measurements, not as a final answer.

- **Compute**: a **6–10 node** k8s cluster (8 vCPU, 32 GB RAM each) carries everything comfortably with room to spare. Two physical sites for HA.
- **Postgres**: primary + 2 replicas, each 8 vCPU, 32 GB RAM, 1 TB SSD growing to 2 TB over the first decade.
- **Kafka**: 3 brokers, each 4 vCPU, 16 GB RAM, 500 GB SSD. Oversized for throughput, sized for HA.
- **MinIO** (if needed): 4 nodes, erasure-coded, each with 4 TB of disk to start. Scales as document volume grows.
- **Observability**: 2–3 dedicated nodes for Prometheus, Loki, Grafana, Tempo. Or run them in the application cluster with dedicated namespaces if budget is tight.
- **Total physical footprint**: a small rack or two, plus the second site. Honestly modest by modern standards.

For a larger registry (millions of companies, tens of millions of filings/year), multiply Postgres and Kafka horizontally; the application services already scale by replica count.

---

## Questions to answer before choosing

The above gives shape. The right specific choices depend on:

1. **What is your existing platform investment?** If you already run OpenShift, use it. If you have VMware/vSphere and a small ops team, plain VMs may beat k8s. Inheriting an existing platform is usually cheaper than introducing a new one.
2. **What are your compliance requirements?** Data residency (likely EU), certifications (ISO 27001, national-level equivalents), audit logging retention, encryption-at-rest mandates.
3. **What is your scale?** Filing volume, public register query rate, document storage growth. Numbers, not adjectives.
4. **What is your operational maturity?** Running Kafka and Postgres-on-k8s well requires real expertise. If the team is small, prefer fewer, simpler services and pay vendors for support.
5. **What is your DR target?** RTO and RPO drive how much you spend on the second site and on backup frequency.
6. **What external integrations bind you?** BRIS requires specific network connectivity; the gazette SFTP partner may dictate where you can be hosted; your payment processor may require certain regions or certifications.
7. **How long is "long-lived"?** A 5-year horizon and a 50-year horizon make different trade-offs reasonable. Registries trend toward the latter.

---

## What this buys you

The architecture from `design-grounding.md` plus the implementation from `polylith-registry-iterations.md` does not dictate a specific infrastructure. It is portable: every adapter component is replaceable.

- Start on bare-metal VMs and migrate to Kubernetes later: the domain code doesn't change.
- Change databases (or even move from Postgres to a distributed log): one adapter changes.
- Swap message brokers: one adapter changes.
- Migrate from one cloud region to another (or off-cloud entirely): operational work, but the domain doesn't move.

The Polylith projects map to deployable units. The deployable units run on whatever you have. The choice of "whatever you have" is real engineering — not a one-line answer — but the architecture absorbs the choice rather than dictating it.

That is the same property as the rest of the design: **optionality bought by clean seams.** The principles in `design-grounding.md` are about the domain code; the operational discipline in iteration 18 is about how that code is built and tested; this document is about where it runs. All three stay independent of each other. Each is replaceable without disturbing the others.

That is the value proposition of the whole approach. The hardware will outlive several iterations; the operating system will outlive several iterations of the hardware; the database will outlive several operating systems; and the domain, if you've kept it clean, will outlive all of them.
