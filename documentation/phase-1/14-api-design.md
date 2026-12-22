# 14 — API Design Specification

## 14.1 API Conventions
- **Base Prefix:** `/api`
- **Format:** `application/json` (except `multipart/form-data` for product/profile image uploads and `text/csv` / `application/pdf` for report exports).
- **Authentication:** `Authorization: Bearer <JWT>` for staff endpoints; public `qr_token` / `session_token` for Customer QR & Live Table Display endpoints.

---

## 14.2 Existing Flask REST APIs (Verified in Source Code)

### A. Authentication & Profile (`/api/auth/*` — `auth_routes.py`)
| Method | Endpoint | Auth / Role | Purpose |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/signup` | Public | Register Cashier/Staff account (`users` + `employees`) & send 6-digit Resend OTP |
| `POST` | `/api/auth/verify-otp` | Public | Verify 6-digit signup OTP (5-min expiry) |
| `POST` | `/api/auth/resend-otp` | Public | Resend signup OTP email |
| `POST` | `/api/auth/login` | Public | Authenticate verified & approved user; return 8h JWT |
| `GET` | `/api/auth/me` | JWT Required | Return current authenticated user profile |
| `POST` | `/api/auth/forgot-password` | Public | Send password-reset OTP (`scrypt` hashed) via Resend |
| `POST` | `/api/auth/verify-reset-otp` | Public | Verify password-reset OTP |
| `POST` | `/api/auth/reset-password` | Public | Set new password after reset OTP verification |
| `GET` | `/api/auth/profile` | JWT Required | Fetch profile details |
| `PATCH` | `/api/auth/profile` | JWT Required | Update profile & optional Cloudinary image |
| `PATCH` | `/api/auth/profile/password` | JWT Required | Change password |

### B. Kitchen Authentication (`/api/kitchen/auth/*` — `kitchen_auth_routes.py`)
| Method | Endpoint | Auth / Role | Purpose |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/kitchen/auth/signup` | Public | Register `KitchenUser` & send Resend OTP |
| `POST` | `/api/kitchen/auth/verify-otp` | Public | Verify kitchen signup OTP |
| `POST` | `/api/kitchen/auth/resend-otp` | Public | Resend kitchen OTP |
| `POST` | `/api/kitchen/auth/login` | Public | Authenticate verified & approved kitchen staff; return 8h JWT |
| `GET` | `/api/kitchen/auth/me` | JWT Required | Return current kitchen user |

### C. Admin Operations (`/api/admin/*` — `admin_routes.py`)
| Method | Endpoint | Auth / Role | Purpose |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/admin/dashboard` | `admin` | Inventory metrics, low-stock count, active products & sales totals |
| `GET` | `/api/admin/categories` | `admin` | List all categories ordered by `display_order` |
| `GET` | `/api/admin/products` | `admin` | List all products with sales totals and 3-tier stock status |
| `POST` | `/api/admin/products` | `admin` | Create product with optional Cloudinary image upload |
| `PATCH/PUT` | `/api/admin/products/<id>` | `admin` | Update product details/image |
| `PATCH` | `/api/admin/products/<id>/stock` | `admin` | Adjust product quantity & recalculate `stock_status` |
| `DELETE` | `/api/admin/products/<id>` | `admin` | Delete/archive product |
| `GET` | `/api/admin/orders` | `admin` | List all orders |
| `GET/POST` | `/api/admin/tables` | `admin` | List or create `CafeTable` |
| `PATCH/DELETE` | `/api/admin/tables/<id>` | `admin` | Update or delete `CafeTable` |
| `GET` | `/api/admin/employee-requests` | `admin` | List Cashier & Kitchen staff onboarding requests |
| `PATCH` | `/api/admin/employee-requests/<id>/approve` | `admin` | Approve pending staff account |
| `PATCH` | `/api/admin/employee-requests/<id>/reject` | `admin` | Reject pending staff account with reason |
| `PATCH` | `/api/admin/employees/<id>/remove` | `admin` | Soft-remove active staff account |
| `PATCH` | `/api/admin/employees/<id>/restore` | `admin` | Restore removed staff account |
| `GET` | `/api/admin/customers` | `admin` | List aggregated customer records from orders |
| `GET` | `/api/admin/customers/orders` | `admin` | Fetch orders for a specific customer |

### D. Cashier, POS, Payments & Orders (`/api/cashier/*`, `/api/pos/*`, `/api/payments/*`, `/api/orders/*`)
| Method | Endpoint | Auth / Role | Purpose |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/cashier/dashboard` | `cashier` | Cashier summary metrics |
| `GET` | `/api/cashier/orders/history` | `cashier` | Paginated/filtered order history |
| `GET` | `/api/cashier/orders/stats` | `cashier` | Daily order statistics |
| `GET` | `/api/pos/categories` | `cashier`, `admin` | Active categories |
| `GET` | `/api/pos/products` | `cashier`, `admin` | Active products |
| `GET` | `/api/pos/tables` & `/api/tables` | `cashier`, `admin` | Active tables |
| `POST` | `/api/pos/orders` | `cashier` | *(Legacy)* Direct order creation (deprecated in favor of payment-first `/api/payments/*`) |
| `POST` | `/api/payments/create-order` | `cashier` | Create Razorpay order + pending `Order` (`CART`) |
| `POST` | `/api/payments/verify` | `cashier` | Verify Razorpay signature, mark `paid` + `sent_to_kitchen`, deduct stock, email invoice |
| `POST` | `/api/payments/charge-cash` | `cashier` | Confirm cash payment, mark `paid` + `sent_to_kitchen`, deduct stock, email invoice |
| `PATCH` | `/api/orders/<id>/cancel` | `cashier`, `admin` | Cancel order if `kitchen_status == 'to_cook'`; restore stock & reset table |

### E. Kitchen, Coupons, Notifications, Reports & Health
| Method | Endpoint | Auth / Role | Purpose |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/kitchen/orders` | `kitchen`, `admin` | Chronological queue (`status == 'sent_to_kitchen'`) |
| `GET` | `/api/kitchen/menu` | `kitchen`, `admin` | Read-only active menu |
| `GET` | `/api/kitchen/stats` | `kitchen`, `admin` | Counts for `to_cook`, `preparing`, `completed_today` |
| `PATCH` | `/api/kitchen/orders/<id>/status` | `kitchen`, `admin` | Transition `to_cook` → `preparing` → `completed` |
| `POST/GET/DELETE/PATCH` | `/api/coupons/*` | `admin` (`GET` also `cashier`; `/apply` `cashier`) | Coupon CRUD and server-side discount validation |
| `GET/PATCH` | `/api/notifications/*` | JWT Required | Fetch notifications, mark one or all as read |
| `GET` | `/api/reports/*` | `admin` | `summary`, `revenue`, `products`, `customers`, `payments`, `export/csv`, `export/pdf` |
| `GET` | `/api/health` | Public | Service health check |

---

## 14.3 Proposed APIs (To Complete BrewSync PPT Scope)

| Method | Endpoint | Auth / Role | Purpose |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/public/tables/<qr_token>` | Public (QR Token) | Resolve table QR token, validate active table, create/return `QRSession` |
| `GET` | `/api/public/menu` | Public | Return active categories and available products with Cloudinary URLs |
| `POST` | `/api/public/coupons/apply` | Public (QR Session) | Validate coupon and return discounted totals for Customer QR cart |
| `POST` | `/api/public/payments/create-order` | Public (QR Session) | Create Razorpay order + pending `Order` (`order_source='qr'`) |
| `POST` | `/api/public/payments/verify` | Public (QR Session) | Verify Razorpay signature, dispatch to KDS, send PDF invoice email |
| `GET` | `/api/public/orders/<order_number>/status` | Public (Order + Session) | Return live customer order tracker status (`To Cook` / `Preparing` / `Ready`) |
| `GET` | `/api/public/live-display` | Public (Kiosk) | Privacy-first feed returning only `order_number`, `table_name`, and `Preparing`/`Ready` |
| `PATCH` | `/api/pos/tables/<id>/status` | `cashier`, `admin` | Transition table floor state (`available`, `occupied`, `dirty`) |
| `GET` | `/api/admin/tables/<id>/qr` | `admin` | Generate/download printable QR code PNG/SVG for a table |
| `GET` | `/api/public/settings` | Public | Fetch global `theme_mode` (`dark`/`light`) and display settings |
| `PATCH` | `/api/admin/settings/theme` | `admin` | Persist system-wide Dark/Light theme preference |
