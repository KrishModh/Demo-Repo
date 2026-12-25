# Project Scope and Modules

## Project Scope

- **In-Scope (Capstone Target):** Single-branch cafe operations across five React 18 + Vite portals, one Flask 3.1.0 REST API, a PostgreSQL database (10 existing + 4 proposed tables), 3–5 second HTTP polling, and Razorpay, Cloudinary, and Resend integrations.
- **Out-of-Scope (Post-Capstone Future Scope):** PWA offline mode, WebSockets (`Flask-SocketIO`), AI demand forecasting, multi-branch tenant management, and advanced cohort BI.

> *(Note: The original PPT file is not present in this repository. All portals, roles, and functionalities below are compiled from the reconciled PPT blueprint and baseline audit documented in `First_Evaluation_Project_Documentation.pdf`.)*

---

## Portals, Roles, and Functional Modules

### 1. Authentication & 4-Layer Security Module
- **Target Roles:** Admin, Cashier / Waiter, Kitchen Staff
- **Status:** Completed
- **Purpose:** Secures all staff portals and controls account onboarding and session access.
- **Main Functionalities:**
  - Staff signup with 6-digit Resend email OTP verification (5-minute expiry).
  - Salted Werkzeug `scrypt` password and reset-OTP hashing.
  - Mandatory Admin approval gate (`approval_status = approved`) before staff can log in.
  - Stateless 8-hour HS256 JWT sessions with `@roles_required` RBAC guards.
  - Forgot/reset password flow and staff profile management.

### 2. Customer QR Ordering Portal (`customer/`)
- **Target Role:** Customer (Dine-in Guest)
- **Status:** Planned (Not Started — Phase 2)
- **Purpose:** Enables contactless self-service ordering from the table without requiring a login.
- **Main Functionalities:**
  - Table QR token (`qr_token`) scanning bound to a table `QRSession`.
  - Browsing categorized Cloudinary-hosted menu items with live stock availability.
  - Cart management with item notes and promotional coupon application.
  - Server-side 5% GST calculation and Razorpay online checkout (pay-first).
  - Live order status tracking (`To Cook → Preparing → Ready`).

### 3. Cashier / Waiter POS Portal (`cashier/`)
- **Target Role:** Cashier / Waiter
- **Status:** Core Completed / Floor Map Partially Completed
- **Purpose:** Provides a front-of-house terminal for table tracking, assisted ordering, and billing.
- **Main Functionalities:**
  - Interactive floor map showing `Empty`, `Occupied` (with paid kitchen stage), and `Dirty` tables *(full transitions and stage badges partially completed)*.
  - Assisted POS cart creation with server-side pricing, coupons, and 5% GST.
  - Payment collection via Razorpay or Cash (`CASH-UUID`).
  - Pre-prep order cancellation only (`to_cook` stage); blocked once preparation starts.
  - Daily cashier KPIs and order history view.

### 4. Payment-First & Invoicing Module (Shared Backend Service)
- **Target Roles:** Customer (via QR), Cashier / Waiter
- **Status:** Cashier Flow Completed / QR & PDF Invoice Attachment Partial
- **Purpose:** Ensures no unpaid order ever reaches the kitchen and generates audit-safe billing records.
- **Main Functionalities:**
  - Server-authoritative subtotal, discount, and 5% GST calculation.
  - Razorpay order creation (INR paise) and cryptographic HMAC-SHA256 verification.
  - Cash checkout recording (`CASH-UUID`).
  - Atomic PostgreSQL commit: mark paid, dispatch to kitchen, deduct stock, update coupon usage, and occupy table.
  - Asynchronous Resend HTML invoice emails *(ReportLab PDF email attachment planned)*.

### 5. Kitchen Display System — KDS Portal (`kitchen/`)
- **Target Role:** Kitchen Staff
- **Status:** Core Completed / Urgency & Stock Indicators Partially Completed
- **Purpose:** Gives chefs a real-time digital queue of strictly paid orders for smooth preparation.
- **Main Functionalities:**
  - Dedicated kitchen staff authentication (`kitchen_users`).
  - Chronological FIFO paid-order queue (`To Cook → Preparing → Ready`; stored as `completed` in DB).
  - Automatic cancellation locking once an order enters `Preparing`.
  - Delay urgency cues (`>8 min` `URGENT` badge) and idempotent stock-deducted indicators *(partially completed)*.
  - Daily preparation counters and read-only menu reference.

### 6. Live Table Display Kiosk (`display/`)
- **Target Role:** Public Guest (Wall-Mounted TV / Kiosk)
- **Status:** Planned (Not Started — Phase 2)
- **Purpose:** Displays order preparation readiness publicly without exposing personal or item details.
- **Main Functionalities:**
  - Read-only wall board split into `PREPARING` and `READY TO SERVE`.
  - Zero-PII privacy projection showing strictly `order_number` and `table_name`.
  - Automatic 5-second HTTP polling with reconnect handling.
  - Global Light/Dark theme synchronization controlled by Admin.

### 7. Admin Dashboard & BI Portal (`admin/`)
- **Target Role:** Admin / Cafe Owner
- **Status:** Core Completed / Analytics Charts, Table QR & Global Theme Partial
- **Purpose:** Provides centralized catalog, inventory, staff, table, and reporting governance.
- **Main Functionalities:**
  - Product and category CRUD with Cloudinary CDN image uploads.
  - Three-tier inventory health tracking (`IN_STOCK`, `LOW_STOCK ≤ 5`, `OUT_OF_STOCK`) and alerts.
  - Staff account approval, rejection, and restoration workflow.
  - Coupon and table management *(printable table QR generation planned)*.
  - Filtered sales and busy-hour reports with CSV and ReportLab PDF export *(interactive Chart.js charts planned)*.
  - Global system settings including Light/Dark theme toggle *(planned)*.
