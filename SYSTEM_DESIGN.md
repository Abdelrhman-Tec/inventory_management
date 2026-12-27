# System Design: Inventory Management

Status: **Draft for engineering review.** Nothing described here has been implemented.

## §1. Basis and labelling

**Source of truth.** The task names `inventory_management.dbml`. No DBML file was supplied. This design is based on the schema inside `inventory_management.db` (SQLite, `user_version = 1`, WAL journal mode, 22 tables, 40 foreign keys, 4 triggers, no data rows). See Q1.

No application code or requirements document was supplied, so nothing here describes existing application behaviour.

| Label | Meaning |
|---|---|
| **[V]** Verified | Read from the schema, or reproduced against a copy of it |
| **[R]** Recommendation | Proposed design choice, open to change |
| **[A]** Assumption | Needed to proceed; listed in §21 |
| **[Q]** Open question | Needs a business decision; listed in §22 |

In all four documents, a rule that carries no label is a **[R]** recommendation.

Companion documents: [DATABASE_DESIGN.md](DATABASE_DESIGN.md), [API_SPECIFICATION.md](API_SPECIFICATION.md), [PLANNING.md](PLANNING.md). References use `SD §n`, `DB §n` and `API §n`.

## §2. Overview and objectives

A stock-control system for a business with branches and warehouses. It keeps a product catalog, records inventory documents (opening balance, receipt, transfer, adjustment, count adjustment, issue), maintains an immutable movement ledger with derived balances, and manages suppliers, purchase orders, stock counts, users and roles **[V: entities]**.

Objectives **[R]**:

1. Stock figures are always explainable from the ledger.
2. A retried or concurrent request never moves stock twice.
3. One business never sees or references another's data.
4. Version 1 runs on the existing schema unchanged.

**Out of scope** because the schema has no support for it: sales, invoicing, payments, customers, accounting, stock reservations, reorder levels, batch/lot and serial records, expiry dates, attachments and notifications.

## §3. Functional requirements

| ID | Requirement | Basis |
|---|---|---|
| FR-01 | Manage the business profile, branches and warehouses | V |
| FR-02 | Manage hierarchical categories and units of measure | V |
| FR-03 | Manage products, variants, barcodes and per-variant unit conversions | V |
| FR-04 | Manage suppliers, with soft delete | V |
| FR-05 | Draft, edit, post and cancel inventory transactions of six types | V |
| FR-06 | Posting writes ledger movements and updates balances atomically | V |
| FR-07 | Correct posted transactions only by new, opposite transactions | V (trigger message), R (flow) |
| FR-08 | Query balances and movement history | V (data), R (queries) |
| FR-09 | Draft, approve and cancel purchase orders | V |
| FR-10 | Count stock and post the differences | V (data), R (flow) |
| FR-11 | Authenticate users and authorize by role | V (tables), R (rules) |
| FR-12 | Read and write application settings | V |

Receiving **against** a purchase order (statuses `partially_received` and `received`) is not in version 1: no column links a receipt to an order **[V]**. See DB §17, change PC-02.

## §4. Non-functional requirements

The numeric targets are proposals for review, not stated business needs **[A6]**.

| ID | Requirement |
|---|---|
| NFR-01 | Posting is atomic: all movements and the status change commit, or none do |
| NFR-02 | p95 under 300 ms for reads and 500 ms for posting 100 lines, at 10,000 variants and 1,000,000 movements |
| NFR-03 | Up to 25 concurrent users on one server |
| NFR-04 | Daily verified backup; recovery point 24 h or better; restore within 4 h |
| NFR-05 | TLS for all network traffic; passwords stored only as Argon2id hashes |
| NFR-06 | Every state change is logged with actor, request ID and resource ID |
| NFR-07 | Text is UTF-8 (Arabic and Latin names); times stored in UTC |

## §5. Architecture

### §5.1 Style **[R]**

A **modular monolith**: one backend process, layered inside each module, serving REST/JSON and owning the SQLite file.

Reasons: posting must change several tables in one local transaction; SQLite allows a single writer and is not safe to share over a network filesystem; the schema is small. Microservices would turn a local transaction into a distributed one for no identified benefit.

This assumes clients reach a server over a network **[A1]**. The database could also belong to an offline, single-device app **[Q2]**. In that case the module services stay as designed, API contracts become in-process calls, and token and TLS concerns largely drop out. Settle Q2 before Phase 1.

No language or framework is selected **[Q3]**.

```mermaid
flowchart TB
    client["Client application (not designed here)"] -->|HTTPS REST /api/v1| api
    subgraph server["Single backend process"]
        api["API layer: routing, authentication, validation"]
        svc["Application services: authorization, transaction boundaries"]
        dom["Domain rules: posting, counting, unit conversion"]
        repo["Repositories: SQL, business scoping"]
        api --> svc --> dom
        svc --> repo
    end
    repo --> db[("SQLite in WAL mode, local disk")]
    db -. online backup .-> bk[("Off-host backup")]
    server -. structured logs .-> logs["Log files"]
```

### §5.2 Layer rules

- The API layer holds no business rules.
- Application services open and close database transactions. Repositories never commit.
- Domain rules take data and return decisions, so they can be tested without a database.
- Every repository method takes the caller's `business_id`.

## §6. Modules and responsibilities

| Module | Owns (tables) | Responsibility | May call |
|---|---|---|---|
| Identity | users, roles, user_roles | Login, tokens, permissions | — |
| Organization | businesses, branches, warehouses, app_settings | Structure and settings | Stock (read, for deactivation checks) |
| Catalog | categories, units, products, product_variants, product_barcodes, product_unit_conversions | Items and unit maths | Stock (read) |
| Suppliers | suppliers | Supplier records | — |
| Inventory | inventory_transactions, inventory_transaction_items | Document lifecycle, posting, reversal | Catalog, Organization, Suppliers, Stock |
| Stock | stock_movements, stock_balances | Ledger writes, balance queries, reconciliation | — |
| Purchasing | purchase_orders, purchase_order_items | Order lifecycle | Catalog, Suppliers |
| Counting | stock_counts, stock_count_items | Count lifecycle | Inventory, Stock |

Only the Stock module writes movements, and only when Inventory asks during posting. No module writes `stock_balances`; the database trigger does **[V]**.

## §7. Domain model

```mermaid
classDiagram
    Business "1" --> "*" Branch
    Branch "1" --> "*" Warehouse
    Business "1" --> "*" Product
    Product "1" --> "*" Variant
    Variant "1" --> "*" Barcode
    Variant "1" --> "*" UnitConversion
    InventoryTransaction "1" --> "*" TransactionItem
    TransactionItem "1" --> "*" StockMovement
    Warehouse "1" --> "*" StockBalance
    Variant "1" --> "*" StockBalance
    Supplier "1" --> "*" PurchaseOrder
    PurchaseOrder "1" --> "*" PurchaseOrderItem
    StockCount "1" --> "*" StockCountItem
```

- **Inventory transaction** (aggregate): header plus lines. Mutable only while `draft`.
- **Stock movement**: signed quantity in the variant's product base unit. Immutable.
- **Stock balance**: running sum per warehouse and variant. Derived.
- **Variant** is the stock-keeping item. A product has at most one default variant **[V]**.

## §8. Business workflows

### §8.1 Transaction types

Line quantities must be positive **[V]**, so direction comes from which warehouse field is set **[R]**.

| Type | Source | Destination | Supplier | Movements per line | Created by |
|---|---|---|---|---|---|
| `opening_balance` | empty | required | empty | +dest | user |
| `purchase_receipt` | empty | required | required **[A7]** | +dest | user |
| `stock_issue` | required | empty | empty | −source | user |
| `stock_transfer` | required | required, different | empty | −source, +dest | user |
| `stock_adjustment` | exactly one of the two | | empty | −source or +dest | user |
| `stock_count_adjustment` | exactly one of the two | | empty | −source or +dest | system only |

`opening_balance` is allowed only where the warehouse and variant have no earlier movement.

### §8.2 Posting

```mermaid
flowchart TD
    a[Post request] --> b[BEGIN IMMEDIATE]
    b --> c{Status?}
    c -->|posted| z[Return current document]
    c -->|cancelled| x[Reject 409]
    c -->|draft| d{Lines, references and type rules valid?}
    d -->|no| y[Rollback, 422]
    d -->|yes| e{Enough stock for every outbound total?}
    e -->|no| w[Rollback, 409 INSUFFICIENT_STOCK]
    e -->|yes| f[Set status posted and posted_at]
    f --> g[Insert movements, trigger updates balances]
    g --> h[COMMIT]
```

The status update must precede the movement inserts, because a trigger rejects movements for a transaction that is not posted **[V]**.

### §8.3 Corrections

A draft is cancelled. A posted transaction is never edited or cancelled; it is **reversed** by a new posted transaction: a transfer with warehouses swapped, or for other types a `stock_adjustment` in the opposite direction. The reversal ID is derived from the original ID, so a transaction can be reversed once. Reversal fails if it would drive stock negative. This also applies to count adjustments.

### §8.4 Stock count

`draft → counting → completed`, or `cancelled` from `draft` or `counting`.

1. Create the count for one warehouse.
2. Start: snapshot `system_quantity` for the chosen variants. The table has no snapshot-time column, so each line gets a server-generated UUIDv7 ID that carries the time.
3. Enter counted quantities.
4. Complete: if any counted variant has moved in that warehouse since its line's snapshot, reject with `COUNT_STALE`. The counter re-snapshots and recounts those lines.
5. Otherwise create and post up to **two** `stock_count_adjustment` transactions (one for surpluses, one for shortages, because one header has one direction) and mark the count completed, all in one database transaction.

Whether counting should instead freeze the warehouse is open **[Q9]**.

### §8.5 Purchase order

`draft → approved`, with `cancelled` from either. Approval changes no stock. Goods are received with a `purchase_receipt`, which in version 1 is not linked to the order (PC-02).

State diagrams: [docs/diagrams/state-diagrams.mmd](docs/diagrams/state-diagrams.mmd).

## §9. Authentication

- Login takes **business ID, username and password**, because usernames are unique only within a business **[V]**.
- Passwords: Argon2id, minimum 10 characters. The hash algorithm of any existing `password_hash` values is unknown (the table is empty) **[Q4]**.
- The server issues a signed access token (lifetime 8 h) holding user ID, business ID and a keyed digest of the current password hash.
- Every request reloads the user and roles, checks `is_active`, and compares the digest. Deactivation and password change therefore take effect at once, without a session table.
- There are no refresh tokens or server-side logout in version 1. A client logs out by discarding its token (PC-07 would add sessions).
- Failed logins are rate limited per account and address: 5 in 15 minutes.
- The first business and owner are created by an operator command (DB §15), never by a public endpoint.

## §10. Authorization

The schema has role names but **no permission tables [V]**. Version 1 defines four fixed roles, with permissions held in code **[A3]**.

| Permission | owner | manager | storekeeper | viewer |
|---|:-:|:-:|:-:|:-:|
| `org.read`, `catalog.read`, `supplier.read` | ✓ | ✓ | ✓ | ✓ |
| `inventory.read`, `po.read`, `count.read` | ✓ | ✓ | ✓ | ✓ |
| `org.write`, `catalog.write`, `supplier.write` | ✓ | ✓ | | |
| `inventory.draft`, `inventory.post` | ✓ | ✓ | ✓ | |
| `inventory.adjust`, `inventory.reverse` | ✓ | ✓ | | |
| `po.write` | ✓ | ✓ | ✓ | |
| `po.approve` | ✓ | ✓ | | |
| `count.enter` | ✓ | ✓ | ✓ | |
| `count.complete` | ✓ | ✓ | | |
| `business.write`, `user.manage`, `settings.manage` | ✓ | | | |

`inventory.adjust` is needed **in addition to** `inventory.draft` or `inventory.post` for `opening_balance` and `stock_adjustment`. A user's permissions are the union of their roles. Access is per business; there is no per-branch or per-warehouse restriction because no table supports it **[V]**, **[Q10]**.

## §11. Security

| Threat | Control |
|---|---|
| Cross-business access. The foreign keys do **not** prevent cross-business references **[V]** | Scope every query by the token's business; check the owner of every referenced ID; answer 404 for foreign IDs |
| SQL injection | Parameterized statements; allowlisted sort fields |
| Silent ledger corruption through `INSERT OR REPLACE` **[V]** | Ban `REPLACE` on ledger tables and set `recursive_triggers=ON` (DB §11) |
| Tampering with the database file | Restrictive file permissions; only the service account has access. Triggers do not protect against a person with file access |
| Secrets exposure | Token key from environment or secret store; never log passwords, hashes or tokens |
| Over-posting | Reject unknown request fields; server controls `business_id`, `status`, `posted_at` |
| Lost or leaked backups | Encrypt, restrict, and test restores |

`product_barcodes.barcode` is unique across **all** businesses **[V]**, so a duplicate error can reveal that another business uses a code. Return a generic conflict **[Q11]**.

## §12. Inventory consistency

1. The ledger (`stock_movements`) is the record; `stock_balances` is a cache kept by trigger **[V]**.
2. Negative stock is refused by the application **[A4]**. The database permits it **[V]**.
3. Quantities are stored as `REAL` **[V]**. Round to 6 decimal places before writing and comparing; treat absolute values below 0.000001 as zero. Adding 0.1 and 0.2 then subtracting 0.3 leaves a non-zero balance **[V]**.
4. Posted headers and lines are frozen by application rule. The database allows editing them **[V]** (PC-04).
5. A scheduled reconciliation compares balances with ledger sums and alerts on differences (DB §12).

## §13. Transaction boundaries

| Operation | Single database transaction covers |
|---|---|
| Post | Checks, status change, all movements (and balances) |
| Reverse | New header, lines, status, movements |
| Count start | Status change and snapshot lines |
| Count complete | Stale check, adjustments, their movements, count status |
| Create product | Product, default variant, barcodes, conversions |
| Create or edit a draft or order | Header and all lines |
| Assign roles | Delete and insert of `user_roles` |

All write transactions start with `BEGIN IMMEDIATE`. No network calls happen inside one. See DB §10.

## §14. Errors and logging

- One error envelope with stable codes (API §6).
- Expected rule failures are logged at `info`; unexpected errors at `error` with stack trace and request ID. Internal detail never reaches the client.
- Structured JSON logs: time, level, request ID, user ID, business ID, route, status, duration.
- Audit events (login, post, reverse, count complete, approve, user and role change) are logged separately and kept 12 months **[A8]**. Logs are the only record of *who* acted until PC-01 is approved, because no table stores an actor **[V]**.

## §15. Scalability and performance

- One writer at a time. Keep write transactions short; set a 5 s busy timeout, then answer 503 with `Retry-After`.
- Readers proceed during writes under WAL.
- Cursor pagination everywhere; maximum page size 200.
- Add the indexes in DB §8 once query plans justify them.
- Do not run multiple servers against the file. Move to a client-server database if write contention breaks NFR-02 or more than one instance is needed. Keeping SQL inside repositories limits the cost of that move.

## §16. Deployment

```mermaid
flowchart LR
    c[Clients] -->|TLS| p[Reverse proxy]
    p --> s[Backend service, one instance]
    s --> d[(SQLite on local persistent disk)]
    s --> l[Logs]
    d --> j[Scheduled backup job]
    j --> o[(Encrypted off-host storage)]
```

- One Linux or Windows host, on the premises or a small VPS **[Q12]**.
- Environments: development, test, production, each with its own database.
- Back up with the SQLite online backup API or `VACUUM INTO`. Copying only the `.db` file while WAL is active can lose committed data.
- Release: back up, deploy, check `GET /api/v1/health`. Roll back by restoring the previous build, and the backup if a migration ran.

## §17. Testing strategy

Unit tests for domain rules; integration tests against a real SQLite file built from this schema; contract tests for each endpoint; concurrency tests for posting; a cross-business isolation suite; backup restore drills. Task-level requirements are in PLANNING.md.

## §18. Architecture Decision Records

All are **Proposed**.

| ADR | Decision | Alternatives rejected | Consequence |
|---|---|---|---|
| 001 | Modular monolith | Microservices (distributed transactions) | One deployable; enforce module boundaries in code |
| 002 | Keep SQLite | Server database now (no evidence of need) | Single writer, single instance |
| 003 | REST/JSON under `/api/v1` | GraphQL (little benefit for command-style operations) | Depends on A1 |
| 004 | Ledger plus trigger-kept balances | Compute on every read (slow); application-kept balances (would double count with the trigger) | Application never writes balances |
| 005 | Posted documents are immutable; correct by reversal | Edit in place (breaks audit) | More documents |
| 006 | `BEGIN IMMEDIATE` for all writes | Deferred transactions (check-then-write races) | Writes are serialized |
| 007 | Client-supplied UUIDs for idempotent creation | Idempotency table (schema change) | Clients generate IDs |
| 008 | Stateless signed tokens with per-request user check | Session table (schema change) | No per-device logout |
| 009 | Fixed roles with permissions in code | Permission tables (schema change) | No custom roles |
| 010 | Version 1 needs no schema change | Migrate first | No PO receiving, no actor columns yet |

## §19. Requirement traceability

| Requirements | Design | API | Plan phase |
|---|---|---|---|
| FR-01, FR-12 | §6 | API §9.2, §9.3, §9.13 | 3 |
| FR-02, FR-03, FR-04 | §7 | API §9.4, §9.5, §9.6, §9.7 | 3 |
| FR-05, FR-06 | §8.1, §8.2 | API §9.8 | 4 |
| FR-07, FR-08 | §8.3, §12 | API §9.8, §9.9 | 5 |
| FR-09 | §8.5 | API §9.10 | 7 |
| FR-10 | §8.4 | API §9.11 | 6 |
| FR-11 | §9, §10 | API §9.1, §9.12 | 2 |

## §20. Risks

Maintained in PLANNING.md, section "Risks and blockers".

## §21. Assumptions

| ID | Assumption |
|---|---|
| A1 | Clients use a server over a network |
| A2 | `INTEGER` timestamps are UTC epoch **milliseconds** (no data to confirm) |
| A3 | Four fixed roles are enough for version 1 |
| A4 | Negative stock is not allowed |
| A5 | `conversion_factor` is the number of base units in one of the given unit (box = 12) |
| A6 | The NFR volumes and targets in §4 are representative |
| A7 | A purchase receipt must name a supplier |
| A8 | Audit logs are kept 12 months |
| A9 | `*_minor` columns are the currency's minor unit (piastres for EGP); item cost is per entered unit, movement cost per base unit |

## §22. Open questions

| ID | Question | Default used | Blocks |
|---|---|---|---|
| Q1 | Is there a `.dbml` file, and does it match this database? Was a `-wal` file left behind? | Use the `.db` schema | Phase 0 sign-off |
| Q2 | Networked server, offline single device, or offline with sync? | Networked (A1) | Phase 1. Sync would need a new design |
| Q3 | Language, framework and client platform? | None chosen | Phase 1 |
| Q4 | Is there existing data, or an existing password hash format? | Fresh installation | Phase 2 |
| Q5 | Are the four roles and the matrix right? May storekeepers see cost? | §10; cost visible to all with read access | Phase 2 |
| Q6 | May stock ever go negative? | No | Phase 4 |
| Q7 | Costing method (last, weighted average, FIFO)? Should receipts update variant cost? | No valuation; no automatic update | Valuation reports |
| Q8 | Are batch or serial tracking needed? | Rejected in v1 (no tables) | PC-08 |
| Q9 | Should a count freeze the warehouse? | No; detect staleness | Phase 6 |
| Q10 | Are permissions limited by branch or warehouse? | No | Phase 2 |
| Q11 | One business per installation or many? Should barcodes be unique per business? | Many supported; current global uniqueness | Settings, barcodes |
| Q12 | Where will it be hosted? | Single host | Phase 8 |
| Q13 | Is purchase order receiving required at launch? | No | PC-02 |
| Q14 | Must SKUs be unique across the business, or only per product? | Per product (schema) | Phase 3 |
| Q15 | Required document number format? | `TRX-`, `PO-`, `CNT-` + year + sequence | Phase 4 |
| Q16 | How far may `transaction_date` be backdated or future-dated? Which date drives historical reports? | Any past date, not future; ledger uses posting time | Reports |
