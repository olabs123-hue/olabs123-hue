# Recruiter evidence — backend delivery, reliability and collaboration

**Purpose.** This page makes the publicly reproducible engineering work behind my software-engineering portfolio easy to inspect. It separates independently tested portfolio implementations from my reported employment experience.

> **Attribution boundary:** These CI results belong to independent public projects. They **do not independently verify** the production endpoints, users, deployments, incidents, PR reviews or business impact of my work at **Sharp Technologies** or **Chrisdeb**. The original employer code and records have not been published here. Please do not interpret the figures below as employer production metrics.

## 1. Concurrent job scheduling — independent ClaimForge implementation

| Verified result | Reproducible source |
| --- | --- |
| 12 worker threads successfully acknowledged 100 distinct jobs; **0 duplicate claims** | [GitHub Actions run — passing PostgreSQL 16 tests](https://github.com/olabs123-hue/ClaimForge-Scheduler/actions/runs/45397446865) |
| 20 concurrent submissions with one idempotency key created **one unique job** | [Recorded machine-readable verification](https://github.com/olabs123-hue/ClaimForge-Scheduler/blob/main/VERIFIED_CI_METRICS.json) |
| 13 unit/API tests plus 2 PostgreSQL integration tests passed; **87.02% core/API coverage** | [Recorded CI metrics](https://github.com/olabs123-hue/ClaimForge-Scheduler/blob/main/VERIFIED_CI_METRICS.json) |

**How to inspect:** Read the [ClaimForge README](https://github.com/olabs123-hue/ClaimForge-Scheduler), run the documented tests against a disposable PostgreSQL 16 instance, or inspect the linked CI output. The job count represents database acknowledgements in a short synthetic test—not production throughput or exactly-once external side effects.

**Related engineering topics:** FastAPI, PostgreSQL `SKIP LOCKED`, leases, stale-token fencing, idempotency, retries and concurrency testing.

## 2. Frontend/backend integration — independent SprintBoard implementation

| Verified result | Reproducible source |
| --- | --- |
| **15 passing backend tests** for JWT-protected task workflows, ownership checks, CRUD, search and metrics | [GitHub Actions run](https://github.com/olabs123-hue/SprintBoard/actions/runs/45405389149) |
| **4 passing Chromium Playwright end-to-end tests** for task operations, KPIs, persistence and responsive layout | [Same CI run](https://github.com/olabs123-hue/SprintBoard/actions/runs/45405389149) |
| TypeScript production compilation and lint checks passed | [Same CI run](https://github.com/olabs123-hue/SprintBoard/actions/runs/45405389149) |

**How to inspect:** Review the [SprintBoard source and testing instructions](https://github.com/olabs123-hue/SprintBoard). The public hosted UI uses a *browser-local* sample data adapter; the FastAPI backend is tested separately. This independent rebuild does **not** verify historical Chrisdeb team size, original production features or adoption.

**Related engineering topics:** React, TypeScript, FastAPI, JWT, authorization, responsive UI, automated testing and CI.

## 3. Transaction consistency and recovery — independent LedgerFlow implementation

| Verified result | Reproducible source |
| --- | --- |
| **100 fictional transfers** with 4 in-process worker threads: **82.29 transfers/s**, **68.17 ms p95** in one GitHub-hosted CI test | [Phase 3 report and methodology](https://github.com/olabs123-hue/LedgerFlow./blob/main/PHASE3_REPORT.md) · [CI run](https://github.com/olabs123-hue/LedgerFlow./actions/runs/45073286344) |
| **200 double-entry journal records** with **0 reconciliation errors** in the measured configuration | [Phase 3 verification report](https://github.com/olabs123-hue/LedgerFlow./blob/main/PHASE3_REPORT.md) |
| Crash/restart demonstration verifies a repeated idempotency key does not create an extra transfer | [Recovery methodology](https://github.com/olabs123-hue/LedgerFlow./blob/main/PHASE3_REPORT.md) |

**How to inspect:** The [LedgerFlow repository](https://github.com/olabs123-hue/LedgerFlow.) explains the isolated CI and deployment boundaries. The benchmark used a runner-local FastAPI **TestClient** and PostgreSQL—not external HTTP load, production scale or a service SLA.

**Related engineering topics:** Atomic PostgreSQL transfers, row locks, ledger reconciliation, retries and failure recovery.

## Employment claims: what would constitute independent evidence?

Public portfolio tests show engineering capability; they do **not** prove employer-specific production results. Credible evidence for my work at Sharp Technologies and Chrisdeb would include only materials I am authorized to share, such as:

- A public company-authorized pull request or contribution history identifying my authored or reviewed changes.
- An approved, redacted deployment or issue record showing **what I personally delivered** and its effect.
- A manager or organization confirmation that can substantiate a stated role, implementation milestone or quantified improvement.

**No employer-specific endpoint totals, production user counts, deployment counts, merged/reviewed PR totals, percentage reliability gains or production performance improvements are asserted by this page.** Any future metric must be backed by appropriately shareable employer records; confidential internal code, logs, credentials, customer data and proprietary information should not be published.

_The linked GitHub Actions runs and code are historical reproducibility evidence. Hardware, CI environments, workloads and dependencies can differ in future reruns._
