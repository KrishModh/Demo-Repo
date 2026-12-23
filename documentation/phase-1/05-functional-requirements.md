# 05 — Functional Requirements

All functional requirements are derived from `Cafe_POS_Final_PPT.pptx` (primary source of truth) and cross-referenced against `Odoo-x-Parul-University-Hackathon-Final-Round-main.zip`. Each requirement indicates its implementation status: `[Existing]`, `[Partial]`, or `[Proposed]`.

---

## 5.1 Customer QR Ordering Portal (`FR-CUST`)

| ID | Requirement | Status |
| :--- | :--- | :--- |
| **FR-CUST-01** | **Table QR Auto-Identification:** Scanning a unique per-table QR URL (e.g., `/menu?table=<qr_token>`) shall automatically resolve and bind the customer's session to the corresponding active `CafeTable`. | Proposed |
| **FR-CUST-02** | **Public Menu Browsing:** Customers shall browse active categories (`Category`) and available products (`Product`) with Cloudinary-hosted images, descriptions, prices, and real-time stock availability (`isAvailable`). | Proposed |
| **FR-CUST-03** | **Cart & Modifier Management:** Customers shall add/remove items, adjust quantities (capped by available stock), and attach optional preparation notes/modifiers before checkout. | Proposed |
| **FR-CUST-04** | **Coupon Application:** Customers shall enter and validate promo codes (`Coupon`) against active status, expiry date, usage cap, and minimum order amount, seeing real-time discount and 5% GST recalculation. | Proposed |
| **FR-CUST-05** | **Customer Details Capture:** Before payment initiation, the portal shall collect customer name, email (for invoice delivery), and phone number. | Proposed |
| **FR-CUST-06** | **Payment-First Razorpay Checkout:** Customers shall complete payment via Razorpay Checkout; only after cryptographic signature verification in Flask shall the order transition to `sent_to_kitchen` and enter the KDS queue. | Proposed |
| **FR-CUST-07** | **Live Order Status Tracking:** After payment confirmation, customers shall view their order number, table number, and real-time preparation stage (`To Cook` → `Preparing` → `Ready`). | Proposed |

---

## 5.2 Cashier / Waiter POS Portal (`FR-CASH`)

| ID | Requirement | Status |
| :--- | :--- | :--- |
| **FR-CASH-01** | **Interactive Floor Map:** Cashiers/waiters shall view all active tables color-coded by status: `Empty` (`available`), `Occupied` (with paid order & kitchen stage badge), and `Dirty` (`dirty` awaiting cleanup). | Partial |
| **FR-CASH-02** | **Table State Transitions:** Cashiers/waiters shall mark an `Occupied` table as `Served` / `Dirty` after guest departure and reset `Dirty` tables to `Empty` (`available`). | Partial |
| **FR-CASH-03** | **Assisted Order Creation:** Cashiers shall select a table, filter menu items by category or search, manage cart quantities, apply coupons, and enter customer contact details. | Existing |
| **FR-CASH-04** | **Razorpay Payment Collection:** Cashiers shall initiate a Razorpay order (`POST /api/payments/create-order`) and verify payment signature (`POST /api/payments/verify`) before dispatching the order to KDS. | Existing |
| **FR-CASH-05** | **Cash Payment Collection:** Cashiers shall record cash payments (`POST /api/payments/charge-cash`), immediately confirming `payment_status = 'paid'` and dispatching the order to KDS. | Existing |
| **FR-CASH-06** | **Itemized Invoice Emailing:** Upon Razorpay or Cash confirmation, the backend shall automatically send an itemized invoice (upgraded to PDF attachment via ReportLab + Resend) to the customer's email. | Partial |
| **FR-CASH-07** | **Controlled Order Cancellation:** Cashiers and Admins may cancel an order (`PATCH /api/orders/<id>/cancel`) **only** while `kitchen_status == 'to_cook'`. Once kitchen preparation (`preparing` or `completed`) starts, cancellation shall be rejected (`HTTP 400`), and pre-prep cancellation shall restore deducted stock and reset table status. | Existing |
| **FR-CASH-08** | **Order History & Cashier Dashboard:** Cashiers shall view today's order statistics, recent order history, and active table summaries. | Existing |

---

## 5.3 Kitchen Display System (`FR-KDS`)

| ID | Requirement | Status |
| :--- | :--- | :--- |
| **FR-KDS-01** | **Paid-Only Chronological Queue:** KDS shall fetch and display only orders with `status == 'sent_to_kitchen'` and `payment_status == 'paid'`, ordered chronologically (`created_at ASC`). | Partial |
| **FR-KDS-02** | **Ticket Metadata & Urgency Cues:** Each ticket shall display order number, table name, elapsed wait time, item list with quantities/modifiers, stock deduction status, and visual urgency cues (e.g., `URGENT` when wait time exceeds threshold). | Partial |
| **FR-KDS-03** | **One-Tap Stage Progression:** Kitchen staff shall advance tickets through `To Cook` (`to_cook`) → `Preparing` (`preparing`) → `Ready` (`completed`) via `PATCH /api/kitchen/orders/<id>/status`. | Existing |
| **FR-KDS-04** | **Automatic Inventory Synchronization:** Transitioning to `Preparing` (or upon payment confirmation, reconciled in design) shall ensure product stock is deducted in PostgreSQL and low-stock notifications are generated when `quantity <= 5`. | Partial |
| **FR-KDS-05** | **Kitchen Stats & Menu Reference:** KDS shall display live counts (`to_cook`, `preparing`, `completed_today`) and a read-only active menu reference. | Existing |

---

## 5.4 Live Table Display (`FR-LTD`)

| ID | Requirement | Status |
| :--- | :--- | :--- |
| **FR-LTD-01** | **Public Privacy-First Status Board:** Live Table Display shall show active paid orders grouped into `Preparing` (`to_cook` / `preparing`) and `Ready to Serve` (`completed`/`ready`) columns. | Proposed |
| **FR-LTD-02** | **Strict Data Minimization:** The display shall show **only** `order_number`, `table_name`, and preparation status—never item names, quantities, prices, or customer PII. | Proposed |
| **FR-LTD-03** | **Auto-Sync & Connection Indicator:** The board shall poll the public display endpoint at a fixed interval (e.g., every 5 seconds) and show a live `● SYNCED` status indicator. | Proposed |

---

## 5.5 Admin Dashboard (`FR-ADMIN`)

| ID | Requirement | Status |
| :--- | :--- | :--- |
| **FR-ADMIN-01** | **Sales & Busy-Hour Analytics (Chart.js):** Admin shall view interactive Chart.js visualizations for busy-hour order volume, revenue trends, top-selling products, average order duration, and payment method breakdown, with date/table/cashier/product filters. | Partial |
| **FR-ADMIN-02** | **Report Exports (CSV & PDF):** Admin shall export filtered sales reports in CSV and ReportLab PDF formats. | Existing |
| **FR-ADMIN-03** | **3-Tier Inventory Health Monitor & Product CRUD:** Admin shall add, edit, archive/delete products with Cloudinary image uploads, adjust stock quantities, and monitor 3-tier health (`IN_STOCK` > 5, `LOW_STOCK` 1–5, `OUT_OF_STOCK` 0). | Existing |
| **FR-ADMIN-04** | **Staff Onboarding & Approvals:** Admin shall view pending Cashier and Kitchen staff registrations, approve or reject requests (with optional reason), and soft-remove or restore existing employees. | Existing |
| **FR-ADMIN-05** | **Coupons Management:** Admin shall create, toggle active/inactive, and delete percentage or fixed discount coupons with minimum order amount, expiry date, and max usage caps. | Existing |
| **FR-ADMIN-06** | **Virtual Floor Plan & Table QR Management:** Admin shall create, update, and delete cafe tables (`table_name`, `seat_capacity`, `is_active`) and generate/download unique table QR codes. | Partial |
| **FR-ADMIN-07** | **System-Wide Theme Control:** Admin shall toggle Dark/Light theme settings persisted centrally so all connected BrewSync portals adopt consistent branding/theming. | Proposed |

---

## 5.6 Authentication, Security & Notifications (`FR-AUTH`, `FR-NOTIF`)

| ID | Requirement | Status |
| :--- | :--- | :--- |
| **FR-AUTH-01** | **Staff Signup & Resend Email OTP:** Cashier and Kitchen staff shall sign up, receive a 6-digit OTP via Resend (5-minute expiry), verify email, and wait for Admin approval before login is permitted. | Existing |
| **FR-AUTH-02** | **Password Security & Reset:** Passwords and reset OTPs shall be hashed with Werkzeug `scrypt`; users may reset forgotten passwords via email OTP and update their profile/password. | Existing |
| **FR-AUTH-03** | **JWT & RBAC Enforcement:** Login shall issue an 8-hour JWT containing `role` claims; all protected routes shall enforce `@roles_required(...)`. | Existing |
| **FR-NOTIF-01** | **In-App Notifications:** Backend shall generate persistent notifications for `new_order`, `cashier_order`, `preparing`, `completed`, `order_cancelled`, `low_stock`, and `admin_update`, with read/mark-all-read endpoints. | Existing |
