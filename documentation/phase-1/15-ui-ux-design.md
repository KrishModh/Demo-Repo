# 15 — UI/UX Design Documentation

## 15.1 Portal-Wise Screen Inventory

| Portal | Screen Name | Status | Primary Purpose |
| :--- | :--- | :--- | :--- |
| **1. Customer QR** | Table Landing & Menu (`MenuPage`) | Proposed | Auto-identified table header (`TABLE 04 · BREWSYNC`), category pills, item cards with `+` button |
| **1. Customer QR** | Cart & Checkout Drawer | Proposed | Item quantities, modifiers, coupon input, customer details, `Pay & Order · Rs. X` button |
| **1. Customer QR** | Live Order Tracker | Proposed | Stepper showing `Order Confirmed` → `To Cook` → `Preparing` → `Ready` |
| **2. Cashier POS** | Login / Signup / Verify OTP | Existing | Staff authentication & Resend OTP verification |
| **2. Cashier POS** | Cashier Dashboard (`DashboardPage`) | Existing | Daily metrics, quick floor overview, recent orders |
| **2. Cashier POS** | Interactive Floor Map & POS (`POSPage`) | Partial | Color-coded tables (`Empty`, `Occupied`, `Dirty`), product grid, cart summary, Razorpay/Cash panel, Order History modal |
| **3. Kitchen (KDS)** | Login / Signup / Verify OTP | Existing | Kitchen staff authentication (`kitchen_users`) |
| **3. Kitchen (KDS)** | Kitchen Queue (`KitchenDashboardPage`) | Existing | 3-column/tabbed board (`To Cook`, `Preparing`, `Ready`), elapsed timers, `URGENT` badge, `Stock deducted ✓`, Menu view |
| **4. Live Display** | Public Status Board (`LiveDisplayPage`) | Proposed | Full-screen `● SYNCED` board with `PREPARING` and `READY TO SERVE` columns (Table # & Order # only) |
| **5. Admin** | Admin Login (`LoginPage`) | Existing | Admin authentication |
| **5. Admin** | Admin Dashboard (`AdminDashboardPage`) | Existing + Proposed | Inventory health monitor, Product/Category CRUD, Staff Approvals, Tables & QR generator, Coupons, Theme toggle |
| **5. Admin** | Analytics & Reports (`ReportsPage`) | Partial | Chart.js busy-hour & revenue charts (Proposed), KPI cards, CSV/PDF export buttons |

---

## 15.2 Navigation & User Journeys

- **Customer QR Journey:** Scan QR → `/menu?table=<token>` → Browse/Filter → Add to Cart → Apply Coupon → Enter Name/Email/Phone → Razorpay Modal → Confirmation & Live Status Tracker.
- **Cashier Journey:** `/login` → `/cashier/dashboard` ↔ `/pos` (Select Table → Build Cart → Razorpay/Cash Payment → Receipt/History) + Profile Modal.
- **Kitchen Journey:** `/login` → `/kitchen` (Filter `To Cook` / `Preparing` / `Ready` → One-tap stage transition → Menu Reference tab).
- **Live Table Display Journey:** Single-screen zero-navigation kiosk view (`/display`) auto-polling every 5s.
- **Admin Journey:** `/login` → `/admin` (Sidebar tabs: Dashboard, Inventory, Staff Approvals, Tables & QR, Coupons, Orders, Customers, Reports/Analytics, Settings/Theme).

---

## 15.3 Important UI States, Error States & Responsiveness

- **Empty States:** Clear illustrations/messages when KDS queue is empty (`No pending tickets`), cart is empty, or no orders match report filters.
- **Loading States:** `LoadingSpinner` during API fetches and disabled submit buttons during Razorpay checkout to prevent double submissions.
- **Error States:**
  - `401/403`: Redirect to `/login` or show `Permission Denied`.
  - `409/422`: Inline validation banners (e.g., `Only 2 Espresso left in stock`, `Order already accepted by kitchen`).
  - Network/Offline: Non-destructive toast + `Reconnecting...` indicator on KDS and Live Display.
- **Responsive Breakpoints:**
  - **Customer QR:** Mobile-first (`360px–480px`), sticky bottom `Pay & Order` bar.
  - **Cashier POS & KDS:** Tablet & Desktop (`768px–1440px+`), split-pane layout (menu left, cart right on POS; multi-column cards on KDS).
  - **Live Table Display:** Large-format (`1280px–3840px`), high-contrast typography readable from across the cafe.
  - **Admin Dashboard:** Desktop-first (`1024px+`) with collapsible sidebar for tablets.
