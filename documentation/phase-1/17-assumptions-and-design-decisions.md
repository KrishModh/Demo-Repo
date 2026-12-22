# 17 — Assumptions and Design Decisions

This section documents all technical assumptions and architectural reconciliations made to bridge `Cafe_POS_Final_PPT.pptx` (Blueprint) and `Odoo-x-Parul-University-Hackathon-Final-Round-main.zip` (Existing Codebase).

---

## 17.1 PPT-vs-ZIP Reconciliation Decisions

| # | Topic | Observation | Design Decision |
| :--- | :--- | :--- | :--- |
| **DD-01** | **Project Branding** | ZIP contains `Velluto Cafe` / `velluto-admin`; PPT uses `Cafe POS`. | All Phase 1 documentation and target system designs standardize on **BrewSync** per project identity rules. |
| **DD-02** | **Stock Deduction Timing** | PPT (Slides 5 & 8) states stock auto-deducts when kitchen advances to `Preparing`; ZIP `payment_controller.py` deducts stock at payment verification (`deduct_order_inventory`). | **Decision:** Retain atomic stock reservation/deduction at payment confirmation to prevent overselling concurrent carts, while surfacing `Stock deducted ✓` on KDS tickets and ensuring idempotent verification in `kitchen_controller.py` when transitioning to `preparing`. |
| **DD-03** | **KDS `Ready` vs `completed`** | PPT labels the final KDS stage `Ready`; ZIP `kitchen_controller.py` stores `'completed'`. | **Decision:** Keep `'completed'` in PostgreSQL for backward compatibility and map it to **`Ready`** (`Ready to Serve`) in KDS and Live Table Display UIs. |
| **DD-04** | **Legacy Unpaid POS Route** | ZIP `POST /api/pos/orders` creates an order with `SENT_TO_KITCHEN` without payment. | **Decision:** Deprecate/disable `POST /api/pos/orders` in production so **all** orders must flow through `/api/payments/create-order` + `/verify` or `/charge-cash`, strictly enforcing the PPT payment-first rule. |
| **DD-05** | **PDF Invoice Attachment** | PPT specifies emailing itemized **PDF** invoices via Resend; ZIP `email_service.py` sends HTML invoices. | **Decision:** Extend `email_service.py` using `ReportLab` (already present in `reports_controller.py`) to generate a PDF invoice and attach it to the Resend email. |
| **DD-06** | **Chart.js Integration** | PPT Slide 6 & 7 specify Chart.js for Admin analytics; `admin/package.json` does not yet include `chart.js`. | **Decision:** Add `chart.js` and `react-chartjs-2` to `admin/` in Phase 2, consuming existing `/api/reports/*` endpoints. |

---

## 17.2 Technical Assumptions for Proposed Features

1. **Polling over WebSockets for Phase 1/2 Baseline:** Consistent with the existing React + Flask REST architecture (and PPT Slide 9 listing WebSockets under *Future Scope*), KDS, Cashier Floor Map, and Live Table Display use **HTTP polling (3–5s interval)** rather than introducing Flask-SocketIO immediately.
2. **Customer QR Guest Checkout Without Login:** Customers scanning a table QR code do not create user accounts; they provide `customer_name`, `customer_email`, and `customer_phone` at checkout (matching `Order` model fields) for Razorpay payment and Resend invoice delivery.
3. **Table QR Token Mapping:** Each `CafeTable` will receive a unique, non-guessable `qr_token` (UUID/short hash) so guests cannot spoof another table by incrementing numeric IDs.
4. **Centralized Theme Persistence:** A lightweight `system_settings` table (`theme_mode: 'light' | 'dark'`) is assumed so Admin theme toggles propagate to all 5 portals on load/poll without requiring per-user accounts for Public Display or Customer QR.
5. **Single-Branch Scope:** The current schema and design assume a single cafe location (`Multi-Branch Management` is explicitly deferred to Future Scope per Slide 9).
