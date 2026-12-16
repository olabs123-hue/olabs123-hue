# Hi, I'm Olamide 👋

### Software Engineer | C++ & Distributed Systems

I'm a Computer Engineering undergraduate at the University of Lagos, building web applications, reliable APIs, database-backed services, and distributed systems.

I enjoy working across the stack—from browser interfaces and API design to transactional data integrity, message processing, and infrastructure reliability.

## 🛠️ Engineering stack

| Area | Technologies |
| --- | --- |
| Backend & systems | Python, FastAPI, C++17, REST APIs |
| Data | PostgreSQL, SQLite |
| Infrastructure | Docker, Apache Kafka, AWS, GitHub Actions |
| Practices | Automated testing, CI/CD, concurrency, authentication, fault tolerance |
| Frontend | React, TypeScript, JavaScript |

## 🎯 Featured systems portfolio — Bloomberg SWE internship

The three projects on my Bloomberg-focused CV lead this selection. The additional three showcase real-time delivery, networking, and financial-data query engineering.

| Project | Engineering focus |
| --- | --- |
| **[TradeLoop](https://github.com/olabs123-hue/TradeLoop)** | Simulated trading, C++ matching, Kafka/PostgreSQL settlement reconciliation and fault recovery; synthetic benchmarks only |
| **[Limit Order Book Simulator](https://github.com/olabs123-hue/Limit-Order-Book-Simulator)** | Standalone C++17 price-time matching, FIFO order lifecycle, checksummed committed-batch journal and replay |
| **[AtlasKV](https://github.com/olabs123-hue/AtlasKV-Transactional-Database)** | C++17 MVCC, optimistic transactions, secondary indexing and experimental WAL recovery |
| **[MarketStream](https://github.com/olabs123-hue/MarketStream)** | Simulated market-data terminal, stateful C++ book, sequence checks and bounded WebSocket fanout |
| **[Proxy](https://github.com/olabs123-hue/Proxy)** | C++17 epoll-based reverse proxy, balancing, health checks, caching and fault recovery |
| **[Chronos](https://github.com/olabs123-hue/Chronos)** | Historical as-of queries, revisions, point-in-time correctness and indexed financial-data access |

> These are educational engineering projects. Follow each repository's evidence and scope notes; matching-only or in-memory measurements are not production throughput.

## 💼 Professional experience

[View my professional experience and the limits of its public verification](PROFESSIONAL_EXPERIENCE_OVERVIEW.md) — Sharp Technologies and Chrisdeb responsibilities, with separately labeled independent engineering tests.

## 📊 Verified engineering results (independent projects)

**[Recruiter verification guide — CI runs, measurable outcomes, code and attribution boundaries](RECRUITER_ENGINEERING_EVIDENCE.md)**


**These are verifiable engineering metrics, but my public GitHub does not independently establish production impact at either employer.** The following results come from *independent portfolio implementations* and their GitHub Actions runs—not from Sharp Technologies' or Chrisdeb's production systems.

| Independent project | Measured or tested result | Verifiable evidence |
| --- | --- | --- |
| **[ClaimForge — PostgreSQL job scheduler](https://github.com/olabs123-hue/ClaimForge-Scheduler)** | **100/100 unique job acknowledgements**, **12 worker threads**, **0 duplicate claims** in a disposable PostgreSQL 16 CI test; **13 unit/API tests + 2 PostgreSQL integration tests** passed; **87.02% core/API test coverage** | [Successful CI run](https://github.com/olabs123-hue/ClaimForge-Scheduler/actions/runs/45397446865) · [Recorded metrics](https://github.com/olabs123-hue/ClaimForge-Scheduler/blob/main/VERIFIED_CI_METRICS.json) |
| **[SprintBoard — task dashboard rebuild](https://github.com/olabs123-hue/SprintBoard)** | **15 backend tests** and **4 Playwright browser tests** passed, covering authentication, task workflows, filtering and KPI updates; production build and lint checks passed | [Successful CI run](https://github.com/olabs123-hue/SprintBoard/actions/runs/45405389149) |
| **[LedgerFlow — fictional-money ledger](https://github.com/olabs123-hue/LedgerFlow.)** | In one runner-local **100-transfer** test with **4 workers**, measured **82.29 simulated transfers/s** and **68.17 ms p95**; **0 reconciliation errors**, **200 balanced journal entries**. This used an in-process FastAPI TestClient with PostgreSQL—not external network load or a sustained production workload. | [Successful CI run](https://github.com/olabs123-hue/LedgerFlow./actions/runs/45073286344) · [Benchmark scope/report](https://github.com/olabs123-hue/LedgerFlow./blob/main/PHASE3_REPORT.md) |

**Attribution and scope:** ClaimForge and SprintBoard are independent reimplementations related to technologies I have worked with. Their CI results **do not verify Sharp Technologies' or Chrisdeb's production user counts, endpoint counts, release history, performance, or my PR-review totals at those companies**. Employer-specific impact would require appropriately shareable records from those organizations. All throughput and reliability figures above refer only to the stated synthetic CI conditions.

## 🚀 Featured work

### [LedgerFlow — Full-Stack Financial Ledger](https://github.com/olabs123-hue/LedgerFlow.)
**React · FastAPI · PostgreSQL · Authentication · CI**

A fictional financial-ledger prototype investigating safe concurrent transfers, idempotency, double-entry journals, and browser session security.

- [Public React showcase](https://ledgerflow-showcase-olabs123.onrender.com) uses **browser-local demo data**, not a live transactional backend.
- A separate read-only API staging service exposes health/readiness endpoints.
- The interactive transfer experience is tested in isolated HTTPS CI; public transactions are **not enabled**.
- **Measured fictional-transfer benchmark:** [82.29 transfers/s with 4 workers](https://github.com/olabs123-hue/LedgerFlow./blob/main/PHASE3_REPORT.md), **68.17 ms p95** on 100 persisted transfers in a single runner-local FastAPI TestClient + PostgreSQL CI comparison; not public-service load testing.

### [InfraPulse — Full-Stack Infrastructure Monitoring](https://github.com/olabs123-hue/Infrapulse)
**React · TypeScript · FastAPI · SQLite · Docker**

A standalone observability lab with health samples, latency charts, token-protected metric ingestion, threshold-based incident detection, and a read-only dashboard. The [read-only dashboard is live on Render](https://infrapulse-readonly-olabs123.onrender.com); the frontend and Docker production builds passed during deployment. Public metric ingestion is disabled.

### [MarketStream — Real-Time Market Data Simulation](https://github.com/olabs123-hue/MarketStream)
**React · TypeScript · FastAPI · WebSockets · C++17**

A [live simulated trading terminal](https://marketstream-sim-olabs123.onrender.com) featuring fictional WebSocket prices, synthetic order-book depth, stateful C++17 order-book processing, sequence validation, normalized simulated sources, and bounded SQLite observation history. Backend/native tests and Docker builds run in CI.

- **Measured internal performance:** [138,388.83 in-process Python fanout enqueue calls/s](https://github.com/olabs123-hue/MarketStream/actions/runs/45190849808) at p95 **7.493 µs** (20 bounded subscriber queues; not network/WebSocket delivery latency).
- **Synthetic source-recovery test:** [200/200 successful simulated failover selections](https://github.com/olabs123-hue/MarketStream/actions/runs/45196355759), p95 **2.964 µs** for local synchronous selection (not external source recovery time).

### [SentinelAI — Explainable Security Monitoring](https://github.com/olabs123-hue/SentinelAI)
**Python · FastAPI · SQLite · Browser dashboard**

A defensive security monitoring MVP with event ingestion, rule-based incident detection, explainable summaries, and an incident triage dashboard. This is a local demo, not a production security platform or trained AI model.

### [Distributed Real-Time Event Processing](https://github.com/olabs123-hue/distributed-event-processing)
**C++17 · Kafka · PostgreSQL · Docker**

Message-driven event processing with Kafka consumers, idempotent persistence, observability, and failure-recovery testing. The repository distinguishes serialization benchmarks from end-to-end ingestion performance.

- **Measured batch scaling:** [5,000 synthetic events per configuration](https://github.com/olabs123-hue/distributed-event-processing/actions/runs/45601157117); **1,025 → 1,575 persisted events/s** from **1 to 3 active database-writing workers** (~**54% improvement**) in one GitHub Actions run (4 consumers configured, 3 partitions).
- **Measured event age at PostgreSQL insert (3 active writers):** **896 ms p50 / 1,438 ms p99**. Synthetic container benchmark; not client acknowledgment latency or production throughput.
- **Recovery evidence:** [10,000 unique IDs + 2,500 replayed IDs](https://github.com/olabs123-hue/distributed-event-processing/actions/runs/44302567380), with no missing or duplicate persisted rows after worker/database disruptions.

### [AtlasKV — Transactional Key-Value Store](https://github.com/olabs123-hue/AtlasKV-Transactional-Database)
**C++17 · MVCC · Transactions · Indexing**

An educational transactional storage engine with historical reads, optimistic validation, secondary indexing, and reproducible tests. Not a production distributed database.

### [Autonomous Network Reliability](https://github.com/olabs123-hue/autonomous-network-reliability)
**Python · FRRouting · Containerlab · Prometheus · Grafana**

A network reliability lab exploring dynamic routing, fault injection, observability, and automated recovery validation.

### [DSA Grind — Algorithm Practice](https://github.com/olabs123-hue/dsa-grind)
**Python · Data Structures · Algorithms**

- **27 publicly inspectable Python solution files** verified from the GitHub repository tree on 25 November 2026, covering hashing, arrays, two pointers, sliding windows, trees, graphs and dynamic programming.
- [Browse the solutions](https://github.com/olabs123-hue/dsa-grind/tree/main/python) · [Evidence and contest tracker](https://github.com/olabs123-hue/dsa-grind/blob/main/PROGRESS.md). Source-file count is **not** an accepted-online-judge submission count; no contest rating is claimed.

## 🔭 Current focus

- Building polished, accessible frontend experiences that connect to secure backend APIs
- Designing reliable data processing services and transactional systems
- Improving automated testing, observability, security, and deployment practices

## 📫 Connect

- [GitHub projects](https://github.com/olabs123-hue)

_I'm interested in software engineering internships and opportunities to collaborate on practical engineering projects._
