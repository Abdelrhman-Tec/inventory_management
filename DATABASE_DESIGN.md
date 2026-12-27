# Database Design: Inventory Management

Status: **Draft for engineering review.** The schema has not been modified. Labels **[V] [R] [A] [Q]** are defined in SD §1. Assumptions (A#) and open questions (Q#) are listed in SD §21–22.

**Source:** `inventory_management.db` (no `.dbml` was supplied, Q1). Sections §2–§7 describe the **existing** schema. All **proposed** changes are in §17 only.

## §1. Summary

- SQLite, `user_version = 1`, WAL mode. 22 tables, 160 columns, 40 foreign keys, 4 triggers, 1 partial unique index. All tables are empty.
- `integrity_check` returned `ok` and `foreign_key_check` returned no rows (trivially, with no data).
- Primary keys are `TEXT` except the composite key of `user_roles` and the `key` of `app_settings`. **[R]** Use UUIDv4 for client IDs, UUIDv5 for derived IDs (reversals, count adjustments) and UUIDv7 for count lines (SD §8.4).
- Strengths: restrictive deletes, positive-quantity checks, immutable ledger, trigger-kept balances.
- Main gaps: tenant isolation, posted-document immutability, actor tracking and order-to-receipt linking are not enforced or not modelled (§16).

## §2. Existing tables and columns [V]

"Null" shows whether NULL is allowed by the declaration.


### §2.1 `businesses`

Tenant root: company profile and default currency. Data owner: **Organization**. Business scope: is the tenant.

| Column | Type | Null | Default | Key / constraint | Note |
|---|---|---|---|---|---|
| `id` | TEXT | yes |  | PK |  |
| `name` | TEXT | no |  |  |  |
| `business_type` | TEXT | yes |  |  |  |
| `currency_code` | TEXT | no | `'EGP'` |  |  |
| `created_at` | INTEGER | no |  |  |  |
| `updated_at` | INTEGER | no |  |  |  |

### §2.2 `branches`

Physical or logical branch of a business. Data owner: **Organization**. Business scope: business_id.

| Column | Type | Null | Default | Key / constraint | Note |
|---|---|---|---|---|---|
| `id` | TEXT | yes |  | PK |  |
| `business_id` | TEXT | no |  | FK → businesses.id (RESTRICT) |  |
| `name` | TEXT | no |  |  |  |
| `address` | TEXT | yes |  |  |  |
| `is_active` | INTEGER | no | `1` | CHECK `is_active IN (0,1)` |  |
| `created_at` | INTEGER | no |  |  |  |
| `updated_at` | INTEGER | no |  |  |  |

Composite unique: (business_id, name).

### §2.3 `warehouses`

Stock-holding location inside a branch. Data owner: **Organization**. Business scope: branch → business.

| Column | Type | Null | Default | Key / constraint | Note |
|---|---|---|---|---|---|
| `id` | TEXT | yes |  | PK |  |
| `branch_id` | TEXT | no |  | FK → branches.id (RESTRICT) |  |
| `name` | TEXT | no |  |  |  |
| `code` | TEXT | yes |  |  |  |
| `is_active` | INTEGER | no | `1` | CHECK `is_active IN (0,1)` |  |
| `created_at` | INTEGER | no |  |  |  |
| `updated_at` | INTEGER | no |  |  |  |

Composite unique: (branch_id, code), (branch_id, name).

### §2.4 `categories`

Hierarchical product grouping. Data owner: **Catalog**. Business scope: business_id.

| Column | Type | Null | Default | Key / constraint | Note |
|---|---|---|---|---|---|
| `id` | TEXT | yes |  | PK |  |
| `business_id` | TEXT | no |  | FK → businesses.id (RESTRICT) |  |
| `parent_id` | TEXT | yes |  | FK → categories.id (RESTRICT) | Null for a root |
| `name` | TEXT | no |  |  |  |
| `description` | TEXT | yes |  |  |  |
| `is_active` | INTEGER | no | `1` | CHECK `is_active IN (0,1)` |  |
| `created_at` | INTEGER | no |  |  |  |
| `updated_at` | INTEGER | no |  |  |  |

Composite unique: (business_id, parent_id, name).

### §2.5 `units`

Units of measure. Data owner: **Catalog**. Business scope: business_id.

| Column | Type | Null | Default | Key / constraint | Note |
|---|---|---|---|---|---|
| `id` | TEXT | yes |  | PK |  |
| `business_id` | TEXT | no |  | FK → businesses.id (RESTRICT) |  |
| `name` | TEXT | no |  |  |  |
| `abbreviation` | TEXT | no |  |  |  |
| `created_at` | INTEGER | no |  |  |  |
| `updated_at` | INTEGER | no |  |  |  |

Composite unique: (business_id, abbreviation), (business_id, name).

### §2.6 `products`

Product definition, base unit and tracking type. Data owner: **Catalog**. Business scope: business_id.

| Column | Type | Null | Default | Key / constraint | Note |
|---|---|---|---|---|---|
| `id` | TEXT | yes |  | PK |  |
| `business_id` | TEXT | no |  | FK → businesses.id (RESTRICT) |  |
| `category_id` | TEXT | yes |  | FK → categories.id (RESTRICT) |  |
| `name` | TEXT | no |  |  |  |
| `description` | TEXT | yes |  |  |  |
| `base_unit_id` | TEXT | no |  | FK → units.id (RESTRICT) |  |
| `tracking_type` | TEXT | no | `'simple'` | CHECK `tracking_type IN ('simple','variant','batch','serial')` |  |
| `is_active` | INTEGER | no | `1` | CHECK `is_active IN (0,1)` |  |
| `created_at` | INTEGER | no |  |  |  |
| `updated_at` | INTEGER | no |  |  |  |
| `deleted_at` | INTEGER | yes |  |  | Soft delete |

### §2.7 `product_variants`

Stock-keeping item with prices. Data owner: **Catalog**. Business scope: product → business.

| Column | Type | Null | Default | Key / constraint | Note |
|---|---|---|---|---|---|
| `id` | TEXT | yes |  | PK |  |
| `product_id` | TEXT | no |  | FK → products.id (RESTRICT) |  |
| `sku` | TEXT | yes |  |  |  |
| `name` | TEXT | no | `'Default'` |  |  |
| `cost_price_minor` | INTEGER | no | `0` | CHECK `cost_price_minor >= 0` | Per base unit (A9) |
| `selling_price_minor` | INTEGER | no | `0` | CHECK `selling_price_minor >= 0` | Stored only; no sales module |
| `is_default` | INTEGER | no | `0` | CHECK `is_default IN (0,1)` |  |
| `is_active` | INTEGER | no | `1` | CHECK `is_active IN (0,1)` |  |
| `created_at` | INTEGER | no |  |  |  |
| `updated_at` | INTEGER | no |  |  |  |

Composite unique: (product_id, sku).

### §2.8 `product_barcodes`

Scannable codes for a variant, optionally per unit. Data owner: **Catalog**. Business scope: variant → product → business.

| Column | Type | Null | Default | Key / constraint | Note |
|---|---|---|---|---|---|
| `id` | TEXT | yes |  | PK |  |
| `variant_id` | TEXT | no |  | FK → product_variants.id (RESTRICT) |  |
| `barcode` | TEXT | no |  | UNIQUE |  |
| `unit_id` | TEXT | yes |  | FK → units.id (RESTRICT) | Null means base unit |
| `is_primary` | INTEGER | no | `0` | CHECK `is_primary IN (0,1)` |  |
| `created_at` | INTEGER | no |  |  |  |

### §2.9 `product_unit_conversions`

Factor from another unit to the base unit, per variant. Data owner: **Catalog**. Business scope: variant → product → business.

| Column | Type | Null | Default | Key / constraint | Note |
|---|---|---|---|---|---|
| `id` | TEXT | yes |  | PK |  |
| `variant_id` | TEXT | no |  | FK → product_variants.id (RESTRICT) |  |
| `unit_id` | TEXT | no |  | FK → units.id (RESTRICT) |  |
| `conversion_factor` | REAL | no |  | CHECK `conversion_factor > 0` |  |
| `created_at` | INTEGER | no |  |  |  |

Composite unique: (variant_id, unit_id).

### §2.10 `suppliers`

Vendors. Data owner: **Suppliers**. Business scope: business_id.

| Column | Type | Null | Default | Key / constraint | Note |
|---|---|---|---|---|---|
| `id` | TEXT | yes |  | PK |  |
| `business_id` | TEXT | no |  | FK → businesses.id (RESTRICT) |  |
| `name` | TEXT | no |  |  |  |
| `phone` | TEXT | yes |  |  |  |
| `email` | TEXT | yes |  |  |  |
| `address` | TEXT | yes |  |  |  |
| `notes` | TEXT | yes |  |  |  |
| `is_active` | INTEGER | no | `1` | CHECK `is_active IN (0,1)` |  |
| `created_at` | INTEGER | no |  |  |  |
| `updated_at` | INTEGER | no |  |  |  |
| `deleted_at` | INTEGER | yes |  |  | Soft delete |

### §2.11 `inventory_transactions`

Header of a stock document. Data owner: **Inventory**. Business scope: business_id.

| Column | Type | Null | Default | Key / constraint | Note |
|---|---|---|---|---|---|
| `id` | TEXT | yes |  | PK |  |
| `business_id` | TEXT | no |  | FK → businesses.id (RESTRICT) |  |
| `transaction_number` | TEXT | no |  |  |  |
| `type` | TEXT | no |  | CHECK `type IN ( 'opening_balance','purchase_receipt','stock_transfer', 'stock_adjustment','stock_count_adjustment','stock_issue' )` |  |
| `status` | TEXT | no | `'draft'` | CHECK `status IN ('draft','posted','cancelled')` |  |
| `source_warehouse_id` | TEXT | yes |  | FK → warehouses.id (RESTRICT) |  |
| `destination_warehouse_id` | TEXT | yes |  | FK → warehouses.id (RESTRICT) |  |
| `supplier_id` | TEXT | yes |  | FK → suppliers.id (RESTRICT) |  |
| `transaction_date` | INTEGER | no |  |  |  |
| `notes` | TEXT | yes |  |  |  |
| `created_at` | INTEGER | no |  |  |  |
| `updated_at` | INTEGER | no |  |  |  |
| `posted_at` | INTEGER | yes |  |  |  |

Composite unique: (business_id, transaction_number).

### §2.12 `inventory_transaction_items`

Lines of a stock document. Data owner: **Inventory**. Business scope: transaction → business.

| Column | Type | Null | Default | Key / constraint | Note |
|---|---|---|---|---|---|
| `id` | TEXT | yes |  | PK |  |
| `transaction_id` | TEXT | no |  | FK → inventory_transactions.id (RESTRICT) |  |
| `variant_id` | TEXT | no |  | FK → product_variants.id (RESTRICT) |  |
| `unit_id` | TEXT | no |  | FK → units.id (RESTRICT) |  |
| `quantity` | REAL | no |  | CHECK `quantity > 0` | In the entered unit |
| `base_quantity` | REAL | no |  | CHECK `base_quantity > 0` | Server computed, base unit |
| `unit_cost_minor` | INTEGER | no | `0` | CHECK `unit_cost_minor >= 0` | Per entered unit (A9) |
| `notes` | TEXT | yes |  |  |  |

### §2.13 `stock_movements`

Immutable signed ledger in base units. Data owner: **Stock**. Business scope: warehouse / transaction → business.

| Column | Type | Null | Default | Key / constraint | Note |
|---|---|---|---|---|---|
| `id` | TEXT | yes |  | PK |  |
| `transaction_id` | TEXT | no |  | FK → inventory_transactions.id (RESTRICT) |  |
| `transaction_item_id` | TEXT | no |  | FK → inventory_transaction_items.id (RESTRICT) |  |
| `warehouse_id` | TEXT | no |  | FK → warehouses.id (RESTRICT) |  |
| `variant_id` | TEXT | no |  | FK → product_variants.id (RESTRICT) |  |
| `quantity` | REAL | no |  | CHECK `quantity <> 0` | Signed, base unit |
| `unit_cost_minor` | INTEGER | no | `0` | CHECK `unit_cost_minor >= 0` | Per base unit (A9) |
| `created_at` | INTEGER | no |  |  |  |

### §2.14 `stock_balances`

Derived quantity per warehouse and variant. Data owner: **Stock (trigger)**. Business scope: warehouse → business.

| Column | Type | Null | Default | Key / constraint | Note |
|---|---|---|---|---|---|
| `id` | TEXT | yes |  | PK |  |
| `warehouse_id` | TEXT | no |  | FK → warehouses.id (RESTRICT) |  |
| `variant_id` | TEXT | no |  | FK → product_variants.id (RESTRICT) |  |
| `quantity` | REAL | no | `0` |  |  |
| `updated_at` | INTEGER | no |  |  |  |

Composite unique: (warehouse_id, variant_id).

### §2.15 `purchase_orders`

Order to a supplier. Data owner: **Purchasing**. Business scope: business_id.

| Column | Type | Null | Default | Key / constraint | Note |
|---|---|---|---|---|---|
| `id` | TEXT | yes |  | PK |  |
| `business_id` | TEXT | no |  | FK → businesses.id (RESTRICT) |  |
| `supplier_id` | TEXT | no |  | FK → suppliers.id (RESTRICT) |  |
| `order_number` | TEXT | no |  |  |  |
| `status` | TEXT | no | `'draft'` | CHECK `status IN ('draft','approved','partially_received','received','cancelled')` |  |
| `order_date` | INTEGER | no |  |  |  |
| `expected_date` | INTEGER | yes |  |  |  |
| `notes` | TEXT | yes |  |  |  |
| `created_at` | INTEGER | no |  |  |  |
| `updated_at` | INTEGER | no |  |  |  |

Composite unique: (business_id, order_number).

### §2.16 `purchase_order_items`

Order lines. Data owner: **Purchasing**. Business scope: order → business.

| Column | Type | Null | Default | Key / constraint | Note |
|---|---|---|---|---|---|
| `id` | TEXT | yes |  | PK |  |
| `purchase_order_id` | TEXT | no |  | FK → purchase_orders.id (RESTRICT) |  |
| `variant_id` | TEXT | no |  | FK → product_variants.id (RESTRICT) |  |
| `quantity` | REAL | no |  | CHECK `quantity > 0` | In unit_id; no base quantity stored |
| `unit_id` | TEXT | no |  | FK → units.id (RESTRICT) |  |
| `unit_cost_minor` | INTEGER | no | `0` | CHECK `unit_cost_minor >= 0` |  |

### §2.17 `stock_counts`

Physical count of one warehouse. Data owner: **Counting**. Business scope: business_id.

| Column | Type | Null | Default | Key / constraint | Note |
|---|---|---|---|---|---|
| `id` | TEXT | yes |  | PK |  |
| `business_id` | TEXT | no |  | FK → businesses.id (RESTRICT) |  |
| `warehouse_id` | TEXT | no |  | FK → warehouses.id (RESTRICT) |  |
| `count_number` | TEXT | no |  |  |  |
| `status` | TEXT | no | `'draft'` | CHECK `status IN ('draft','counting','completed','cancelled')` |  |
| `count_date` | INTEGER | no |  |  |  |
| `notes` | TEXT | yes |  |  |  |
| `created_at` | INTEGER | no |  |  |  |
| `updated_at` | INTEGER | no |  |  |  |

Composite unique: (business_id, count_number).

### §2.18 `stock_count_items`

Counted variants with snapshot, count and difference. Data owner: **Counting**. Business scope: count → business.

| Column | Type | Null | Default | Key / constraint | Note |
|---|---|---|---|---|---|
| `id` | TEXT | yes |  | PK |  |
| `stock_count_id` | TEXT | no |  | FK → stock_counts.id (RESTRICT) |  |
| `variant_id` | TEXT | no |  | FK → product_variants.id (RESTRICT) |  |
| `system_quantity` | REAL | no | `0` |  |  |
| `counted_quantity` | REAL | yes |  |  |  |
| `difference_quantity` | REAL | yes |  |  | counted − system |
| `notes` | TEXT | yes |  |  |  |

Composite unique: (stock_count_id, variant_id).

### §2.19 `users`

Login accounts. Data owner: **Identity**. Business scope: business_id.

| Column | Type | Null | Default | Key / constraint | Note |
|---|---|---|---|---|---|
| `id` | TEXT | yes |  | PK |  |
| `business_id` | TEXT | no |  | FK → businesses.id (RESTRICT) |  |
| `name` | TEXT | no |  |  |  |
| `username` | TEXT | no |  |  |  |
| `password_hash` | TEXT | no |  |  | Never returned by the API |
| `is_active` | INTEGER | no | `1` | CHECK `is_active IN (0,1)` |  |
| `created_at` | INTEGER | no |  |  |  |
| `updated_at` | INTEGER | no |  |  |  |

Composite unique: (business_id, username).

### §2.20 `roles`

Named roles per business. Data owner: **Identity**. Business scope: business_id.

| Column | Type | Null | Default | Key / constraint | Note |
|---|---|---|---|---|---|
| `id` | TEXT | yes |  | PK |  |
| `business_id` | TEXT | no |  | FK → businesses.id (RESTRICT) |  |
| `name` | TEXT | no |  |  |  |
| `created_at` | INTEGER | no |  |  |  |

Composite unique: (business_id, name).

### §2.21 `user_roles`

User to role assignment. Data owner: **Identity**. Business scope: user → business.

| Column | Type | Null | Default | Key / constraint | Note |
|---|---|---|---|---|---|
| `user_id` | TEXT | no |  | PK; FK → users.id (CASCADE) |  |
| `role_id` | TEXT | no |  | PK; FK → roles.id (CASCADE) |  |

### §2.22 `app_settings`

Key/value settings for the whole installation. Data owner: **Organization**. Business scope: **none (global)**.

| Column | Type | Null | Default | Key / constraint | Note |
|---|---|---|---|---|---|
| `key` | TEXT | yes |  | PK |  |
| `value` | TEXT | no |  |  |  |
| `updated_at` | INTEGER | no |  |  |  |

Note: SQLite permits NULL in a `TEXT PRIMARY KEY` unless `NOT NULL` is declared, so the "yes" shown against `id` columns is literal **[V]**. The application must always supply an ID.

## §3. Relationships and cardinality [V]

| # | Parent | Child (column) | Cardinality | On delete |
|---|---|---|---|---|
| 1 | businesses | branches (`business_id`) | 1 : 0..* | RESTRICT |
| 2 | branches | warehouses (`branch_id`) | 1 : 0..* | RESTRICT |
| 3 | categories | categories (`parent_id`) | 0..1 : 0..* | RESTRICT |
| 4 | businesses | categories (`business_id`) | 1 : 0..* | RESTRICT |
| 5 | businesses | units (`business_id`) | 1 : 0..* | RESTRICT |
| 6 | units | products (`base_unit_id`) | 1 : 0..* | RESTRICT |
| 7 | categories | products (`category_id`) | 0..1 : 0..* | RESTRICT |
| 8 | businesses | products (`business_id`) | 1 : 0..* | RESTRICT |
| 9 | products | product_variants (`product_id`) | 1 : 0..* | RESTRICT |
| 10 | units | product_barcodes (`unit_id`) | 0..1 : 0..* | RESTRICT |
| 11 | product_variants | product_barcodes (`variant_id`) | 1 : 0..* | RESTRICT |
| 12 | units | product_unit_conversions (`unit_id`) | 1 : 0..* | RESTRICT |
| 13 | product_variants | product_unit_conversions (`variant_id`) | 1 : 0..* | RESTRICT |
| 14 | businesses | suppliers (`business_id`) | 1 : 0..* | RESTRICT |
| 15 | suppliers | inventory_transactions (`supplier_id`) | 0..1 : 0..* | RESTRICT |
| 16 | warehouses | inventory_transactions (`destination_warehouse_id`) | 0..1 : 0..* | RESTRICT |
| 17 | warehouses | inventory_transactions (`source_warehouse_id`) | 0..1 : 0..* | RESTRICT |
| 18 | businesses | inventory_transactions (`business_id`) | 1 : 0..* | RESTRICT |
| 19 | units | inventory_transaction_items (`unit_id`) | 1 : 0..* | RESTRICT |
| 20 | product_variants | inventory_transaction_items (`variant_id`) | 1 : 0..* | RESTRICT |
| 21 | inventory_transactions | inventory_transaction_items (`transaction_id`) | 1 : 0..* | RESTRICT |
| 22 | product_variants | stock_movements (`variant_id`) | 1 : 0..* | RESTRICT |
| 23 | warehouses | stock_movements (`warehouse_id`) | 1 : 0..* | RESTRICT |
| 24 | inventory_transaction_items | stock_movements (`transaction_item_id`) | 1 : 0..* | RESTRICT |
| 25 | inventory_transactions | stock_movements (`transaction_id`) | 1 : 0..* | RESTRICT |
| 26 | product_variants | stock_balances (`variant_id`) | 1 : 0..* | RESTRICT |
| 27 | warehouses | stock_balances (`warehouse_id`) | 1 : 0..* | RESTRICT |
| 28 | suppliers | purchase_orders (`supplier_id`) | 1 : 0..* | RESTRICT |
| 29 | businesses | purchase_orders (`business_id`) | 1 : 0..* | RESTRICT |
| 30 | units | purchase_order_items (`unit_id`) | 1 : 0..* | RESTRICT |
| 31 | product_variants | purchase_order_items (`variant_id`) | 1 : 0..* | RESTRICT |
| 32 | purchase_orders | purchase_order_items (`purchase_order_id`) | 1 : 0..* | RESTRICT |
| 33 | warehouses | stock_counts (`warehouse_id`) | 1 : 0..* | RESTRICT |
| 34 | businesses | stock_counts (`business_id`) | 1 : 0..* | RESTRICT |
| 35 | product_variants | stock_count_items (`variant_id`) | 1 : 0..* | RESTRICT |
| 36 | stock_counts | stock_count_items (`stock_count_id`) | 1 : 0..* | RESTRICT |
| 37 | businesses | users (`business_id`) | 1 : 0..* | RESTRICT |
| 38 | businesses | roles (`business_id`) | 1 : 0..* | RESTRICT |
| 39 | roles | user_roles (`role_id`) | 1 : 0..* | CASCADE |
| 40 | users | user_roles (`user_id`) | 1 : 0..* | CASCADE |

`users` and `roles` form a many-to-many relationship through `user_roles`. `app_settings` has no relationships.

## §4. ERD [V]

Also in [docs/diagrams/er-diagram.mmd](docs/diagrams/er-diagram.mmd).

```mermaid
erDiagram
    businesses ||--o{ branches : "business_id"
    branches ||--o{ warehouses : "branch_id"
    categories |o--o{ categories : "parent_id"
    businesses ||--o{ categories : "business_id"
    businesses ||--o{ units : "business_id"
    units ||--o{ products : "base_unit_id"
    categories |o--o{ products : "category_id"
    businesses ||--o{ products : "business_id"
    products ||--o{ product_variants : "product_id"
    units |o--o{ product_barcodes : "unit_id"
    product_variants ||--o{ product_barcodes : "variant_id"
    units ||--o{ product_unit_conversions : "unit_id"
    product_variants ||--o{ product_unit_conversions : "variant_id"
    businesses ||--o{ suppliers : "business_id"
    suppliers |o--o{ inventory_transactions : "supplier_id"
    warehouses |o--o{ inventory_transactions : "destination_warehouse_id"
    warehouses |o--o{ inventory_transactions : "source_warehouse_id"
    businesses ||--o{ inventory_transactions : "business_id"
    units ||--o{ inventory_transaction_items : "unit_id"
    product_variants ||--o{ inventory_transaction_items : "variant_id"
    inventory_transactions ||--o{ inventory_transaction_items : "transaction_id"
    product_variants ||--o{ stock_movements : "variant_id"
    warehouses ||--o{ stock_movements : "warehouse_id"
    inventory_transaction_items ||--o{ stock_movements : "transaction_item_id"
    inventory_transactions ||--o{ stock_movements : "transaction_id"
    product_variants ||--o{ stock_balances : "variant_id"
    warehouses ||--o{ stock_balances : "warehouse_id"
    suppliers ||--o{ purchase_orders : "supplier_id"
    businesses ||--o{ purchase_orders : "business_id"
    units ||--o{ purchase_order_items : "unit_id"
    product_variants ||--o{ purchase_order_items : "variant_id"
    purchase_orders ||--o{ purchase_order_items : "purchase_order_id"
    warehouses ||--o{ stock_counts : "warehouse_id"
    businesses ||--o{ stock_counts : "business_id"
    product_variants ||--o{ stock_count_items : "variant_id"
    stock_counts ||--o{ stock_count_items : "stock_count_id"
    businesses ||--o{ users : "business_id"
    businesses ||--o{ roles : "business_id"
    roles ||--o{ user_roles : "role_id"
    users ||--o{ user_roles : "user_id"
    businesses {
        TEXT id PK
        TEXT name
        TEXT business_type
        TEXT currency_code
        INTEGER created_at
        INTEGER updated_at
    }
    branches {
        TEXT id PK
        TEXT business_id FK
        TEXT name
        TEXT address
        INTEGER is_active
        INTEGER created_at
        INTEGER updated_at
    }
    warehouses {
        TEXT id PK
        TEXT branch_id FK
        TEXT name
        TEXT code
        INTEGER is_active
        INTEGER created_at
        INTEGER updated_at
    }
    categories {
        TEXT id PK
        TEXT business_id FK
        TEXT parent_id FK
        TEXT name
        TEXT description
        INTEGER is_active
        INTEGER created_at
        INTEGER updated_at
    }
    units {
        TEXT id PK
        TEXT business_id FK
        TEXT name
        TEXT abbreviation
        INTEGER created_at
        INTEGER updated_at
    }
    products {
        TEXT id PK
        TEXT business_id FK
        TEXT category_id FK
        TEXT name
        TEXT description
        TEXT base_unit_id FK
        TEXT tracking_type
        INTEGER is_active
        INTEGER created_at
        INTEGER updated_at
        INTEGER deleted_at
    }
    product_variants {
        TEXT id PK
        TEXT product_id FK
        TEXT sku
        TEXT name
        INTEGER cost_price_minor
        INTEGER selling_price_minor
        INTEGER is_default
        INTEGER is_active
        INTEGER created_at
        INTEGER updated_at
    }
    product_barcodes {
        TEXT id PK
        TEXT variant_id FK
        TEXT barcode UK
        TEXT unit_id FK
        INTEGER is_primary
        INTEGER created_at
    }
    product_unit_conversions {
        TEXT id PK
        TEXT variant_id FK
        TEXT unit_id FK
        REAL conversion_factor
        INTEGER created_at
    }
    suppliers {
        TEXT id PK
        TEXT business_id FK
        TEXT name
        TEXT phone
        TEXT email
        TEXT address
        TEXT notes
        INTEGER is_active
        INTEGER created_at
        INTEGER updated_at
        INTEGER deleted_at
    }
    inventory_transactions {
        TEXT id PK
        TEXT business_id FK
        TEXT transaction_number
        TEXT type
        TEXT status
        TEXT source_warehouse_id FK
        TEXT destination_warehouse_id FK
        TEXT supplier_id FK
        INTEGER transaction_date
        TEXT notes
        INTEGER created_at
        INTEGER updated_at
        INTEGER posted_at
    }
    inventory_transaction_items {
        TEXT id PK
        TEXT transaction_id FK
        TEXT variant_id FK
        TEXT unit_id FK
        REAL quantity
        REAL base_quantity
        INTEGER unit_cost_minor
        TEXT notes
    }
    stock_movements {
        TEXT id PK
        TEXT transaction_id FK
        TEXT transaction_item_id FK
        TEXT warehouse_id FK
        TEXT variant_id FK
        REAL quantity
        INTEGER unit_cost_minor
        INTEGER created_at
    }
    stock_balances {
        TEXT id PK
        TEXT warehouse_id FK
        TEXT variant_id FK
        REAL quantity
        INTEGER updated_at
    }
    purchase_orders {
        TEXT id PK
        TEXT business_id FK
        TEXT supplier_id FK
        TEXT order_number
        TEXT status
        INTEGER order_date
        INTEGER expected_date
        TEXT notes
        INTEGER created_at
        INTEGER updated_at
    }
    purchase_order_items {
        TEXT id PK
        TEXT purchase_order_id FK
        TEXT variant_id FK
        REAL quantity
        TEXT unit_id FK
        INTEGER unit_cost_minor
    }
    stock_counts {
        TEXT id PK
        TEXT business_id FK
        TEXT warehouse_id FK
        TEXT count_number
        TEXT status
        INTEGER count_date
        TEXT notes
        INTEGER created_at
        INTEGER updated_at
    }
    stock_count_items {
        TEXT id PK
        TEXT stock_count_id FK
        TEXT variant_id FK
        REAL system_quantity
        REAL counted_quantity
        REAL difference_quantity
        TEXT notes
    }
    users {
        TEXT id PK
        TEXT business_id FK
        TEXT name
        TEXT username
        TEXT password_hash
        INTEGER is_active
        INTEGER created_at
        INTEGER updated_at
    }
    roles {
        TEXT id PK
        TEXT business_id FK
        TEXT name
        INTEGER created_at
    }
    user_roles {
        TEXT user_id PK, FK
        TEXT role_id PK, FK
    }
    app_settings {
        TEXT key PK
        TEXT value
        INTEGER updated_at
    }
```

## §5. Triggers [V]

| Trigger | Fires | Effect |
|---|---|---|
| `trg_stock_movements_require_posted` | before movement insert | Rejects if the parent transaction status is not `posted` |
| `trg_stock_movements_insert_balance` | after movement insert | Upserts `stock_balances`, adding the quantity |
| `trg_stock_movements_no_update` | before movement update | Always rejects |
| `trg_stock_movements_no_delete` | before movement delete | Always rejects (see §11 for the `REPLACE` bypass) |

## §6. Existing indexes [V]

Primary keys and unique constraints also create automatic indexes.

| Index | Table | Columns | Note |
|---|---|---|---|
| `ix_branches_business` | branches | business_id |  |
| `ix_warehouses_branch` | warehouses | branch_id |  |
| `ix_categories_business_parent` | categories | business_id, parent_id |  |
| `ix_products_name` | products | name |  |
| `ix_products_business_category` | products | business_id, category_id |  |
| `ix_variants_product` | product_variants | product_id |  |
| `ux_product_variant_default` | product_variants | product_id | unique, partial: `is_default = 1` |
| `ix_barcodes_variant` | product_barcodes | variant_id |  |
| `ix_suppliers_business_name` | suppliers | business_id, name |  |
| `ix_transactions_status` | inventory_transactions | status |  |
| `ix_transactions_business_date` | inventory_transactions | business_id, transaction_date |  |
| `ix_transaction_items_transaction` | inventory_transaction_items | transaction_id |  |
| `ix_movements_transaction` | stock_movements | transaction_id |  |
| `ix_movements_warehouse_variant_date` | stock_movements | warehouse_id, variant_id, created_at |  |
| `ix_balances_variant` | stock_balances | variant_id |  |
| `ix_purchase_orders_supplier_date` | purchase_orders | supplier_id, order_date |  |
| `ix_purchase_order_items_order` | purchase_order_items | purchase_order_id |  |
| `ix_stock_counts_warehouse_date` | stock_counts | warehouse_id, count_date |  |
| `ix_stock_count_items_count` | stock_count_items | stock_count_id |  |

## §7. Referential integrity

- All foreign keys use `ON DELETE RESTRICT`, except both keys of `user_roles`, which use `CASCADE` **[V]**.
- SQLite enforces foreign keys **only** when `PRAGMA foreign_keys=ON` is set on each connection. It is off by default **[V]**.
- Foreign keys check existence, not ownership. A product in one business can use another business's unit **[V]**. The application must check ownership on every write.
- Nothing checks that a movement's variant, transaction and line item agree with each other **[V: schema]**.
- Catalog, organization and supplier rows are deactivated or soft deleted, never hard deleted **[R]**.

## §8. Constraint and index recommendations [R]

These foreign key columns have no index that starts with them:

| Table | Column | Add when |
|---|---|---|
| categories | `parent_id` | Only if a query plan shows a need |
| products | `base_unit_id` | Only if a query plan shows a need |
| products | `category_id` | Only if a query plan shows a need |
| product_barcodes | `unit_id` | Only if a query plan shows a need |
| product_unit_conversions | `unit_id` | Only if a query plan shows a need |
| inventory_transactions | `supplier_id` | Supplier filter |
| inventory_transactions | `destination_warehouse_id` | Warehouse filter |
| inventory_transactions | `source_warehouse_id` | Warehouse filter |
| inventory_transaction_items | `unit_id` | Only if a query plan shows a need |
| inventory_transaction_items | `variant_id` | Variant history and "has movements" checks |
| stock_movements | `variant_id` | Movement queries by variant |
| stock_movements | `transaction_item_id` | Line-level tracing |
| purchase_order_items | `unit_id` | Only if a query plan shows a need |
| purchase_order_items | `variant_id` | Only if a query plan shows a need |
| stock_count_items | `variant_id` | Only if a query plan shows a need |
| user_roles | `role_id` | Only if a query plan shows a need |

Adding an index is a schema change and needs approval (PC-09). Also: `ix_stock_count_items_count`, `ix_variants_product`, `ix_branches_business` and `ix_warehouses_branch` appear to duplicate the leading column of a unique index **[R: review, low priority]**.

Rules the application must enforce because no constraint does:

| Rule | Reason [V] |
|---|---|
| Unique root category name per business | `UNIQUE(business_id, parent_id, name)` treats NULL parents as distinct |
| No category cycle, including self-parent | Allowed by schema |
| SKU rules for variants without SKU | Several NULL SKUs per product are allowed |
| Transfer source differs from destination | Allowed by schema |
| Warehouse and supplier fields match the transaction type | No constraint (SD §8.1) |
| `base_quantity` matches `quantity` × factor | No constraint |
| One business per reference graph | §7 |
| `difference_quantity = counted − system` | No constraint |
| At most one barcode per variant with `is_primary = 1` | No constraint |

## §9. Normalization and data ownership

| Observation | Assessment |
|---|---|
| Most tables are in 3NF | Attributes depend on the key |
| `stock_balances` duplicates the ledger | Deliberate cache, maintained by trigger |
| `stock_movements.transaction_id`, `variant_id` repeat facts reachable through `transaction_item_id` | Deliberate for query speed; consistency is the application's job |
| `business_id` on documents also implied by warehouse or supplier | Useful for scoping; can disagree |
| `base_quantity` and `difference_quantity` are derived | `base_quantity` rightly freezes the factor at entry time; difference is convenience |
| Barcode `unit_id` independent of conversions | A barcode can name a unit with no conversion; reject in application |

Each table has one owning module (§2, SD §6). Others read through that module's service.

## §10. Transaction strategy [R]

Set on every connection:

```sql
PRAGMA foreign_keys = ON;
PRAGMA recursive_triggers = ON;
PRAGMA busy_timeout = 5000;
PRAGMA journal_mode = WAL;      -- already set on this file
PRAGMA synchronous = FULL;
```

Writes use `BEGIN IMMEDIATE`, so checks and writes happen under one write lock. Boundaries are listed in SD §13.

Posting order:

1. Read the header; if already `posted`, return it.
2. Validate lines, ownership, type rules and tracking type.
3. Sum outbound `base_quantity` per (source warehouse, variant) and compare with balances.
4. `UPDATE inventory_transactions SET status='posted', posted_at=?, updated_at=? WHERE id=? AND status='draft'`; require one affected row.
5. Insert movements in line order; a transfer inserts the outbound then the inbound row.
6. Commit.

## §11. Concurrency control [R]

- SQLite serializes writers; `BEGIN IMMEDIATE` removes the check-then-write race on balances.
- Editing uses optimistic concurrency: the client sends `expected_updated_at`; a mismatch returns 409. Set `updated_at = max(now, previous + 1)` so it always advances.
- Unique constraints settle races on numbers, names and barcodes; map violations to 409.
- **`REPLACE` hazard [V].** With default settings, `INSERT OR REPLACE` on an existing movement ID removes the old row without firing the delete trigger, then fires the balance trigger again. In testing, one movement of 5 remained in the ledger while the balance read 10. With `recursive_triggers=ON` the statement is rejected. Set the pragma **and** forbid `REPLACE` in repository code.

## §12. Inventory ledger and stock calculation [R]

- `on_hand(warehouse, variant) = Σ stock_movements.quantity`, which `stock_balances.quantity` caches. No balance row means zero.
- `base_quantity = round(quantity × factor, 6)`, factor 1 for the base unit (A5). A conversion row for the base unit itself is rejected. Result must be above zero.
- Changing a factor does not alter past lines.
- Inbound movement cost = `round_half_up(line unit_cost_minor / factor)`. Outbound and count adjustments use the variant's `cost_price_minor`. Reversals copy the original movement's cost. Rounding can lose fractions of a minor unit; no valuation is offered until Q7 is answered.
- The application never writes `stock_balances`. The database does not stop it **[V]**.

Reconciliation (run daily and after restore):

```sql
WITH ledger AS (
  SELECT warehouse_id, variant_id, SUM(quantity) AS qty
  FROM stock_movements GROUP BY warehouse_id, variant_id
)
SELECT 'mismatch' AS problem, l.warehouse_id, l.variant_id
FROM ledger l LEFT JOIN stock_balances b USING (warehouse_id, variant_id)
WHERE b.id IS NULL OR ABS(b.quantity - l.qty) > 0.000001
UNION ALL
SELECT 'balance without ledger', b.warehouse_id, b.variant_id
FROM stock_balances b LEFT JOIN ledger l USING (warehouse_id, variant_id)
WHERE l.qty IS NULL AND ABS(b.quantity) > 0.000001;
```

Repair is a manual, reviewed operation: back up, then rebuild balances from the ledger.

## §13. Migration strategy

Version 1 needs **no migration**. For later approved changes: numbered forward-only scripts keyed on `PRAGMA user_version`; back up first; run in a transaction; rehearse on a copy; follow with `foreign_key_check`, `integrity_check` and reconciliation. SQLite table rebuilds are needed to change constraints. Restore from backup is the rollback.

## §14. Schema baseline

Store the current DDL, including triggers and indexes, as the reviewed baseline in version control. New environments are created from it. Verify a deployed database against it at startup.

## §15. Seeding [R]

One idempotent operator command, in one transaction:

1. `businesses`: name and currency supplied by the operator.
2. `roles`: `owner`, `manager`, `storekeeper`, `viewer` (A3).
3. `users` and `user_roles`: first owner, password entered interactively.
4. Optionally a first branch, warehouse and base units.

No default password and no sample data in production.

## §16. Audit, history and known gaps

| Concern | Existing support [V] | Gap |
|---|---|---|
| Stock history | Immutable movements | Protection depends on §11 |
| Document history | Status, `created_at`, `posted_at` | Posted headers and lines can be edited, and status can return to `draft` |
| Who did it | None | No actor columns (PC-01); logs only |
| Master data history | `updated_at` only | Renames change how old documents display |
| Reversal and count links | None | Derived IDs (SD §8.3) until PC-03 |
| Order receiving | Statuses only | No link or received quantity (PC-02) |
| Batch and serial | `tracking_type` values only | No supporting tables (PC-08) |
| Unit precision | `REAL` | Float drift (PC-06) |

## §17. Proposed changes (NOT applied)

None is required for version 1. Each needs separate approval.

| ID | Change | Justification | Priority | Migration risk |
|---|---|---|---|---|
| PC-01 | `created_by`, `posted_by`, `cancelled_by` (FK users) on documents | Accountability without relying on logs | High | Low: nullable columns |
| PC-02 | `purchase_order_id` on transactions, `purchase_order_item_id` on lines | Enable receiving and the two received statuses | High if Q13 is yes | Low |
| PC-03 | `reverses_transaction_id` (unique), `stock_count_id` on transactions | Explicit, queryable links | Medium | Low; backfill by derived ID |
| PC-04 | Triggers freezing posted headers and lines and blocking status regression | Defence in depth for §16 | High | Low; test against posting order |
| PC-05 | Partial unique index on `categories(business_id, name) WHERE parent_id IS NULL` | Close the NULL gap | Medium | Fails if duplicates exist |
| PC-06 | Integer scaled quantities instead of `REAL` | Exact arithmetic | Medium; cheapest before data exists | High: table rebuilds and triggers |
| PC-07 | `sessions` table | Logout and per-device revocation | Low | Low |
| PC-08 | Batch and serial tables, with keys on lines and movements | Support declared tracking types | Only if Q8 is yes | High: balances key changes |
| PC-09 | Indexes from §8 | Query performance | When measured | Low |
| PC-10 | Settings scoped by business | `app_settings` is shared by all businesses | Medium if multi-business | Medium |
