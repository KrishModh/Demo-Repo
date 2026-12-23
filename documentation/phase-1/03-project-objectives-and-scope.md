# 03 — Project Objectives and Scope

## 3.1 Project Objectives

In direct alignment with the BrewSync blueprint (`Cafe_POS_Final_PPT.pptx`, Slide 2), the system is designed to achieve **ten core objectives**:

| ID | Objective Group | Specific Objective |
| :--- | :--- | :--- |
| **OBJ-01** | Digitize & Isolate Roles | Digitize end-to-end cafe workflows across dedicated, role-isolated portals. |
| **OBJ-02** | Multi-Portal Ecosystem | Provide five tailored React 18 interfaces (Customer QR, Cashier POS, KDS, Live Table Display, Admin Dashboard). |
| **OBJ-03** | Self-Service Ordering | Enable contactless table QR self-ordering with automatic table session binding. |
| **OBJ-04** | Assisted POS Ordering | Support waiter/cashier-assisted POS ordering with an interactive floor map and multi-mode payment collection. |
| **OBJ-05** | Kitchen Synchronization | Route confirmed orders chronologically to the Kitchen Display System (`To Cook` → `Preparing` → `Ready`). |
| **OBJ-06** | Live Status Visibility | Mirror kitchen preparation progress to a privacy-first public Live Table Display. |
| **OBJ-07** | Payment-First Enforcement | Enforce Razorpay signature verification or Cash confirmation **before** forwarding any order to the kitchen. |
| **OBJ-08** | Automated Inventory | Automatically deduct product stock in PostgreSQL and trigger low-stock alerts (`In Stock`, `Low Stock`, `Out of Stock`). |
| **OBJ-09** | Centralized Analytics | Deliver interactive Chart.js sales, revenue, top-product, and busy-hour analytics with CSV/PDF exports. |
| **OBJ-10** | Guest Experience | Reduce guest wait times through digital self-service, itemized Resend invoices, and clear order readiness cues. |

---

## 3.2 Project Scope

### 3.2.1 In-Scope (Phase 1 Design & Complete Target System)
1. **Customer QR Ordering Portal:** Table QR auto-identification, Cloudinary-backed menu browsing, cart management, coupon application, Razorpay checkout, and live order status tracking.
2. **Cashier / Waiter POS Portal:** Interactive floor map (`Empty`, `Occupied`, `Dirty`), assisted cart/order builder, Razorpay and Cash payment collection, itemized invoice dispatch via Resend, order history, and prep-locked cancellations.
3. **Kitchen Display System (KDS):** Chronological ticket queue for payment-confirmed orders only, urgency indicators, one-tap stage transitions (`To Cook` → `Preparing` → `Ready`), menu reference view, and inventory sync.
4. **Live Table Display:** Public, unauthenticated or kiosk-scoped status board showing active order numbers, table numbers, and kitchen status (`Preparing` vs. `Ready to Serve`) without exposing item details.
5. **Admin Dashboard:** Sales & busy-hour Chart.js analytics, 3-tier inventory health monitor, product/category CRUD with Cloudinary upload, staff onboarding & approval workflow, percentage/fixed coupon management, virtual floor plan / table CRUD with QR generation, and system-wide Dark/Light theme control.
6. **Centralized Backend & Security:** Flask REST API, PostgreSQL schema, 4-layer security (Resend Email OTP, `scrypt` hashing, JWT, RBAC), and cloud integrations (Razorpay, Cloudinary, Resend).

### 3.2.2 Out-of-Scope for Phase 1 / Planned Future Scope (Slide 9)
The following five enhancements are documented as **Future Scope** for post-capstone scalability:
1. **Progressive Web App (PWA):** Offline caching and installable mobile/tablet support.
2. **WebSocket Real-Time Synchronization:** Replacing HTTP polling with bidirectional WebSocket events (e.g., Flask-SocketIO) for sub-second KDS and Live Table Display updates.
3. **AI Demand Forecasting:** Predictive stock replenishment based on historical sales and seasonal patterns.
4. **Multi-Branch Management:** Tenant/branch isolation for multi-location cafe chains.
5. **Advanced Business Intelligence:** Customer cohort analysis, predictive revenue modeling, and deeper BI dashboards.

---

## 3.3 Expected Operational Benefits

1. **Streamlined Cafe Operations:** Eliminates paper slips, verbal errors, and unpaid kitchen prep.
2. **Enhanced Customer Experience:** Faster QR ordering, contactless Razorpay checkout, and transparent readiness tracking.
3. **Improved Inventory Management:** Real-time stock visibility prevents overselling and reduces manual audits.
4. **Data-Driven Business Control:** Centralized analytics, controlled staff onboarding, and audit-safe cancellation locks empower cafe owners.
