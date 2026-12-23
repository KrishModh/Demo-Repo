# 04 — Requirement Analysis

## 4.1 Source Priority & Conflict Resolution Methodology

This analysis synthesizes two authoritative project artifacts:
- **Primary Source of Truth (`Cafe_POS_Final_PPT.pptx`, 10 Slides):** Defines final project scope, all 5 portals, user roles, payment-first workflow, integrations, and expected system behavior.
- **Technical Implementation Reference (`Odoo-x-Parul-University-Hackathon-Final-Round-main.zip`):** Provides the existing React 18 (`admin`, `cashier`, `kitchen`) + Python Flask + PostgreSQL codebase.

### Key Differences Identified Between PPT and ZIP

| Area | PPT Blueprint Requirement | Current ZIP Implementation | Resolution in Phase 1 Design |
| :--- | :--- | :--- | :--- |
| **Project Branding** | Final name **BrewSync** (PPT uses working title *Cafe POS*) | Uses *Velluto Cafe* (`velluto-admin`, `velluto-cafe-api`) | All documentation uses **BrewSync**; old branding is excluded from target specs. |
| **Portal Count** | **5 Portals** (Customer QR, Cashier POS, KDS, Live Table Display, Admin) | **3 Frontend Apps** (`admin`, `cashier`, `kitchen`) | Customer QR Portal and Live Table Display are fully designed as **Proposed** portals. |
| **Stock Deduction Timing** | Auto-deducted when kitchen advances to **Preparing** (Slides 5 & 8) | `deduct_order_inventory()` executes at **Payment Confirmation** (`payment_controller.py`) | Documented accurately; target design reconciles stock reservation at payment with kitchen prep deduction/confirmation. |
| **KDS Status Naming** | `To Cook` → `Preparing` → `Ready` | Backend `kitchen_status` uses `'to_cook'`, `'preparing'`, `'completed'` | Mapped cleanly: backend `'completed'` corresponds to UI display **`Ready`** (with optional `'served'` state for table handoff). |
| **Invoice Format** | Itemized **PDF invoice** emailed via Resend on payment | `email_service.py` sends **HTML email invoice** via Resend; PDF export exists only in `reports_controller.py` | Target design specifies ReportLab PDF generation attached to Resend invoice emails. |
| **Admin Analytics Charts** | Interactive **Chart.js** trends & busy-hour charts | `admin/package.json` lacks `chart.js`; uses custom UI views | Chart.js integration is documented as a **Proposed Enhancement** for the Admin Dashboard. |
| **Theme Control** | System-wide Dark/Light theme across connected portals | Local theme state exists in Cashier & Kitchen pages only | Centralized theme configuration persisted in backend settings is **Proposed**. |

---

## 4.2 Stakeholder & Actor Analysis

| Actor | Portal | Role Type | Primary Responsibilities |
| :--- | :--- | :--- | :--- |
| **Customer (Guest)** | Customer QR Ordering Portal | Unauthenticated / Table-Session Guest | Scan table QR, browse menu, apply coupons, pay via Razorpay, receive invoice, track order readiness. |
| **Cashier / Waiter** | Cashier / Waiter POS Portal | Authenticated Staff (`role = 'cashier'`) | Monitor floor map (`Empty`, `Occupied`, `Dirty`), create assisted orders, collect Razorpay/Cash payment, cancel pre-prep orders, mark tables clean/served. |
| **Kitchen Staff (Chef / Barista)** | Kitchen Display System (KDS) | Authenticated Staff (`role = 'kitchen'`) | View payment-confirmed tickets chronologically, update stage (`To Cook` → `Preparing` → `Ready`), inspect menu items, monitor urgency. |
| **Cafe Guests / Walk-ins** | Live Table Display | Public / Kiosk Read-Only Screen | View table numbers and order readiness (`Preparing` / `Ready to Serve`) on in-cafe display without seeing item details. |
| **Admin (Cafe Owner / Manager)** | Admin Dashboard | Authenticated Admin (`role = 'admin'`) | Manage products/categories/stock, approve/reject/remove staff, configure tables & QR codes, manage coupons, view Chart.js reports, export CSV/PDF, control system theme. |
| **External Systems** | Backend Integrations | Third-Party Cloud APIs | **Razorpay** (payments), **Cloudinary** (image CDN), **Resend** (OTP & invoice emails). |

---

## 4.3 Portal-by-Portal Requirement Summary

### Portal 1: Customer QR Ordering Portal *(Proposed)*
- **Inputs:** Table QR token/ID, category filter, product selections, optional modifiers, coupon code, customer details (name, email, phone), Razorpay payment response.
- **Outputs:** Filtered menu with Cloudinary images, live cart totals (subtotal, discount, 5% GST, final total), Razorpay checkout modal, order confirmation & live status tracker.
- **Access:** Public guest access scoped to a valid active table QR token; no staff login required.

### Portal 2: Cashier / Waiter POS Portal *(Partially Available)*
- **Inputs:** Staff credentials + OTP, table selection, floor status updates (`Empty`, `Occupied`, `Dirty`), cart items, coupon code, customer contact info, payment method (`razorpay` or `cash`), cancellation requests.
- **Outputs:** Interactive floor map, live POS terminal, Razorpay/Cash payment confirmation, Resend invoice trigger, order history modal.
- **Access:** JWT-authenticated `cashier` role (requires email verification + Admin approval).

### Portal 3: Kitchen Display System (KDS) *(Existing + Enhancements)*
- **Inputs:** Kitchen staff credentials + OTP, ticket status transition action (`To Cook` → `Preparing` → `Ready`).
- **Outputs:** Chronological ticket cards with elapsed time & urgency badge, item quantities, stock-deducted indicator, kitchen stats (`to_cook`, `preparing`, `completed_today`), read-only kitchen menu.
- **Access:** JWT-authenticated `kitchen` role (stored in `kitchen_users` table; requires email verification + Admin approval).

### Portal 4: Live Table Display *(Proposed)*
- **Inputs:** Automated polling / sync feed from Flask backend.
- **Outputs:** Privacy-first public status board grouped into `Preparing` and `Ready to Serve` columns displaying `Order #` and `Table #` only (never item names or prices).
- **Access:** Public kiosk / display screen (read-only).

### Portal 5: Admin Dashboard *(Existing + Enhancements)*
- **Inputs:** Admin credentials, product/category forms + image files, stock adjustments, table layout & capacity, employee approval/rejection decisions, coupon rules, report filters, Dark/Light theme toggle.
- **Outputs:** KPI metric cards, Chart.js hourly/revenue analytics, 3-tier inventory health monitor (`In Stock`, `Low Stock`, `Out of Stock`), staff management table, printable/downloadable table QR codes, CSV/PDF reports.
- **Access:** JWT-authenticated `admin` role.
