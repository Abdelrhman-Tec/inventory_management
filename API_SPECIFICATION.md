# API Specification: Inventory Management

Status: **Draft for engineering review.** No endpoint is implemented. Depends on assumption A1 (networked server); see Q2. All contracts are **[R]** unless marked. Data rules: DB §7–§12. Architecture: SD.

**74 endpoints.** All work on the existing schema.

## §1. Architecture

REST over HTTPS with JSON, served by the backend of SD §5. Commands that change state have their own `POST` sub-resources (`/post`, `/approve`), not a writable `status` field.

## §2. Conventions

- Base path `/api/v1`. Paths below are relative to it.
- `Content-Type: application/json; charset=utf-8`. Field names are `snake_case`, matching columns.
- IDs are UUID strings. On creation the **client** supplies `id`, which must be a UUIDv4 (so it cannot collide with derived UUIDv5 IDs). Count lines are the exception: the server creates them as UUIDv7, whose embedded time records when the snapshot was taken.
- A state check precedes the `expected_updated_at` check, so retrying a successful command returns 200.
- Times are integers, UTC epoch milliseconds (A2).
- Money is an integer in minor units (`*_minor`). Quantities are numbers with at most 6 decimals.
- Booleans are JSON booleans (stored as 0/1).
- `business_id` is never accepted from the client; it comes from the token.
- Unknown request fields are rejected with 422.
- `?` marks an optional field. In PATCH, an omitted field is unchanged and `null` clears a nullable one.
- Every response carries `X-Request-Id`.

## §3. Authentication and authorization

`Authorization: Bearer <token>` on everything except AUTH-01 and SYS-01 (SD §9). Permission names and the role matrix are in SD §10. A resource of another business returns **404**, not 403.

## §4. Pagination, filtering, sorting

`limit` (default 50, max 200) and an opaque `cursor`. `Page<T> = { "items": T[], "next_cursor": string|null }`. `sort=field` ascending, `sort=-field` descending, `id` as tie-breaker. Only listed filters and sort fields are accepted. `q` is a case-insensitive substring match; SQLite folds case for ASCII only, so test Arabic search and normalization explicitly. A cursor is valid only with the filters and sort that produced it.

## §5. Idempotency and concurrency

| Operation | Behaviour on retry |
|---|---|
| Create with client `id` | Same ID and same content: 200 with the stored record. Same ID, different content (or changed since): 409 ID_CONFLICT |
| Post, cancel, approve, start, complete | Already in target state: 200, no effect |
| Reverse | Derived ID means one reversal; repeat returns it |
| PUT, DELETE | Naturally repeatable (a repeated barcode or conversion delete returns 404) |
| PATCH | Retry after success returns 409 STALE_RESOURCE; client re-reads |

`expected_updated_at` guards edits (DB §11). No idempotency table is needed.

## §6. Errors

```json
{
  "error": {
    "code": "INSUFFICIENT_STOCK",
    "message": "Not enough stock to post this document.",
    "details": [{"field": "items[0].quantity", "variant_id": "…", "available": 3, "required": 5}],
    "request_id": "…"
  }
}
```

| Status | Codes | Meaning |
|---|---|---|
| 400 | MALFORMED_REQUEST | Bad JSON, cursor or query parameter |
| 401 | UNAUTHENTICATED, INVALID_CREDENTIALS | Missing, expired or wrong credentials |
| 403 | FORBIDDEN | Permission missing |
| 404 | NOT_FOUND | Absent, or belongs to another business |
| 409 | DUPLICATE, ID_CONFLICT, STALE_RESOURCE, INVALID_STATE, IN_USE, INSUFFICIENT_STOCK, OPENING_BALANCE_EXISTS, COUNT_OPEN, COUNT_STALE, LAST_OWNER, SETTINGS_UNAVAILABLE | Conflicts with current state |
| 413 | PAYLOAD_TOO_LARGE | Body over 1 MB |
| 422 | VALIDATION_FAILED, UNSUPPORTED_TRACKING_TYPE, INVALID_REFERENCE | Well-formed but not acceptable. A foreign or missing ID inside a body is INVALID_REFERENCE |
| 429 | RATE_LIMITED | Too many attempts |
| 500 | INTERNAL | Unexpected |
| 503 | BUSY, UNAVAILABLE | Database busy; retry after `Retry-After` |

Any endpoint may also return 400, 413, 500 and 503; authenticated ones 401 and 403.

## §7. Versioning

Major version in the path. Additive fields and endpoints stay in `v1`; clients ignore unknown response fields. Removing or changing meaning needs `v2`, with `v1` supported for an announced period.

## §8. Schemas

Response objects contain the columns of the matching table (DB §2) except as noted.

```ts
Business  { id, name, business_type?, currency_code, created_at, updated_at }
Branch    { id, name, address?, is_active, created_at, updated_at }
Warehouse { id, branch_id, name, code?, is_active, created_at, updated_at }
Category  { id, parent_id?, name, description?, is_active, created_at, updated_at }
Unit      { id, name, abbreviation, created_at, updated_at }
Product   { id, category_id?, name, description?, base_unit_id, tracking_type,
            is_active, created_at, updated_at, deleted_at? }
Variant   { id, product_id, sku?, name, cost_price_minor, selling_price_minor,
            is_default, is_active, barcodes: Barcode[], created_at, updated_at }
VariantInput { id, sku?, name?, cost_price_minor?, selling_price_minor?, is_default? }
Barcode   { id, variant_id, barcode, unit_id?, is_primary, created_at }
UnitConversion { id, variant_id, unit_id, conversion_factor, created_at }
Supplier  { id, name, phone?, email?, address?, notes?, is_active,
            created_at, updated_at, deleted_at? }

TransactionInput { id, type, transaction_number?, source_warehouse_id?,
  destination_warehouse_id?, supplier_id?, transaction_date, notes?,
  items: [{ id, variant_id, unit_id, quantity, unit_cost_minor?, notes? }] }
TransactionSummary { id, transaction_number, type, status, source_warehouse_id?,
  destination_warehouse_id?, supplier_id?, transaction_date, notes?,
  created_at, updated_at, posted_at? }
Transaction = TransactionSummary + { items: [TransactionItem] }
TransactionItem { id, variant_id, unit_id, quantity, base_quantity, unit_cost_minor, notes? }

Balance  { warehouse_id, variant_id, product_id, product_name, variant_name, sku?,
           base_unit_id, quantity, updated_at }
Movement { id, transaction_id, transaction_number, transaction_item_id, type,
           warehouse_id, variant_id, quantity, unit_cost_minor, created_at,
           running_quantity? }

PurchaseOrderInput { id, supplier_id, order_number?, order_date, expected_date?, notes?,
  items: [{ id, variant_id, unit_id, quantity, unit_cost_minor? }] }
PurchaseOrder { id, supplier_id, order_number, status, order_date, expected_date?,
  notes?, created_at, updated_at, items: [...] }

StockCount { id, warehouse_id, count_number, status, count_date, notes?,
  created_at, updated_at, items?: StockCountItem[], adjustment_transaction_ids?: string[] }
StockCountItem { id, variant_id, system_quantity, counted_quantity?, difference_quantity?, notes? }

User    { id, name, username, is_active, roles: Role[], created_at, updated_at }
Role    { id, name, permissions: string[], created_at }
Setting { key, value, updated_at }
```

`transaction_number` and `order_number` are generated if omitted; `count_number` is always generated, inside the write transaction (Q15). `base_quantity` is always computed by the server.

## §9. Endpoints


### §9.1 Authentication

#### AUTH-01 · `POST /auth/login`

- **Purpose:** Obtain an access token
- **Permission:** Public
- **Input:** Body: `LoginRequest {business_id, username, password}`
- **Output:** 200 `{access_token, token_type:"Bearer", expires_in, user: User}`
- **Validation:** All required; user active; rate limit 5 failures / 15 min
- **Errors:** 401 INVALID_CREDENTIALS (same for unknown user, wrong password, inactive), 422, 429

#### AUTH-02 · `GET /auth/me`

- **Purpose:** Return the caller, roles and permissions
- **Permission:** Any signed-in user
- **Input:** None
- **Output:** 200 `User` plus `permissions: string[]`
- **Validation:** Valid token
- **Errors:** 401

#### AUTH-03 · `POST /auth/change-password`

- **Purpose:** Let a user change their own password
- **Permission:** Any signed-in user
- **Input:** `{current_password, new_password}`
- **Output:** 204; all earlier tokens stop working
- **Validation:** Current password correct; new one ≥ 10 characters and different
- **Errors:** 401, 422 (`current_password` incorrect), 429


### §9.2 Organization: business

#### BIZ-01 · `GET /business`

- **Purpose:** Read the caller’s business profile
- **Permission:** org.read
- **Input:** None
- **Output:** 200 `Business`
- **Validation:** —
- **Errors:** 401, 403

#### BIZ-02 · `PATCH /business`

- **Purpose:** Update the business profile
- **Permission:** business.write
- **Input:** `{name?, business_type?, currency_code?, expected_updated_at}`
- **Output:** 200 `Business`
- **Validation:** Name non-empty; currency is ISO 4217; currency cannot change once any price or cost is non-zero
- **Errors:** 403, 409 STALE_RESOURCE / IN_USE, 422


### §9.3 Organization: branches and warehouses

#### BR-01 · `GET /branches`

- **Purpose:** List branches
- **Permission:** org.read
- **Input:** Query: `is_active`, `q`, `limit`, `cursor`, `sort` (name, created_at)
- **Output:** 200 `Page<Branch>`
- **Validation:** Allowlisted parameters; `limit` 1–200
- **Errors:** 400, 401, 403

#### BR-02 · `POST /branches`

- **Purpose:** Create a record in branches
- **Permission:** org.write
- **Input:** `{id, name, address?}`
- **Output:** 201 `Branch`; 200 on identical replay
- **Validation:** Name non-empty and unique in business
- **Errors:** 401, 403, 409 DUPLICATE / ID_CONFLICT, 422

#### BR-03 · `GET /branches/{id}`

- **Purpose:** Read one record from branches
- **Permission:** org.read
- **Input:** Path `id`
- **Output:** 200 `Branch`
- **Validation:** Record belongs to caller’s business
- **Errors:** 401, 403, 404

#### BR-04 · `PATCH /branches/{id}`

- **Purpose:** Edit or deactivate a record in branches
- **Permission:** org.write
- **Input:** `{name?, address?, is_active?, expected_updated_at}`
- **Output:** 200 `Branch`
- **Validation:** Deactivate only if no active warehouse
- **Errors:** 401, 403, 404, 409 STALE_RESOURCE / DUPLICATE / IN_USE, 422

#### WH-01 · `GET /warehouses`

- **Purpose:** List warehouses
- **Permission:** org.read
- **Input:** Query: `branch_id`, `is_active`, `q`, `limit`, `cursor`, `sort` (name, created_at)
- **Output:** 200 `Page<Warehouse>`
- **Validation:** Allowlisted parameters; `limit` 1–200
- **Errors:** 400, 401, 403

#### WH-02 · `POST /warehouses`

- **Purpose:** Create a record in warehouses
- **Permission:** org.write
- **Input:** `{id, branch_id, name, code?}`
- **Output:** 201 `Warehouse`; 200 on identical replay
- **Validation:** Active branch of same business; name and code unique in branch
- **Errors:** 401, 403, 409 DUPLICATE / ID_CONFLICT, 422

#### WH-03 · `GET /warehouses/{id}`

- **Purpose:** Read one record from warehouses
- **Permission:** org.read
- **Input:** Path `id`
- **Output:** 200 `Warehouse`
- **Validation:** Record belongs to caller’s business
- **Errors:** 401, 403, 404

#### WH-04 · `PATCH /warehouses/{id}`

- **Purpose:** Edit or deactivate a record in warehouses
- **Permission:** org.write
- **Input:** `{name?, code?, is_active?, expected_updated_at}`
- **Output:** 200 `Warehouse`
- **Validation:** Deactivate only with zero stock, no open count, no draft referencing it; branch cannot change
- **Errors:** 401, 403, 404, 409 STALE_RESOURCE / DUPLICATE / IN_USE, 422


### §9.4 Catalog: categories and units

#### CAT-01 · `GET /categories`

- **Purpose:** List categories
- **Permission:** catalog.read
- **Input:** Query: `parent_id`, `is_active`, `q`, `limit`, `cursor`, `sort` (name, created_at)
- **Output:** 200 `Page<Category>`
- **Validation:** Allowlisted parameters; `limit` 1–200
- **Errors:** 400, 401, 403

#### CAT-02 · `POST /categories`

- **Purpose:** Create a record in categories
- **Permission:** catalog.write
- **Input:** `{id, name, parent_id?, description?}`
- **Output:** 201 `Category`; 200 on identical replay
- **Validation:** Parent in same business; name unique among siblings including roots
- **Errors:** 401, 403, 409 DUPLICATE / ID_CONFLICT, 422

#### CAT-03 · `GET /categories/{id}`

- **Purpose:** Read one record from categories
- **Permission:** catalog.read
- **Input:** Path `id`
- **Output:** 200 `Category`
- **Validation:** Record belongs to caller’s business
- **Errors:** 401, 403, 404

#### CAT-04 · `PATCH /categories/{id}`

- **Purpose:** Edit or deactivate a record in categories
- **Permission:** catalog.write
- **Input:** `{name?, parent_id?, description?, is_active?, expected_updated_at}`
- **Output:** 200 `Category`
- **Validation:** No self or descendant as parent; same uniqueness rule
- **Errors:** 401, 403, 404, 409 STALE_RESOURCE / DUPLICATE, 422

#### UNIT-01 · `GET /units`

- **Purpose:** List units
- **Permission:** catalog.read
- **Input:** Query: `q`, `limit`, `cursor`, `sort` (name)
- **Output:** 200 `Page<Unit>`
- **Validation:** Allowlisted parameters; `limit` 1–200
- **Errors:** 400, 401, 403

#### UNIT-02 · `POST /units`

- **Purpose:** Create a record in units
- **Permission:** catalog.write
- **Input:** `{id, name, abbreviation}`
- **Output:** 201 `Unit`; 200 on identical replay
- **Validation:** Name and abbreviation unique in business
- **Errors:** 401, 403, 409 DUPLICATE / ID_CONFLICT, 422

#### UNIT-03 · `GET /units/{id}`

- **Purpose:** Read one record from units
- **Permission:** catalog.read
- **Input:** Path `id`
- **Output:** 200 `Unit`
- **Validation:** Record belongs to caller’s business
- **Errors:** 401, 403, 404

#### UNIT-04 · `PATCH /units/{id}`

- **Purpose:** Edit or deactivate a record in units
- **Permission:** catalog.write
- **Input:** `{name?, abbreviation?, expected_updated_at}`
- **Output:** 200 `Unit`
- **Validation:** Same; renaming changes how history displays
- **Errors:** 401, 403, 404, 409 STALE_RESOURCE / DUPLICATE, 422


### §9.5 Catalog: products and variants

#### PRD-01 · `GET /products`

- **Purpose:** List products
- **Permission:** catalog.read
- **Input:** Query: `category_id`, `is_active`, `q` (name or SKU), `limit`, `cursor`, `sort` (name, created_at)
- **Output:** 200 `Page<Product>`
- **Validation:** Allowlisted parameters; `limit` 1–200
- **Errors:** 400, 401, 403

#### PRD-02 · `POST /products`

- **Purpose:** Create a record in products
- **Permission:** catalog.write
- **Input:** `ProductCreate {id, name, category_id?, description?, base_unit_id, tracking_type, variants: VariantInput[1..]}`
- **Output:** 201 `Product`; 200 on identical replay
- **Validation:** `tracking_type` is `simple` or `variant`; `simple` has exactly one variant; exactly one default; references in same business; created atomically
- **Errors:** 401, 403, 409 DUPLICATE / ID_CONFLICT, 422 (incl. UNSUPPORTED_TRACKING_TYPE)

#### PRD-03 · `GET /products/{id}`

- **Purpose:** Read one record from products
- **Permission:** catalog.read
- **Input:** Path `id`
- **Output:** 200 `Product`
- **Validation:** Record belongs to caller’s business
- **Errors:** 401, 403, 404

#### PRD-04 · `PATCH /products/{id}`

- **Purpose:** Edit or deactivate a record in products
- **Permission:** catalog.write
- **Input:** `{name?, category_id?, description?, base_unit_id?, tracking_type?, is_active?, expected_updated_at}`
- **Output:** 200 `Product`
- **Validation:** Base unit and tracking type are fixed once any document line exists for the product
- **Errors:** 401, 403, 404, 409 STALE_RESOURCE / IN_USE, 422

#### PRD-05 · `DELETE /products/{id}`

- **Purpose:** Soft delete a product (sets `deleted_at`, deactivates it and its variants)
- **Permission:** catalog.write
- **Input:** Path `id`
- **Output:** 204 (also if already deleted)
- **Validation:** Zero stock in every warehouse; not on a draft document, open count or open order
- **Errors:** 401, 403, 404, 409 IN_USE

#### VAR-01 · `GET /products/{id}/variants`

- **Purpose:** List a product’s variants
- **Permission:** catalog.read
- **Input:** Path `id`; `is_active`, `limit`, `cursor`
- **Output:** 200 `Page<Variant>`
- **Validation:** Product in business
- **Errors:** 401, 403, 404

#### VAR-02 · `POST /products/{id}/variants`

- **Purpose:** Add a variant
- **Permission:** catalog.write
- **Input:** `VariantInput`
- **Output:** 201 `Variant`; 200 replay
- **Validation:** Product tracking is `variant`; SKU unique within product; prices are integers ≥ 0
- **Errors:** 401, 403, 404, 409 DUPLICATE / ID_CONFLICT, 422

#### VAR-03 · `GET /variants/{id}`

- **Purpose:** Read a variant with barcodes
- **Permission:** catalog.read
- **Input:** Path `id`
- **Output:** 200 `Variant`
- **Validation:** In business
- **Errors:** 401, 403, 404

#### VAR-04 · `PATCH /variants/{id}`

- **Purpose:** Edit, deactivate or make default
- **Permission:** catalog.write
- **Input:** `{sku?, name?, cost_price_minor?, selling_price_minor?, is_default?: true, is_active?, expected_updated_at}`
- **Output:** 200 `Variant`
- **Validation:** Switching default clears the old one in the same transaction; default cannot be deactivated; deactivation needs zero stock
- **Errors:** 401, 403, 404, 409 STALE_RESOURCE / DUPLICATE / IN_USE, 422


### §9.6 Catalog: barcodes and unit conversions

#### BC-01 · `GET /barcodes/lookup`

- **Purpose:** Resolve a scanned code to a variant and unit
- **Permission:** catalog.read
- **Input:** Query `code`
- **Output:** 200 `{barcode: Barcode, variant: Variant, product: Product}`
- **Validation:** Result limited to caller’s business
- **Errors:** 401, 403, 404, 422

#### BC-02 · `POST /variants/{id}/barcodes`

- **Purpose:** Attach a barcode
- **Permission:** catalog.write
- **Input:** `{id, barcode, unit_id?, is_primary?}`
- **Output:** 201 `Barcode`; 200 replay
- **Validation:** Unit is base unit or has a conversion; setting primary clears others
- **Errors:** 401, 403, 404, 409 DUPLICATE / ID_CONFLICT, 422

#### BC-03 · `DELETE /barcodes/{id}`

- **Purpose:** Remove a barcode (no history refers to it)
- **Permission:** catalog.write
- **Input:** Path `id`
- **Output:** 204
- **Validation:** In business
- **Errors:** 401, 403, 404

#### UC-01 · `GET /variants/{id}/unit-conversions`

- **Purpose:** List conversions of a variant
- **Permission:** catalog.read
- **Input:** Path `id`
- **Output:** 200 `{items: UnitConversion[]}`
- **Validation:** In business
- **Errors:** 401, 403, 404

#### UC-02 · `PUT /variants/{id}/unit-conversions/{unit_id}`

- **Purpose:** Create or replace one conversion
- **Permission:** catalog.write
- **Input:** `{conversion_factor}`
- **Output:** 200 `UnitConversion`
- **Validation:** Factor > 0, at most 6 decimals; unit is not the base unit; past lines unaffected
- **Errors:** 401, 403, 404, 422

#### UC-03 · `DELETE /variants/{id}/unit-conversions/{unit_id}`

- **Purpose:** Remove a conversion
- **Permission:** catalog.write
- **Input:** Path ids
- **Output:** 204
- **Validation:** Not used by a barcode, draft line or open order
- **Errors:** 401, 403, 404, 409 IN_USE


### §9.7 Suppliers

#### SUP-01 · `GET /suppliers`

- **Purpose:** List suppliers
- **Permission:** supplier.read
- **Input:** Query: `is_active`, `q`, `limit`, `cursor`, `sort` (name, created_at)
- **Output:** 200 `Page<Supplier>`
- **Validation:** Allowlisted parameters; `limit` 1–200
- **Errors:** 400, 401, 403

#### SUP-02 · `POST /suppliers`

- **Purpose:** Create a record in suppliers
- **Permission:** supplier.write
- **Input:** `{id, name, phone?, email?, address?, notes?}`
- **Output:** 201 `Supplier`; 200 on identical replay
- **Validation:** Name non-empty; email format if present
- **Errors:** 401, 403, 409 ID_CONFLICT, 422

#### SUP-03 · `GET /suppliers/{id}`

- **Purpose:** Read one record from suppliers
- **Permission:** supplier.read
- **Input:** Path `id`
- **Output:** 200 `Supplier`
- **Validation:** Record belongs to caller’s business
- **Errors:** 401, 403, 404

#### SUP-04 · `PATCH /suppliers/{id}`

- **Purpose:** Edit or deactivate a record in suppliers
- **Permission:** supplier.write
- **Input:** `{name?, phone?, email?, address?, notes?, is_active?, expected_updated_at}`
- **Output:** 200 `Supplier`
- **Validation:** Same field rules
- **Errors:** 401, 403, 404, 409 STALE_RESOURCE, 422

#### SUP-05 · `DELETE /suppliers/{id}`

- **Purpose:** Soft delete a supplier
- **Permission:** supplier.write
- **Input:** Path `id`
- **Output:** 204 (also if already deleted)
- **Validation:** No draft receipt or open purchase order
- **Errors:** 401, 403, 404, 409 IN_USE


### §9.8 Inventory transactions

Type rules are in SD §8.1. `stock_count_adjustment` cannot be created, edited or posted through these endpoints.

#### TX-01 · `GET /inventory-transactions`

- **Purpose:** List stock documents
- **Permission:** inventory.read
- **Input:** Query: `type`, `status`, `warehouse_id` (either side), `supplier_id`, `variant_id`, `from`, `to`, `q` (number), `limit`, `cursor`, `sort` (transaction_date, created_at)
- **Output:** 200 `Page<TransactionSummary>`
- **Validation:** `from` ≤ `to`
- **Errors:** 400, 401, 403

#### TX-02 · `POST /inventory-transactions`

- **Purpose:** Create a draft
- **Permission:** inventory.draft (+ inventory.adjust for opening balance and adjustment)
- **Input:** `TransactionInput`
- **Output:** 201 `Transaction`; 200 replay
- **Validation:** Type rules; 1–500 lines; active same-business references; quantity > 0; unit is base or has a conversion; variant product not deleted; date not in the future
- **Errors:** 401, 403, 409 DUPLICATE / ID_CONFLICT, 422

#### TX-03 · `GET /inventory-transactions/{id}`

- **Purpose:** Read a document with lines
- **Permission:** inventory.read
- **Input:** Path `id`
- **Output:** 200 `Transaction`
- **Validation:** In business
- **Errors:** 401, 403, 404

#### TX-04 · `PATCH /inventory-transactions/{id}`

- **Purpose:** Edit a draft; `items`, if sent, replaces all lines
- **Permission:** inventory.draft (+ inventory.adjust where TX-02 needs it)
- **Input:** Partial `TransactionInput` without `id` and `type`, plus `expected_updated_at`
- **Output:** 200 `Transaction`
- **Validation:** Status `draft`; same rules as TX-02
- **Errors:** 401, 403, 404, 409 INVALID_STATE / STALE_RESOURCE, 422

#### TX-05 · `POST /inventory-transactions/{id}/post`

- **Purpose:** Apply the document to stock
- **Permission:** inventory.post (+ inventory.adjust where TX-02 needs it)
- **Input:** `{expected_updated_at}`
- **Output:** 200 `Transaction` (posted); 200 unchanged if already posted
- **Validation:** Status `draft`; all TX-02 rules rechecked; opening balance only where no movement exists; enough stock for summed outbound lines
- **Errors:** 401, 403, 404, 409 INVALID_STATE / STALE_RESOURCE / INSUFFICIENT_STOCK / OPENING_BALANCE_EXISTS, 422, 503

#### TX-06 · `POST /inventory-transactions/{id}/cancel`

- **Purpose:** Cancel a draft
- **Permission:** inventory.draft
- **Input:** None
- **Output:** 200 `Transaction`; 200 if already cancelled
- **Validation:** Status `draft`
- **Errors:** 401, 403, 404, 409 INVALID_STATE

#### TX-07 · `POST /inventory-transactions/{id}/reverse`

- **Purpose:** Create and post the opposite document
- **Permission:** inventory.reverse
- **Input:** `{notes, transaction_date?}`
- **Output:** 201 new `Transaction`; 200 if already reversed
- **Validation:** Original `posted`; `notes` required; enough stock; inactive references allowed
- **Errors:** 401, 403, 404, 409 INVALID_STATE / INSUFFICIENT_STOCK, 422, 503


### §9.9 Stock queries

Read only. There is no endpoint that writes movements or balances.

#### STK-01 · `GET /stock/balances`

- **Purpose:** Current quantity by warehouse and variant
- **Permission:** inventory.read
- **Input:** Query: `warehouse_id`, `branch_id`, `variant_id`, `product_id`, `category_id`, `include_zero` (default false), `limit`, `cursor`, `sort` (product_name, quantity)
- **Output:** 200 `Page<Balance>`
- **Validation:** Filters in business; a pair never moved has no row
- **Errors:** 400, 401, 403, 404

#### STK-02 · `GET /stock/movements`

- **Purpose:** Ledger history; a stock card when filtered to one warehouse and variant
- **Permission:** inventory.read
- **Input:** Query: `warehouse_id`, `variant_id`, `transaction_id`, `from`, `to` (posting time), `limit`, `cursor`, `sort` (created_at)
- **Output:** 200 `Page<Movement>`; `running_quantity` included only for one warehouse + variant in ascending order
- **Validation:** Filters in business
- **Errors:** 400, 401, 403, 404


### §9.10 Purchase orders

Receiving against an order is not offered (PC-02).

#### PO-01 · `GET /purchase-orders`

- **Purpose:** List orders
- **Permission:** po.read
- **Input:** `status`, `supplier_id`, `from`, `to`, `limit`, `cursor`, `sort` (order_date)
- **Output:** 200 `Page<PurchaseOrder>`
- **Validation:** Allowlist
- **Errors:** 400, 401, 403

#### PO-02 · `POST /purchase-orders`

- **Purpose:** Create a draft order
- **Permission:** po.write
- **Input:** `PurchaseOrderInput`
- **Output:** 201 `PurchaseOrder`; 200 replay
- **Validation:** Active supplier; 1–500 lines; quantity > 0; valid unit; `expected_date` ≥ `order_date`
- **Errors:** 401, 403, 409 DUPLICATE / ID_CONFLICT, 422

#### PO-03 · `GET /purchase-orders/{id}`

- **Purpose:** Read an order
- **Permission:** po.read
- **Input:** Path `id`
- **Output:** 200 `PurchaseOrder`
- **Validation:** In business
- **Errors:** 401, 403, 404

#### PO-04 · `PATCH /purchase-orders/{id}`

- **Purpose:** Edit a draft order; `items` replaces all lines
- **Permission:** po.write
- **Input:** Partial input plus `expected_updated_at`
- **Output:** 200 `PurchaseOrder`
- **Validation:** Status `draft`
- **Errors:** 401, 403, 404, 409 INVALID_STATE / STALE_RESOURCE, 422

#### PO-05 · `POST /purchase-orders/{id}/approve`

- **Purpose:** Approve an order
- **Permission:** po.approve
- **Input:** `{expected_updated_at}`
- **Output:** 200; unchanged if already approved
- **Validation:** Status `draft`; supplier and variants still active
- **Errors:** 401, 403, 404, 409 INVALID_STATE / STALE_RESOURCE, 422

#### PO-06 · `POST /purchase-orders/{id}/cancel`

- **Purpose:** Cancel a draft or approved order
- **Permission:** po.write (po.approve if approved)
- **Input:** None
- **Output:** 200; unchanged if already cancelled
- **Validation:** Status `draft` or `approved`
- **Errors:** 401, 403, 404, 409 INVALID_STATE


### §9.11 Stock counts

#### CNT-01 · `GET /stock-counts`

- **Purpose:** List counts
- **Permission:** count.read
- **Input:** `warehouse_id`, `status`, `from`, `to`, `limit`, `cursor`, `sort` (count_date)
- **Output:** 200 `Page<StockCount>`
- **Validation:** Allowlist
- **Errors:** 400, 401, 403

#### CNT-02 · `POST /stock-counts`

- **Purpose:** Create a draft count
- **Permission:** count.enter
- **Input:** `{id, warehouse_id, count_date, notes?}`
- **Output:** 201 `StockCount`; 200 replay
- **Validation:** Active warehouse; no other draft or counting count for it
- **Errors:** 401, 403, 409 COUNT_OPEN / ID_CONFLICT, 422

#### CNT-03 · `GET /stock-counts/{id}`

- **Purpose:** Read a count with lines
- **Permission:** count.read
- **Input:** Path `id`
- **Output:** 200 `StockCount` with items
- **Validation:** In business
- **Errors:** 401, 403, 404

#### CNT-04 · `PATCH /stock-counts/{id}`

- **Purpose:** Edit a draft count’s header
- **Permission:** count.enter
- **Input:** `{count_date?, notes?, expected_updated_at}`
- **Output:** 200 `StockCount`
- **Validation:** Status `draft` only
- **Errors:** 401, 403, 404, 409 INVALID_STATE / STALE_RESOURCE, 422

#### CNT-05 · `POST /stock-counts/{id}/start`

- **Purpose:** Snapshot system quantities and begin
- **Permission:** count.enter
- **Input:** `{variant_ids?}`; default is every variant with a balance row in the warehouse
- **Output:** 200 `StockCount`; unchanged if already counting
- **Validation:** Status `draft`; variants in business; at least one line; at most 5,000
- **Errors:** 401, 403, 404, 409 INVALID_STATE, 422

#### CNT-06 · `PUT /stock-counts/{id}/items`

- **Purpose:** Enter or restart counted lines
- **Permission:** count.enter
- **Input:** `{items:[{variant_id, counted_quantity: number|null, notes?, resnapshot?: bool}]}`; ≤ 500
- **Output:** 200 updated lines
- **Validation:** Status `counting`; counted ≥ 0; a variant not yet listed is added with a current snapshot; `resnapshot` replaces the line with a new one (new ID, snapshot and time)
- **Errors:** 401, 403, 404, 409 INVALID_STATE, 422

#### CNT-07 · `POST /stock-counts/{id}/complete`

- **Purpose:** Post differences and close
- **Permission:** count.complete
- **Input:** None
- **Output:** 200 `StockCount` with `adjustment_transaction_ids`; same if already completed
- **Validation:** Status `counting`; every line counted; no movement on a counted variant in this warehouse since its snapshot
- **Errors:** 401, 403, 404, 409 INVALID_STATE / COUNT_STALE, 422, 503

#### CNT-08 · `POST /stock-counts/{id}/cancel`

- **Purpose:** Cancel without stock effect
- **Permission:** count.enter
- **Input:** None
- **Output:** 200; unchanged if already cancelled
- **Validation:** Status `draft` or `counting`
- **Errors:** 401, 403, 404, 409 INVALID_STATE


### §9.12 Users and roles

#### USR-01 · `GET /users`

- **Purpose:** List users
- **Permission:** user.manage
- **Input:** `is_active`, `q`, `limit`, `cursor`, `sort` (username)
- **Output:** 200 `Page<User>`
- **Validation:** Allowlist
- **Errors:** 400, 401, 403

#### USR-02 · `POST /users`

- **Purpose:** Create a user
- **Permission:** user.manage
- **Input:** `{id, name, username, password, role_ids[]}`
- **Output:** 201 `User`; 200 replay (password not compared)
- **Validation:** Username unique in business; password ≥ 10; roles in business
- **Errors:** 401, 403, 409 DUPLICATE / ID_CONFLICT, 422

#### USR-03 · `GET /users/{id}`

- **Purpose:** Read a user
- **Permission:** user.manage
- **Input:** Path `id`
- **Output:** 200 `User`
- **Validation:** In business
- **Errors:** 401, 403, 404

#### USR-04 · `PATCH /users/{id}`

- **Purpose:** Rename or deactivate
- **Permission:** user.manage
- **Input:** `{name?, username?, is_active?, expected_updated_at}`
- **Output:** 200 `User`
- **Validation:** The last active owner cannot be deactivated
- **Errors:** 401, 403, 404, 409 STALE_RESOURCE / DUPLICATE / LAST_OWNER, 422

#### USR-05 · `PUT /users/{id}/roles`

- **Purpose:** Replace a user’s roles
- **Permission:** user.manage
- **Input:** `{role_ids[]}`
- **Output:** 200 `User`
- **Validation:** Roles in business; keep at least one active owner
- **Errors:** 401, 403, 404, 409 LAST_OWNER, 422

#### USR-06 · `POST /users/{id}/reset-password`

- **Purpose:** Set a new password for a user
- **Permission:** user.manage
- **Input:** `{new_password}`
- **Output:** 204
- **Validation:** ≥ 10 characters; user in business
- **Errors:** 401, 403, 404, 422

#### ROL-01 · `GET /roles`

- **Purpose:** List roles and their permissions
- **Permission:** user.manage
- **Input:** None
- **Output:** 200 `{items: Role[]}`
- **Validation:** —
- **Errors:** 401, 403


### §9.13 Settings and health

`app_settings` is global. Settings endpoints return 409 `SETTINGS_UNAVAILABLE` when more than one business exists (PC-10).

#### SET-01 · `GET /settings`

- **Purpose:** Read settings
- **Permission:** settings.manage
- **Input:** None
- **Output:** 200 `{items: Setting[]}`
- **Validation:** Single-business installation
- **Errors:** 401, 403, 409 SETTINGS_UNAVAILABLE

#### SET-02 · `PUT /settings/{key}`

- **Purpose:** Write one setting
- **Permission:** settings.manage
- **Input:** `{value: string}`
- **Output:** 200 `Setting`
- **Validation:** Key is in the server allowlist (empty until settings are defined); value ≤ 4 KB
- **Errors:** 401, 403, 404, 409 SETTINGS_UNAVAILABLE, 422

#### SYS-01 · `GET /health`

- **Purpose:** Liveness and database readiness
- **Permission:** Public
- **Input:** None
- **Output:** 200 `{status:"ok"}`; 503 otherwise
- **Validation:** Reveals no version or path detail
- **Errors:** 503

## §10. Critical operation sequences

Also in [docs/diagrams/sequence-diagrams.mmd](docs/diagrams/sequence-diagrams.mmd).

```mermaid
sequenceDiagram
    autonumber
    actor U as Client
    participant A as API
    participant S as Service
    participant D as SQLite
    Note over U,D: Login (AUTH-01)
    U->>A: POST /auth/login
    A->>D: Load user and roles
    A->>A: Verify password hash
    A-->>U: 200 token, or 401
    Note over U,D: Post a transaction (TX-05)
    U->>A: POST /inventory-transactions/{id}/post
    A->>S: Authenticate and authorize
    S->>D: BEGIN IMMEDIATE
    S->>D: Read header, lines, balances
    alt already posted
        S->>D: COMMIT
        A-->>U: 200 current document
    else invalid or insufficient stock
        S->>D: ROLLBACK
        A-->>U: 409 or 422
    else valid draft
        S->>D: UPDATE status to posted
        S->>D: INSERT stock_movements
        D->>D: Trigger updates stock_balances
        S->>D: COMMIT
        A-->>U: 200 posted document
    end
    Note over U,D: Complete a stock count (CNT-07)
    U->>A: POST /stock-counts/{id}/complete
    A->>S: Authorize count.complete
    S->>D: BEGIN IMMEDIATE
    S->>D: Check for movements since snapshot
    alt stale
        S->>D: ROLLBACK
        A-->>U: 409 COUNT_STALE
    else current
        S->>D: Create and post surplus and shortage adjustments
        S->>D: Mark count completed
        S->>D: COMMIT
        A-->>U: 200 completed
    end
    Note over U,D: Reverse a posted transaction (TX-07)
    U->>A: POST /inventory-transactions/{id}/reverse
    A->>S: Authorize inventory.reverse
    S->>D: BEGIN IMMEDIATE
    S->>D: Look up derived reversal ID
    alt already reversed
        S->>D: COMMIT
        A-->>U: 200 existing reversal
    else enough stock
        S->>D: Insert opposite document, post, insert movements
        S->>D: COMMIT
        A-->>U: 201 reversal
    else not enough stock
        S->>D: ROLLBACK
        A-->>U: 409 INSUFFICIENT_STOCK
    end
```

## §11. Deliberately not offered

| Not offered | Reason |
|---|---|
| Receive against a purchase order | No linking column (PC-02) |
| Batch or serial operations | No tables (PC-08) |
| Valuation reports | Costing method undecided (Q7) |
| Low-stock alerts | No reorder-level column |
| Sales, payments, customers | Not in the schema |
| Writing movements or balances directly | Breaks the ledger |
| Creating businesses or roles | Operator seeding (DB §15); roles are fixed (A3) |
| Logout or token refresh | Stateless tokens (ADR-008) |
