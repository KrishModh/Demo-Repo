# Proposed Solution

BrewSync replaces manual cafe workflows with a single, role-isolated web platform backed by a centralized Flask REST API and a PostgreSQL database.

## Centralized Cafe Management
- Connects five dedicated, role-based web portals to one backend API and relational database.
- Enforces four-layer security (email OTP verification, salted `scrypt` password hashing, JWT authentication, and role-based access control) with mandatory Admin approval for staff accounts.

## Digital Ordering
- Enables contactless **Customer QR self-ordering** from a guest's smartphone without login *(planned for Phase 2)*.
- Validates live stock, coupon rules, and 5% GST on the server before payment.

## POS Operations
- Provides a tablet-friendly **Cashier / Waiter POS** for assisted order creation, billing, order history, and daily KPIs *(core implemented)*.
- Enforces **Payment-First Order Routing** via Razorpay HMAC-SHA256 verification or Cashier cash confirmation before dispatching orders to the kitchen.
- Locks order cancellations once kitchen preparation begins (`HTTP 400`), while allowing pre-prep cancellations to restore stock and table status.

## Kitchen Coordination
- Supplies a digital **Kitchen Display System (KDS)** with a paid-only chronological (FIFO) queue: `To Cook → Preparing → Ready` *(core implemented; urgency alerts >8 min and stock-sync badges are partially completed)*.
- Mirrors active order status on a privacy-first **Live Table Display** showing only Order # and Table # *(planned for Phase 2)*.

## Table Management
- Uses a color-coded interactive floor map (`Empty`, `Occupied`, `Dirty`) so cashiers and staff can track seating status at a glance *(partially completed)*.
- Automatically marks tables occupied upon paid order dispatch and supports cleanup reset transitions.

## Admin Control and Reporting
- Centralizes menu/category management (with Cloudinary image uploads), coupon rules, table setup, and staff account approvals *(core implemented)*.
- Tracks three-tier stock health (`IN_STOCK`, `LOW_STOCK ≤ 5`, `OUT_OF_STOCK`) with automatic order-time deduction and alerts.
- Generates filtered sales reports with CSV and PDF export *(implemented; interactive Chart.js graphs, printable table QRs, and global theme settings are planned)*.
