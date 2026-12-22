# 16 — Security and Validation Design

## 16.1 Four-Layer Security Architecture

As specified in `Cafe_POS_Final_PPT.pptx` (Slide 8) and verified in `backend/app/`, BrewSync enforces a **4-Layer Security Model**:

| Layer | Mechanism | Implementation Status | Details |
| :--- | :--- | :--- | :--- |
| **Layer 1** | **Resend Email OTP** | Existing | 6-digit numeric OTP sent via Resend SDK on staff signup and password reset; expires in 5 minutes. |
| **Layer 2** | **Werkzeug `scrypt`** | Existing | `generate_password_hash(..., method='scrypt')` hashes all user passwords and password-reset OTPs (`reset_otp_hash`). |
| **Layer 3** | **JWT-Extended** | Existing | Signed HS256 JWT access tokens with 8-hour default expiry (`JWT_ACCESS_TOKEN_HOURS=8`) embedding `role` claims. |
| **Layer 4** | **Custom Flask RBAC** | Existing | `@roles_required('admin' | 'cashier' | 'kitchen')` decorator verifies JWT and enforces role authorization (`HTTP 403` on mismatch). |

---

## 16.2 Authentication, Approval & JWT Lifecycle

1. **Registration Gate:** Staff (`cashier` or `kitchen`) must complete **both** Email OTP verification (`is_verified = True`) **and** Admin approval (`approval_status = 'approved'`) before `POST /api/auth/login` or `POST /api/kitchen/auth/login` issues a JWT.
2. **Token Lifecycle:** Issued on login; sent by Axios interceptor in `Authorization: Bearer <token>`; expired/invalid/missing tokens return standardized `HTTP 401` responses via `register_jwt_handlers()` in `backend/app/__init__.py`.
3. **Frontend Route Guards:** `ProtectedRoute.jsx` in `admin`, `cashier`, and `kitchen` portals validates presence of token and matching role before rendering protected routes.

---

## 16.3 Payment Verification & Financial Integrity

- **Server-Side Price & Coupon Authority:** Product prices, GST (5%), and coupon discounts are always recalculated on the Flask server (`_normalize_items`, `calculate_totals`, `payment_controller.py`); client-submitted totals are ignored.
- **Razorpay Cryptographic Verification:** `verify_payment()` validates `razorpay_order_id`, `razorpay_payment_id`, and `razorpay_signature` via `client.utility.verify_payment_signature()` using `RAZORPAY_SECRET` before transitioning an order to `paid` and `sent_to_kitchen`.
- **Prep-Stage Cancellation Lock:** `cancel_order()` enforces `order.kitchen_status == 'to_cook'`, preventing unauthorized post-prep cancellations.

---

## 16.4 Proposed Security Controls (For New Portals)

1. **QR Session Token Scoping:** Customer QR sessions use an opaque, time-bounded `session_token` bound to a single `table_id`, preventing cross-table tampering or access to staff endpoints.
2. **Public Display Data Minimization:** `GET /api/public/live-display` strictly projects `order_number`, `table_name`, and `status`, stripping all customer PII (`customer_name`, `customer_email`, `customer_phone`) and order items.
3. **Rate Limiting (Recommended):** Apply request rate limiting on `/api/auth/*` OTP/login endpoints and `/api/public/*` guest checkout endpoints to mitigate brute-force and abuse.
4. **Secret Management:** All credentials (`DATABASE_URL`, `JWT_SECRET_KEY`, `RAZORPAY_SECRET`, `RESEND_API_KEY`, `CLOUDINARY_API_SECRET`) reside strictly in `.env` and are never committed to version control.
