# 11 — Database Design

## 11.1 Existing vs. Proposed Schema Overview

Inspection of `backend/app/models/*.py` confirms **10 existing SQLAlchemy tables** in PostgreSQL. To support the complete BrewSync PPT specification (Customer QR Ordering, Live Table Display, System-Wide Theme Control, and detailed payment/inventory auditing), **4 proposed tables** and **5 proposed columns** are added.

| Category | Entities |
| :--- | :--- |
| **Existing Entities (10)** | `users`, `employees`, `kitchen_users`, `tables`, `categories`, `products`, `orders`, `order_items`, `coupons`, `notifications` |
| **Proposed Entities (4)** | `qr_sessions`, `system_settings`, `payments`, `inventory_logs` |

---

## 11.2 Proposed Complete Entity-Relationship (ER) Diagram

```mermaid
erDiagram
    USERS ||--o| EMPLOYEES : "1:1 profile"
    USERS ||--o{ ORDERS : "1:N cashier processes"
    TABLES ||--o{ ORDERS : "1:N hosts"
    TABLES ||--o{ QR_SESSIONS : "1:N [Proposed]"
    QR_SESSIONS ||--o{ ORDERS : "1:N [Proposed]"
    CATEGORIES ||--o{ PRODUCTS : "1:N groups"
    ORDERS ||--|{ ORDER_ITEMS : "1:N contains"
    PRODUCTS ||--o{ ORDER_ITEMS : "1:N ordered in"
    COUPONS ||--o{ ORDERS : "0..N applied to (by code)"
    ORDERS ||--o{ PAYMENTS : "1:N [Proposed]"
    PRODUCTS ||--o{ INVENTORY_LOGS : "1:N [Proposed]"

    USERS {
        int id PK
        string name
        string email UK
        string password_hash
        enum role
        bool is_active
        bool is_verified
        string approval_status
    }
    EMPLOYEES {
        int id PK
        int user_id FK
        string cafe_name
        string employee_code UK
        string phone
        string profile_image_url
    }
    KITCHEN_USERS {
        int id PK
        string name
        string email UK
        string password_hash
        string role
        string employee_code UK
        bool is_verified
        string approval_status
    }
    TABLES {
        int id PK
        string table_name UK
        int seat_capacity
        bool is_active
        string status
        string qr_token "Proposed UK"
    }
    CATEGORIES {
        int id PK
        string name UK
        string slug UK
        int display_order
    }
    PRODUCTS {
        int id PK
        int category_id FK
        string name
        string image_url
        decimal price
        int quantity
        string stock_status
        bool is_active
    }
    ORDERS {
        int id PK
        string order_number UK
        int table_id FK
        int cashier_id FK
        int qr_session_id "Proposed FK"
        string order_source "Proposed (qr/pos)"
        enum status
        decimal subtotal
        decimal gst
        decimal discount_amount
        decimal final_total
        string payment_status
        string kitchen_status
        bool inventory_deducted
    }
    ORDER_ITEMS {
        int id PK
        int order_id FK
        int product_id FK
        string product_name
        int quantity
        decimal unit_price
        decimal line_total
        string notes "Proposed"
    }
    COUPONS {
        int id PK
        string code UK
        string discount_type
        decimal discount_value
        decimal min_order_amount
        int max_usage
        int used_count
        bool is_active
    }
    NOTIFICATIONS {
        int id PK
        string title
        string message
        string type
        bool is_read
    }
    QR_SESSIONS {
        int id PK
        int table_id FK
        string session_token UK
        bool is_active
        datetime expires_at
    }
    SYSTEM_SETTINGS {
        int id PK
        string theme_mode
        int urgent_threshold_mins
        datetime updated_at
    }
    PAYMENTS {
        int id PK
        int order_id FK
        string gateway
        string gateway_order_id
        string gateway_payment_id
        decimal amount
        string status
    }
    INVENTORY_LOGS {
        int id PK
        int product_id FK
        int order_id FK
        int delta
        string reason
        datetime created_at
    }
```

---

## 11.3 Relationship Cardinality Summary

| Relationship | Cardinality | Foreign Key & Referential Action |
| :--- | :--- | :--- |
| `users` ↔ `employees` | **One-to-One (1:1)** | `employees.user_id` → `users.id` (`ON DELETE CASCADE`, `UNIQUE`) |
| `users` ↔ `orders` | **One-to-Many (1:N)** | `orders.cashier_id` → `users.id` (`ON DELETE SET NULL`, nullable for QR orders) |
| `tables` ↔ `orders` | **One-to-Many (1:N)** | `orders.table_id` → `tables.id` (`ON DELETE SET NULL`) |
| `categories` ↔ `products` | **One-to-Many (1:N)** | `products.category_id` → `categories.id` (`ON DELETE SET NULL`) |
| `orders` ↔ `order_items` | **One-to-Many (1:N)** | `order_items.order_id` → `orders.id` (`ON DELETE CASCADE`) |
| `products` ↔ `order_items` | **One-to-Many (1:N)** | `order_items.product_id` → `products.id` (`ON DELETE SET NULL`) |
| `orders` ↔ `products` (via `order_items`) | **Many-to-Many (M:N)** | Associative entity `order_items` resolves M:N between orders and products |
| `tables` ↔ `qr_sessions` *(Proposed)* | **One-to-Many (1:N)** | `qr_sessions.table_id` → `tables.id` (`ON DELETE CASCADE`) |
| `orders` ↔ `payments` *(Proposed)* | **One-to-Many (1:N)** | `payments.order_id` → `orders.id` (`ON DELETE CASCADE`) |

---

## 11.4 Data Dictionary (Existing & Proposed)

### Existing Tables

1. **`users`** (`backend/app/models/user.py`): `id` (PK), `name` (VARCHAR 120, NN), `email` (VARCHAR 255, UK, NN), `password_hash` (VARCHAR 255, NN, `scrypt`), `role` (ENUM `cashier|admin|kitchen`), `is_active` (BOOL), `is_verified` (BOOL), `otp_code` (VARCHAR 6), `otp_expiry` (TIMESTAMPTZ), `approval_status` (VARCHAR 24: `pending|approved|rejected|removed`), `approved_by` (INT), `approved_at` (TIMESTAMPTZ), `rejection_reason` (TEXT), `removed_at`, `removed_by`, `reset_otp_hash`, `reset_otp_expiry`, `reset_otp_verified`, `created_at`, `updated_at`.
2. **`employees`** (`employee.py`): `id` (PK), `user_id` (FK → `users.id`, UK), `cafe_name` (VARCHAR 160, NN), `employee_code` (VARCHAR 24, UK, NN), `phone` (VARCHAR 24), `profile_image_url` (VARCHAR 500), `joined_at` (TIMESTAMPTZ).
3. **`kitchen_users`** (`kitchen_user.py`): `id` (PK), `name`, `email` (UK), `password_hash`, `role` (`'kitchen'`), `cafe_name`, `employee_code` (UK), `is_active`, `is_verified`, `otp_code`, `otp_expiry`, `approval_status`, `approved_by`, `approved_at`, `rejection_reason`, `removed_at`, `removed_by`, `reset_otp_hash`, `reset_otp_expiry`, `reset_otp_verified`, `phone`, `profile_image_url`, `created_at`, `updated_at`.
4. **`tables`** (`cafe_table.py`): `id` (PK), `table_name` (VARCHAR 60, UK, NN), `seat_capacity` (INT, NN, default 4), `is_active` (BOOL), `status` (VARCHAR 20: `available|occupied|dirty`), `created_at`. *Proposed attribute:* `qr_token` (VARCHAR 64, UK).
5. **`categories`** (`category.py`): `id` (PK), `name` (VARCHAR 80, UK, NN), `slug` (VARCHAR 90, UK, NN), `display_order` (INT, default 0), `created_at`.
6. **`products`** (`product.py`): `id` (PK), `category_id` (FK → `categories.id`), `name` (VARCHAR 140, NN), `image_url` (VARCHAR 600, NN), `description` (TEXT), `price` (NUMERIC 10,2, NN), `quantity` (INT, NN, default 0), `stock_status` (VARCHAR 20: `in_stock|low_stock|out_of_stock|archived`), `is_active` (BOOL).
7. **`orders`** (`order.py`): `id` (PK), `order_number` (VARCHAR 32, UK, NN), `table_id` (FK → `tables.id`), `cashier_id` (FK → `users.id`), `status` (ENUM `cart|sent_to_kitchen|cancelled`), `subtotal`, `gst`, `total`, `coupon_code`, `discount_amount`, `final_total` (all NUMERIC 10,2), `payment_status` (`pending|paid`), `payment_id`, `razorpay_order_id`, `payment_method`, `paid_at`, `customer_name`, `customer_email`, `customer_phone`, `invoice_sent`, `invoice_sent_at`, `kitchen_status` (`to_cook|preparing|completed|cancelled`), `kitchen_started_at`, `kitchen_completed_at`, `inventory_deducted` (BOOL), `created_at`. *Proposed attributes:* `qr_session_id` (FK), `order_source` (`qr|pos`), `served_at` (TIMESTAMPTZ).
8. **`order_items`** (`order.py`): `id` (PK), `order_id` (FK → `orders.id`, NN), `product_id` (FK → `products.id`), `product_name` (VARCHAR 140, NN), `quantity` (INT, NN), `unit_price` (NUMERIC 10,2, NN), `line_total` (NUMERIC 10,2, NN). *Proposed attribute:* `notes` (VARCHAR 255).
9. **`coupons`** (`coupon.py`): `id` (PK), `code` (VARCHAR 32, UK, NN), `discount_type` (`percentage|fixed`), `discount_value` (NUMERIC 10,2), `min_order_amount` (NUMERIC 10,2), `expiry_date` (TIMESTAMPTZ), `max_usage` (INT, nullable), `used_count` (INT), `is_active` (BOOL), `created_at`.
10. **`notifications`** (`notification.py`): `id` (PK), `title` (VARCHAR 120, NN), `message` (TEXT, NN), `type` (VARCHAR 50), `is_read` (BOOL), `created_at`.

### Proposed Tables

11. **`qr_sessions`**: `id` (PK), `table_id` (FK → `tables.id`, NN), `session_token` (VARCHAR 64, UK, NN), `is_active` (BOOL, default True), `created_at` (TIMESTAMPTZ), `expires_at` (TIMESTAMPTZ).
12. **`system_settings`**: `id` (PK), `theme_mode` (VARCHAR 16, default `'light'`), `urgent_threshold_mins` (INT, default 8), `updated_by` (FK → `users.id`), `updated_at` (TIMESTAMPTZ).
13. **`payments`**: `id` (PK), `order_id` (FK → `orders.id`, NN), `gateway` (`razorpay|cash`), `gateway_order_id`, `gateway_payment_id`, `amount` (NUMERIC 10,2), `status` (`created|paid|failed|refunded`), `created_at`.
14. **`inventory_logs`**: `id` (PK), `product_id` (FK → `products.id`, NN), `order_id` (FK → `orders.id`, nullable), `delta` (INT, NN), `reason` (`order_deduction|cancellation_restore|admin_adjustment`), `created_at`.

---

## 11.5 Database Constraints & Validation Rules

- **Unique Constraints:** `users.email`, `kitchen_users.email`, `employees.employee_code`, `tables.table_name`, `tables.qr_token`, `categories.slug`, `orders.order_number`, `coupons.code`.
- **Domain Constraints:** `products.quantity >= 0`, `products.price > 0`, `order_items.quantity > 0`, `coupons.used_count <= coupons.max_usage` (when `max_usage IS NOT NULL`), `gst = 5%` of `(subtotal - discount_amount)`.
- **Audit Preservation:** Historical `orders` and `order_items` retain `product_name` and `unit_price` snapshots even if a `Product` is later archived or deleted (`ON DELETE SET NULL`).
