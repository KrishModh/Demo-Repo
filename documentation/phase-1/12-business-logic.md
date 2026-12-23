# 12 — Business Logic Design

This document specifies the 12-point business logic for every module across all five BrewSync portals, authentication, payments, inventory, notifications, and reporting.

---

## 12.1 Customer QR Table Identification & Menu Browsing *(Proposed)*
1. **Feature Overview:** Automatically binds a guest's mobile browser to a physical cafe table via QR code and serves the live menu.
2. **Actor:** Customer (Guest).
3. **Preconditions:** Table exists in `tables` with `is_active = True` and a valid `qr_token`.
4. **Input:** `qr_token` from URL query/path.
5. **Processing Steps:** Lookup `CafeTable` by `qr_token`; create/reuse active `QRSession`; query active `Category` and `Product` records (`is_active = True`).
6. **Validation Rules:** Reject unknown, inactive, or deleted `qr_token` with HTTP 404/422.
7. **Business Rules:** Out-of-stock products (`quantity <= 0`) remain visible as `OUT_OF_STOCK` (`isAvailable = False`) but cannot be added to cart.
8. **Database Operations:** `SELECT` on `tables`, `categories`, `products`; `INSERT` on `qr_sessions`.
9. **API Communication:** `GET /api/public/tables/<qr_token>` and `GET /api/public/menu`.
10. **Output:** Table metadata (`table_name`, `seat_capacity`), `session_token`, and categorized menu JSON.
11. **Exception Handling:** Invalid QR displays a friendly "Table QR unavailable — please ask staff for assistance" screen.
12. **Expected Result:** Guest is bound to the exact table without manual table selection.

---

## 12.2 Customer & Cashier Cart, Coupon & Tax Calculation *(Existing + Proposed QR)*
1. **Feature Overview:** Computes line totals, coupon discounts, 5% GST, and `final_total` server-side.
2. **Actor:** Customer (Proposed) / Cashier.
3. **Preconditions:** Non-empty cart with valid `product_id` and `quantity > 0`.
4. **Input:** `items[]` (`product_id`, `quantity`, optional `notes`), optional `coupon_code`.
5. **Processing Steps:** Normalize items against `Product`; sum `subtotal`; validate coupon (`is_active`, `expiry_date`, `used_count < max_usage`, `subtotal >= min_order_amount`); compute `discount_amount` (capped at `subtotal`); calculate `gst = (subtotal - discount_amount) * 0.05`; compute `final_total = subtotal - discount_amount + gst`.
6. **Validation Rules:** Quantity must be `> 0` and `<= product.quantity`; expired or maxed-out coupons return HTTP 422.
7. **Business Rules:** Server-side price lookup is authoritative—client-submitted prices are never trusted.
8. **Database Operations:** `SELECT` on `products`, `coupons`.
9. **API Communication:** `POST /api/coupons/apply` (Cashier) / `POST /api/public/coupons/apply` (Customer Proposed).
10. **Output:** `subtotal`, `discount_amount`, `gst`, `final_total`.
11. **Exception Handling:** Insufficient stock returns `Only X <Product> left in stock.` (HTTP 422).
12. **Expected Result:** Accurate, tamper-proof billing totals.

---

## 12.3 Payment-First Razorpay Checkout & Verification *(Existing Cashier / Proposed Customer)*
1. **Feature Overview:** Enforces online payment confirmation before dispatching any order to the KDS.
2. **Actor:** Customer / Cashier.
3. **Preconditions:** Validated table, items, customer contact info (`name`, `email`, `phone`), and configured Razorpay keys.
4. **Input:** Checkout payload → Razorpay modal callback (`razorpay_order_id`, `razorpay_payment_id`, `razorpay_signature`).
5. **Processing Steps:**
   - Step A (`create-order`): Create Razorpay order in paise (`int(final_total * 100)`); save `Order` with `status=CART`, `payment_status='pending'`, and `OrderItem` rows.
   - Step B (`verify`): Verify HMAC signature via `client.utility.verify_payment_signature()`; fetch payment method; update `payment_status='paid'`, `status=OrderStatus.SENT_TO_KITCHEN`, `paid_at=now()`; deduct stock; increment `coupon.used_count`; commit; trigger async invoice email.
6. **Validation Rules:** Missing signature params → HTTP 422; invalid signature → HTTP 400.
7. **Business Rules:** **No successful payment = no KDS dispatch.**
8. **Database Operations:** `INSERT` `orders`, `order_items`; `UPDATE` `orders`, `products`, `coupons`, `tables` (`occupied`).
9. **API Communication:** `POST /api/payments/create-order` & `/verify` (Cashier); `POST /api/public/payments/create-order` & `/verify` (Customer Proposed).
10. **Output:** Finalized `Order` JSON (`status='sent_to_kitchen'`, `payment_status='paid'`).
11. **Exception Handling:** Stock conflict at verification rolls back transaction and returns HTTP 409.
12. **Expected Result:** Paid order enters KDS `To Cook` queue and customer receives invoice.

---

## 12.4 Cashier Cash Payment-First Dispatch *(Existing)*
1. **Feature Overview:** Allows Cashier to collect cash at the counter/table and immediately dispatch the order to KDS.
2. **Actor:** Cashier (`role = 'cashier'`).
3. **Preconditions:** Authenticated Cashier JWT; valid table, items, and customer details.
4. **Input:** `table_id`, `items[]`, `customer_name`, `customer_email`, `customer_phone`, optional `coupon_code`.
5. **Processing Steps:** Validate table, items, and coupon; create `Order` with `status=SENT_TO_KITCHEN`, `payment_status='paid'`, `payment_method='cash'`, `payment_id='CASH-<UUID>'`; deduct stock; increment coupon; commit; trigger async invoice email.
6. **Validation Rules:** All customer and cart fields required (HTTP 422 if missing).
7. **Business Rules:** Only Cashiers (never Customers) can invoke cash payment.
8. **Database Operations:** Atomic `INSERT` (`orders`, `order_items`) + `UPDATE` (`products`, `coupons`, `tables`).
9. **API Communication:** `POST /api/payments/charge-cash`.
10. **Output:** HTTP 201 with confirmed `Order` object.
11. **Exception Handling:** DB error or stock shortage triggers `db.session.rollback()` (HTTP 409/500).
12. **Expected Result:** Cash order enters KDS immediately with receipt emailed.

---

## 12.5 Controlled Order Cancellation *(Existing)*
1. **Feature Overview:** Prevents revenue leakage and food waste by locking cancellations once kitchen prep begins.
2. **Actor:** Cashier or Admin.
3. **Preconditions:** Order exists and is not already cancelled.
4. **Input:** `order_id`.
5. **Processing Steps:** Check `order.kitchen_status`; if `'to_cook'`, restore product quantities (`product.quantity += item.quantity`), recalculate `stock_status`, set `order.status = CANCELLED`, `kitchen_status = 'cancelled'`, reset `table.status = 'available'`, and emit `order_cancelled` notification.
6. **Validation Rules:** If `kitchen_status in ['preparing', 'completed']`, reject with HTTP 400 (`Order already accepted by kitchen.`).
7. **Business Rules:** Cancellation is strictly locked once `Preparing` starts.
8. **Database Operations:** `UPDATE` `orders`, `products`, `tables`; `INSERT` `notifications`.
9. **API Communication:** `PATCH /api/orders/<order_id>/cancel`.
10. **Output:** HTTP 200 with updated `Order` JSON.
11. **Exception Handling:** Missing order → HTTP 404; already cancelled → HTTP 400.
12. **Expected Result:** Safe pre-prep cancellation with full inventory restoration.

---

## 12.6 Kitchen Display System (KDS) Progression & Stock Sync *(Existing + PPT Reconciliation)*
1. **Feature Overview:** Manages chronological kitchen preparation from `To Cook` → `Preparing` → `Ready`.
2. **Actor:** Kitchen Staff (`role = 'kitchen'`) or Admin.
3. **Preconditions:** Order has `status = 'sent_to_kitchen'` and `payment_status = 'paid'`.
4. **Input:** `order_id`, target `status` (`'to_cook' | 'preparing' | 'completed'`).
5. **Processing Steps:** Update `order.kitchen_status`; set `kitchen_started_at` on `'preparing'` (and ensure `deduct_order_inventory()` has executed per PPT Slide 5/8); set `kitchen_completed_at` on `'completed'` (displayed as `Ready`); emit `preparing` or `completed` notification.
6. **Validation Rules:** Reject invalid status values with HTTP 422.
7. **Business Rules:** `deduct_order_inventory()` is idempotent (`order.inventory_deducted` flag prevents double deduction). Low-stock notifications fire when `quantity <= 5`.
8. **Database Operations:** `UPDATE` `orders`, `products`; `INSERT` `notifications`.
9. **API Communication:** `GET /api/kitchen/orders`, `GET /api/kitchen/stats`, `PATCH /api/kitchen/orders/<id>/status`.
10. **Output:** Updated `Order` JSON; refreshed Live Table Display state.
11. **Exception Handling:** Missing order → HTTP 404; DB failure → rollback + HTTP 500.
12. **Expected Result:** Synchronized kitchen workflow, accurate stock, and live guest visibility.

---

## 12.7 Live Table Display Feed *(Proposed)*
1. **Feature Overview:** Displays real-time preparation status publicly without exposing order contents or customer PII.
2. **Actor:** Public Screen / Cafe Guests.
3. **Preconditions:** At least one active paid order in `to_cook`, `preparing`, or `completed` (`Ready`) state.
4. **Input:** Automated 5-second poll request.
5. **Processing Steps:** Query active paid `Order` rows joined with `CafeTable`; project strictly `order_number`, `table_name`, and mapped display status (`Preparing` vs. `Ready to Serve`).
6. **Validation Rules:** Exclude `CART`, `CANCELLED`, and `unpaid` orders.
7. **Business Rules:** **Privacy-first projection:** never serialize `items`, `total`, `customer_name`, `customer_email`, or `customer_phone`.
8. **Database Operations:** Read-only `SELECT` on `orders` and `tables`.
9. **API Communication:** `GET /api/public/live-display`.
10. **Output:** `{ preparing: [...], ready: [...], synced_at: ISO8601 }`.
11. **Exception Handling:** Network failure shows `Reconnecting...` badge without clearing last known state.
12. **Expected Result:** Guests see when their table's order is ready for pickup/service.

---

## 12.8 Table Floor Map Management *(Partial)*
1. **Feature Overview:** Tracks physical table lifecycle (`Empty` → `Occupied` → `Dirty` → `Empty`).
2. **Actor:** Cashier / Waiter, Admin.
3. **Preconditions:** Active `CafeTable` record.
4. **Input:** `table_id`, target `status` (`available` / `occupied` / `dirty`).
5. **Processing Steps:** Validate transition; update `CafeTable.status`; return updated floor map.
6. **Validation Rules:** Only valid status enums allowed.
7. **Business Rules:** Paid order placement sets table `occupied`; marking order served/guest departed sets `dirty`; cleaning sets `available` (`Empty`).
8. **Database Operations:** `UPDATE` `tables`.
9. **API Communication:** `GET /api/pos/tables`, `PATCH /api/pos/tables/<id>/status` *(Proposed)*, `POST/PATCH/DELETE /api/admin/tables`.
10. **Output:** Updated table list with active order/kitchen badge.
11. **Exception Handling:** Cannot delete a table with active kitchen orders.
12. **Expected Result:** Zero confusion over table availability or cleanup status.

---

## 12.9 Admin Inventory, Staff Approvals, Coupons, Reports & Theme *(Existing + Proposed)*
1. **Inventory & Cloudinary:** Admin creates/updates products; images upload to Cloudinary CDN (`cloudinary_service.py`); `stock_status` auto-computes (`IN_STOCK` > 5, `LOW_STOCK` 1–5, `OUT_OF_STOCK` 0).
2. **Staff Approvals:** New Cashier (`users`) and Kitchen (`kitchen_users`) signups require Email OTP verification + Admin approval (`PATCH /api/admin/employee-requests/<id>/approve` or `/reject`) before JWT login succeeds.
3. **Coupons:** Admin configures `percentage` or `fixed` coupons with `min_order_amount`, `expiry_date`, and `max_usage`.
4. **Reports & Chart.js:** `reports_controller.py` aggregates paid, non-cancelled orders by `date_range`, `cashier_id`, `table_id`, `payment_method`, and `product_id`, powering Chart.js visualizations *(Proposed)* and CSV/ReportLab PDF exports *(Existing)*.
5. **System-Wide Theme Control *(Proposed)*:** Admin toggles `theme_mode` (`dark` / `light`) via `PATCH /api/settings/theme`; all 5 portals fetch `GET /api/public/settings` on boot to apply consistent theming.
