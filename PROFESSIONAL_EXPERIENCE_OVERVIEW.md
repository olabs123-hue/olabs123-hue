# Professional experience — recruiter overview

This page describes my **self-reported responsibilities** and points to independent, publicly inspectable engineering demonstrations. **My employers have not independently verified the claims on this page.** Portfolio CI measurements are **not** Sharp Technologies or Chrisdeb production outcomes.

## Sharp Technologies | Software Engineer
**January–March 2026**

- Developed **two Python/FastAPI and PostgreSQL backend services**, working on request validation, structured errors, automated integration tests and Docker-based workflows.
- Implemented **atomic double-entry transfers** using PostgreSQL row locks and idempotency keys to protect ledger consistency during retries and concurrent requests.
- Built a **database-backed job scheduler** using `FOR UPDATE SKIP LOCKED`, renewable leases and fencing tokens; contributed to concurrency debugging, code review and regression checks.

**Related independently reproducible work (not company code):**
- [ClaimForge scheduler](https://github.com/olabs123-hue/ClaimForge-Scheduler) — [successful CI verification](https://github.com/olabs123-hue/ClaimForge-Scheduler/actions/runs/45397446865): 100 successful unique PostgreSQL job acknowledgements across 12 worker threads, zero duplicate claims; 87.02% core/API test coverage.
- [LedgerFlow](https://github.com/olabs123-hue/LedgerFlow.) — [controlled CI report](https://github.com/olabs123-hue/LedgerFlow./blob/main/PHASE3_REPORT.md): in-process benchmark of 100 synthetic transfers with 4 workers, 82.29 transfers/s, 68.17 ms p95 and no ledger reconciliation errors in the tested scope.

**Evidence limitation:** Those figures verify independent portfolio exercises. They do not prove the number of Sharp Technologies production endpoints, users, pull requests, releases or actual business impact.

## Chrisdeb | Frontend Developer (SprintBoard)
**May–August 2026**

- Built a responsive **React/TypeScript task-management interface** with three Kanban columns, three priority levels and four progress KPIs.
- Integrated **JWT-secured FastAPI task workflows**, form validation, ownership-aware actions and loading/error states.
- Collaborated on frontend/backend workflows and task-management UX.

**Related independently reproducible work (not company code):**
- [Independent SprintBoard rebuild](https://github.com/olabs123-hue/SprintBoard) — [successful CI verification](https://github.com/olabs123-hue/SprintBoard/actions/runs/45405389149): 15 passing backend tests and 4 Playwright end-to-end tests. The hosted UI uses browser-local demo data; the backend is tested separately.

**Evidence limitation:** These tests do not verify Chrisdeb's historical production usage, contribution counts, feature-delivery totals or team outcomes.

## What is and is not independently verifiable

| Category | Status |
| --- | --- |
| Independent ClaimForge, LedgerFlow and SprintBoard tests and measurements | Publicly inspectable through linked CI runs |
| Described responsibilities at Sharp Technologies and Chrisdeb | Self-reported; not verified against public employer records |
| Specific employer production metrics, PR totals, user counts or performance gains | **No public proof currently available; none claimed** |
| Draft numerical examples (12 endpoints, 35 tests, 8 PRs, etc.) | **Invented illustrative figures; excluded here and not part of the CV** |

For details and testing caveats, read the [Recruiter Engineering Evidence Guide](RECRUITER_ENGINEERING_EVIDENCE.md).

*No internal source code, customer information, organization credentials or confidential records are published here.*
