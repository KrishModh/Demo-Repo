# 13 — Complete Working Models & System Workflows

This document describes how the complete **BrewSync** system operates end-to-end across all five portals.

---

## 13.1 Payment-First Order Lifecycle (Core Pipeline)

```mermaid
flowchart LR
    S1["1. Checkout<br/>Cart, Modifiers & Coupon"] --> S2["2. Payment Check<br/>Razorpay Verify OR Cash Confirm"]
    S2 -->|"Payment Failed"| FAIL["Stay Pending / Retry<br/>(Never Sent to KDS)"]
    S2 -->|"Payment Confirmed"| S3["3. Order Confirmed<br/>status=sent_to_kitchen<br/>+ Resend Invoice Email"]
    S3 --> S4["4. To Cook<br/>Queued Chronologically in KDS"]
    S4 --> S5["5. Preparing<br/>Chef Starts + Stock Sync<br/>(Cancellation Locked)"]
    S5 --> S6["6. Ready<br/>Shown on Live Table Display"]
```

---

## 13.2 End-to-End Portal Workflows

### A. Customer QR Ordering Workflow *(Proposed)*
1. **Scan QR:** Customer scans the table-specific QR code at their table (e.g., Table 04), opening `/menu?table=<qr_token>`.
2. **Table Identification:** Customer QR Portal calls `GET /api/public/tables/<qr_token>`, binding the session to `Table 04`.
3. **Menu Browsing & Cart:** Customer browses categories (`Coffee`, `Bakery`, `Cold`), views Cloudinary product images and live availability, adds items with optional notes, and optionally applies a promo coupon.
4. **Checkout & Payment:** Customer enters name, email, and phone, then taps **Pay & Order**.
5. **Payment Verification:** Backend creates a Razorpay order (`CART`, `pending`). Customer completes Razorpay Checkout; backend verifies the cryptographic signature, marks the order `paid` + `sent_to_kitchen`, dispatches an async itemized invoice via Resend, and routes the ticket to KDS.
6. **Live Tracking:** Customer's screen updates through `To Cook` → `Preparing` → `Ready`.

### B. Cashier / Waiter POS Workflow *(Existing + Floor Map Enhancements)*
1. **Login:** Cashier logs in with email and password (requires verified email + Admin approval) to receive an 8-hour JWT.
2. **Floor Map & Table Selection:** Cashier inspects the interactive floor map (`Empty`, `Occupied`, `Dirty`) and selects an `Empty` or active table.
3. **Assisted Order Entry:** Cashier adds products via the POS grid, adjusts quantities, applies any valid coupon, and enters customer contact details.
4. **Payment Collection:** Cashier selects **Razorpay** (`create-order` → modal → `verify`) or **Cash** (`charge-cash`).
5. **Confirmation & Invoice:** Payment confirmation dispatches the order to KDS `To Cook` and triggers an async Resend invoice email.
6. **Table Turnover & Cancellation:** If a guest requests cancellation *before* kitchen prep (`to_cook`), Cashier cancels via `PATCH /api/orders/<id>/cancel` (restoring stock and resetting table). After service, Cashier marks the table `Dirty` and then `Empty` once cleaned.

### C. Kitchen Display System (KDS) Workflow *(Existing + Enhancements)*
1. **Login:** Kitchen staff logs in via `/api/kitchen/auth/login` (separate `kitchen_users` authentication).
2. **Chronological Queue:** KDS polls `GET /api/kitchen/orders` and displays only payment-confirmed orders (`status='sent_to_kitchen'`, `payment_status='paid'`) sorted oldest-first.
3. **Urgency Monitoring:** Tickets exceeding the wait threshold display an `URGENT` indicator.
4. **Stage Progression:** Chef taps **Start Preparing** (`to_cook` → `preparing`), recording `kitchen_started_at`, locking cancellations, and ensuring inventory deduction in PostgreSQL. Once finished, Chef taps **Mark Ready** (`preparing` → `completed` / `Ready`), recording `kitchen_completed_at` and notifying staff/Live Display.

### D. Live Table Display Workflow *(Proposed)*
1. **Kiosk Boot:** Wall-mounted display opens the Live Table Display app, fetching system theme (`GET /api/public/settings`).
2. **Continuous Sync:** Every 5 seconds, it polls `GET /api/public/live-display` and displays `● SYNCED`.
3. **Privacy-First Rendering:** Left column shows `PREPARING` (`Order #104 · Table 04 · Kitchen`); right column shows `READY TO SERVE` (`Order #102 · Table 02 · Ready`). Zero item names or customer PII are displayed.

### E. Admin Workflow *(Existing + Enhancements)*
1. **Login:** Admin signs in at the Admin Dashboard (`/api/auth/login`).
2. **Analytics & Reports:** Reviews Chart.js busy-hour and revenue trends (`GET /api/reports/*`) and exports CSV/PDF reports.
3. **Catalog & Stock:** Adds/edits products with Cloudinary images and monitors 3-tier inventory (`In Stock`, `Low Stock`, `Out of Stock`).
4. **Operations Setup:** Approves/rejects pending Cashier/Kitchen accounts, configures percentage/fixed coupons, manages physical tables & printable QR codes, and toggles system-wide Dark/Light theme.
