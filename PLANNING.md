# Implementation Plan: Inventory Management

Status: **Not started.** Implementation needs separate approval (P0-T05).

Derived from [SYSTEM_DESIGN.md](SYSTEM_DESIGN.md) (SD), [DATABASE_DESIGN.md](DATABASE_DESIGN.md) (DB) and [API_SPECIFICATION.md](API_SPECIFICATION.md) (API). 10 phases (0–9), 44 tasks. No dates or effort estimates: team size and stack are unknown.

Priorities: **P0** blocks release or later work, **P1** needed for release, **P2** can follow release.

## Phase dependencies

```mermaid
flowchart LR
    P0[0 Decisions] --> P1[1 Foundation] --> P2[2 Identity] --> P3[3 Master data] --> P4[4 Inventory] --> P5[5 Reversal and queries] --> P6[6 Counts] --> P8[8 Release] --> P9[9 Extensions]
    P3 --> P7[7 Purchase orders] --> P8
```

## Definition of Done

Every task must meet all of these:

- [ ] Acceptance criteria demonstrated
- [ ] Listed tests automated (where automatable) and passing in CI
- [ ] Permission and cross-business tests for any new endpoint
- [ ] Reviewed by a second person
- [ ] Design documents updated if behaviour differs
- [ ] No unapproved schema change

## Progress

| Phase | Title | Tasks | Done |
|---|---|---|---|
| 0 | Decisions and approval | 5 | 0 |
| 1 | Foundation | 6 | 0 |
| 2 | Identity and access | 5 | 0 |
| 3 | Organization, catalog and suppliers | 6 | 0 |
| 4 | Inventory core | 5 | 0 |
| 5 | Reversal, stock queries and reconciliation | 4 | 0 |
| 6 | Stock counting | 3 | 0 |
| 7 | Purchase orders | 2 | 0 |
| 8 | Hardening and release | 5 | 0 |
| 9 | Approved schema extensions (optional) | 3 | 0 |

## Phase 0: Decisions and approval

- **Objective:** Settle the questions that would change the design.
- **Depends on:** None
- **Exit criteria:** Design documents approved; Q1–Q3 answered.

- [ ] **P0-T01** · P0 · Confirm the schema source: locate any `.dbml` or `-wal` file and compare (Q1)
  - Refs: SD §1, DB §14
  - Accept: Written confirmation of the baseline; differences recorded
  - Test: Schema diff, if a DBML exists
- [ ] **P0-T02** · P0 · Decide runtime model: server, offline or sync (Q2)
  - Refs: SD §5.1, API §1
  - Accept: ADR-001 to ADR-003 accepted or revised
  - Test: Review
- [ ] **P0-T03** · P0 · Choose language, framework and client platform (Q3)
  - Refs: SD §5.1
  - Depends on: P0-T02
  - Accept: Choice recorded as an ADR with SQLite driver support for triggers and pragmas
  - Test: Short spike outside the product code
- [ ] **P0-T04** · P0 · Approve roles, permissions, negative stock, data migration (Q4–Q6, Q10)
  - Refs: SD §10, SD §22
  - Accept: Signed-off matrix and policies
  - Test: Review
- [ ] **P0-T05** · P0 · Review and approve the four documents; decide which PC items enter scope
  - Refs: DB §17, SD §18
  - Depends on: P0-T01–T04
  - Accept: Approval recorded; implementation authorized
  - Test: Review

## Phase 1: Foundation

- **Objective:** A running, tested skeleton on the existing schema.
- **Depends on:** Phase 0
- **Exit criteria:** Health check passes in CI; database safeguards proven.

- [ ] **P1-T01** · P0 · Create project structure with module boundaries and CI
  - Refs: SD §5.2, SD §6
  - Accept: CI runs lint and tests; forbidden imports fail the build
  - Test: CI run
- [ ] **P1-T02** · P0 · Version the schema baseline and build test databases from it
  - Refs: DB §14, DB §13
  - Accept: Fresh database matches baseline: 22 tables, 40 FKs, 4 triggers
  - Test: Schema assertion test
- [ ] **P1-T03** · P0 · Connection factory with pragmas and `BEGIN IMMEDIATE` unit of work
  - Refs: DB §10, SD §13
  - Depends on: P1-T02
  - Accept: Every connection has the pragmas; partial failure rolls back
  - Test: Tests: FK violation; `REPLACE` on a movement is rejected; busy timeout
- [ ] **P1-T04** · P0 · Error envelope, request IDs, strict validation, pagination helpers
  - Refs: API §2, API §4, API §6
  - Accept: Errors match the format; unknown fields rejected
  - Test: Contract tests
- [ ] **P1-T05** · P1 · Structured logging with secret redaction
  - Refs: SD §14
  - Accept: Required fields present; no secrets in output
  - Test: Log inspection test
- [ ] **P1-T06** · P1 · Health endpoint (SYS-01)
  - Refs: API §9.13
  - Depends on: P1-T03
  - Accept: Returns 503 when database is unavailable
  - Test: Integration test

## Phase 2: Identity and access

- **Objective:** Authenticated, authorized, business-scoped requests.
- **Depends on:** Phase 1; Q4, Q5
- **Exit criteria:** Isolation and permission suites pass.

- [ ] **P2-T01** · P0 · Operator seeding command
  - Refs: DB §15
  - Accept: Idempotent; no default password
  - Test: Run twice on empty database
- [ ] **P2-T02** · P0 · Argon2id hashing, login, token, rate limit (AUTH-01, AUTH-02)
  - Refs: SD §9, API §9.1
  - Depends on: P2-T01
  - Accept: Deactivated users rejected on next request
  - Test: Expiry, tamper, inactive, lockout tests
- [ ] **P2-T03** · P0 · Change password (AUTH-03)
  - Refs: SD §9, API §9.1
  - Depends on: P2-T02
  - Accept: Old tokens rejected
  - Test: Integration test
- [ ] **P2-T04** · P0 · Permission middleware and business scoping in repositories
  - Refs: SD §10, SD §11, DB §7
  - Depends on: P2-T02
  - Accept: Every route declares a permission; foreign IDs give 404
  - Test: Matrix test per role; two-business fixture
- [ ] **P2-T05** · P0 · User and role endpoints (USR-01–USR-06, ROL-01)
  - Refs: API §9.12
  - Depends on: P2-T04
  - Accept: Last owner protected
  - Test: Contract and last-owner tests

## Phase 3: Organization, catalog and suppliers

- **Objective:** Master data that documents depend on.
- **Depends on:** Phase 2; Q11, Q14
- **Exit criteria:** Endpoints pass contract and isolation tests.

- [ ] **P3-T01** · P0 · Business, branch and warehouse endpoints (BIZ-01, BIZ-02, BR-01–BR-04, WH-01–WH-04)
  - Refs: API §9.2, API §9.3
  - Accept: Uniqueness and deactivation rules hold
  - Test: Contract, conflict, stale-edit tests
- [ ] **P3-T02** · P0 · Category and unit endpoints (CAT-01–CAT-04, UNIT-01–UNIT-04)
  - Refs: API §9.4, DB §8
  - Accept: No cycles or duplicate root names, also under concurrency
  - Test: Cycle and concurrent-create tests
- [ ] **P3-T03** · P0 · Product and variant endpoints (PRD-01–PRD-05, VAR-01–VAR-04)
  - Refs: API §9.5, SD §7
  - Depends on: P3-T02
  - Accept: Atomic create; one default; batch/serial rejected
  - Test: Rollback, default-switch, idempotent replay tests
- [ ] **P3-T04** · P0 · Barcode and conversion endpoints, unit maths (BC-01–BC-03, UC-01–UC-03)
  - Refs: API §9.6, DB §12
  - Depends on: P3-T03
  - Accept: Box of 12 converts 2 to 24; global barcode conflict is generic
  - Test: Unit tests for rounding; lookup isolation
- [ ] **P3-T05** · P1 · Supplier endpoints (SUP-01–SUP-05)
  - Refs: API §9.7
  - Accept: Soft delete hides but preserves
  - Test: Contract tests
- [ ] **P3-T06** · P2 · Settings endpoints (SET-01, SET-02)
  - Refs: API §9.13, DB §17
  - Accept: 409 with more than one business
  - Test: Both installation shapes

## Phase 4: Inventory core

- **Objective:** Draft and post stock documents correctly.
- **Depends on:** Phase 3; Q6, Q15
- **Exit criteria:** Concurrency suite passes with zero reconciliation differences.

- [ ] **P4-T01** · P0 · Type rules and line validation as pure domain functions
  - Refs: SD §8.1, DB §8
  - Accept: Every row of the type table enforced
  - Test: Table-driven unit tests
- [ ] **P4-T02** · P0 · Draft list, create, read, edit (TX-01–TX-04) and numbering
  - Refs: API §9.8, DB §11
  - Depends on: P4-T01
  - Accept: Idempotent create; stale edit rejected
  - Test: Contract, numbering concurrency tests
- [ ] **P4-T03** · P0 · Posting service and endpoint (TX-05)
  - Refs: SD §8.2, DB §10, API §10
  - Depends on: P4-T02
  - Accept: Atomic; no negative stock; repeat has no effect
  - Test: Two posts for the last unit: one succeeds; double post; fault injection mid-insert; transfer
- [ ] **P4-T04** · P0 · Cancel drafts (TX-06)
  - Refs: API §9.8, SD §8.3
  - Depends on: P4-T02
  - Accept: Posted documents cannot be cancelled
  - Test: State tests
- [ ] **P4-T05** · P0 · Guard immutability and ledger writes in code
  - Refs: DB §11, DB §12, SD §12
  - Depends on: P4-T03
  - Accept: Only Stock module inserts movements; nothing writes balances
  - Test: Static check and state tests

## Phase 5: Reversal, stock queries and reconciliation

- **Objective:** Corrections and visibility.
- **Depends on:** Phase 4
- **Exit criteria:** Ledger and balances reconcile after a mixed workload.

- [ ] **P5-T01** · P0 · Reversal (TX-07)
  - Refs: SD §8.3, API §9.8
  - Accept: Opposite movements at original cost; only once
  - Test: Each type; insufficient stock; concurrent reverse
- [ ] **P5-T02** · P0 · Balance and movement queries (STK-01, STK-02)
  - Refs: API §9.9, DB §12
  - Accept: Running quantity ends at the balance
  - Test: Pagination stability; isolation
- [ ] **P5-T03** · P0 · Reconciliation job and alert
  - Refs: DB §12
  - Accept: Detects an injected mismatch; never auto-repairs
  - Test: Corrupted-fixture test
- [ ] **P5-T04** · P1 · Load test and index review
  - Refs: SD §15, DB §8, SD §4
  - Depends on: P5-T02
  - Accept: NFR-02 and NFR-03 measured; index changes proposed for approval
  - Test: Load test with 1M movements

## Phase 6: Stock counting

- **Objective:** Count and adjust safely.
- **Depends on:** Phases 4 and 5; Q9
- **Exit criteria:** A count with surplus and shortage completes atomically.

- [ ] **P6-T01** · P0 · Count list, create, read, edit, cancel (CNT-01–CNT-04, CNT-08)
  - Refs: API §9.11, SD §8.4
  - Accept: One open count per warehouse
  - Test: Concurrent-create test
- [ ] **P6-T02** · P0 · Start and enter lines (CNT-05, CNT-06)
  - Refs: API §9.11, SD §8.4
  - Depends on: P6-T01
  - Accept: Snapshot matches balances; difference computed
  - Test: Zero-stock variant; resnapshot
- [ ] **P6-T03** · P0 · Completion (CNT-07)
  - Refs: SD §8.4, SD §13, API §10
  - Depends on: P6-T02
  - Accept: Stale count rejected; two adjustments at most; all or nothing
  - Test: Movement during count, including net zero; repeat call; fault injection

## Phase 7: Purchase orders

- **Objective:** Order lifecycle without receiving.
- **Depends on:** Phase 3 (can run beside Phases 4–6)
- **Exit criteria:** Lifecycle tests pass.

- [ ] **P7-T01** · P1 · Order list, create, read, edit (PO-01–PO-04)
  - Refs: API §9.10, SD §8.5
  - Accept: Draft-only edits
  - Test: Contract and stale tests
- [ ] **P7-T02** · P1 · Approve and cancel (PO-05, PO-06)
  - Refs: API §9.10, SD §8.5
  - Depends on: P7-T01
  - Accept: No stock effect; invalid transitions rejected
  - Test: State tests

## Phase 8: Hardening and release

- **Objective:** Ready for production.
- **Depends on:** Phases 1–7; Q12
- **Exit criteria:** Release checklist signed.

- [ ] **P8-T01** · P0 · Security review and cross-business test sweep of all endpoints
  - Refs: SD §11, API §3
  - Accept: No high findings open
  - Test: Automated sweep; manual review
- [ ] **P8-T02** · P0 · Backup job and restore drill
  - Refs: SD §16, NFR in SD §4
  - Accept: Restore within 4 h; reconciliation clean
  - Test: Timed restore
- [ ] **P8-T03** · P0 · Production deployment: TLS, service account, secrets, rollback
  - Refs: SD §16
  - Accept: Repeatable runbook; rollback rehearsed
  - Test: Deploy to test environment
- [ ] **P8-T04** · P1 · Audit log retention and monitoring alerts
  - Refs: SD §14
  - Accept: Alerts for errors, disk space, backup and reconciliation failures
  - Test: Trigger each alert
- [ ] **P8-T05** · P1 · User acceptance test of the workflows
  - Refs: SD §8
  - Accept: Business sign-off
  - Test: Scripted scenarios

## Phase 9: Approved schema extensions (optional)

- **Objective:** Implement only PC items that were approved.
- **Depends on:** Phase 8 or earlier by decision in P0-T05
- **Exit criteria:** Each change has design updates, migration rehearsal and tests.

- [ ] **P9-T01** · P2 · Actor columns and freeze triggers (PC-01, PC-04)
  - Refs: DB §17, DB §13
  - Accept: Actors recorded; posted edits blocked in database
  - Test: Migration rehearsal; trigger tests
- [ ] **P9-T02** · P2 · Purchase receiving (PC-02): revise API and design first
  - Refs: DB §17, API §11
  - Depends on: P9-T01
  - Accept: Approved contract before code
  - Test: Partial and full receipt tests
- [ ] **P9-T03** · P2 · Other approved items (PC-03, PC-05–PC-10), one at a time
  - Refs: DB §17
  - Accept: Migration plus reconciliation clean
  - Test: Rehearsal on production copy

## Risks and blockers

| ID | Risk or blocker | Likelihood / impact | Mitigation | Owner |
|---|---|---|---|---|
| R1 | **Blocker:** runtime model undecided (Q2); offline sync would invalidate much of the design | Medium / High | P0-T02 before any code | Unassigned |
| R2 | **Blocker:** stack not chosen (Q3) | Certain / Medium | P0-T03 | Unassigned |
| R3 | DBML or real data differs from the analysed file (Q1, Q4) | Medium / High | P0-T01 | Unassigned |
| R4 | Ledger corruption via `REPLACE` or missing pragmas | Low / High | P1-T03, P5-T03 | Unassigned |
| R5 | Cross-business leak, since the database does not prevent it | Medium / High | P2-T04, P8-T01 | Unassigned |
| R6 | Float drift in quantities | Medium / Medium | Rounding; decide PC-06 before data accumulates | Unassigned |
| R7 | SQLite write contention | Low / Medium | Short transactions; P5-T04 | Unassigned |
| R8 | No actor in the database; logs lost means no accountability | Medium / High | Protect logs; consider PC-01 early | Unassigned |
| R9 | Purchase receiving expected at launch (Q13) | Medium / Medium | Decide in P0-T05 | Unassigned |
| R10 | Cost data misread while costing is undecided (Q7) | Medium / Medium | No valuation reports | Unassigned |
