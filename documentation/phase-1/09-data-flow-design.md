# 09 — Data Flow Design (DFD Package)

## 9.1 DFD Notation & Data Store Legend

All Data Flow Diagrams follow standard Yourdon/DeMarco notation:
- **External Entities:** Rectangles (`[Entity]`) representing actors or third-party cloud systems.
- **Processes:** Rounded nodes (`(1.0 Process)`) representing system transformations.
- **Data Stores:** Cylinder/bracketed stores (`[(D1 Store)]`). Existing PostgreSQL tables are marked `(Existing)` and proposed tables are marked `(Proposed / Conceptual)`.
- **Data Flows:** Labeled directed arrows showing input/output data movement.

---

## 9.2 Context Diagram (DFD Level 0)

```mermaid
flowchart LR
    CUST["Customer (QR Portal)"]
    CASH["Cashier / Waiter"]
    KITCH["Kitchen Staff"]
    ADM["Admin"]
    PUB["Public Guest (Live Display)"]
    RZP["Razorpay Gateway"]
    CLD["Cloudinary CDN"]
    RES["Resend Email Service"]

    SYS(("0.0<br/>BrewSync<br/>Smart Cafe<br/>POS System"))

    CUST -->|"QR Scan, Cart, Coupon, Payment Callback"| SYS
    SYS -->|"Menu, Bill Summary, Order Status"| CUST

    CASH -->|"Login, Table Action, Assisted Order, Cash/RZP Pay, Cancel"| SYS
    SYS -->|"Floor Map, POS Menu, Receipt/Status, Stats"| CASH

    KITCH -->|"Login, Stage Update (To Cook/Preparing/Ready)"| SYS
    SYS -->|"Paid Kitchen Queue, Urgency Cues, Stats"| KITCH

    ADM -->|"Login, Product/Table/Coupon CRUD, Staff Approval, Theme"| SYS
    SYS -->|"Chart.js Analytics, Stock Alerts, CSV/PDF Reports"| ADM

    SYS -->|"Order # + Table # + Ready Status (No PII/Items)"| PUB

    SYS <-->|"Order Create & Signature Verify"| RZP
    SYS <-->|"Image Upload & CDN URL"| CLD
    SYS -->|"OTP & Itemized Invoice Email"| RES
```

---

## 9.3 DFD Level 1 — Core Subsystems

```mermaid
flowchart TB
    CUST["Customer"] --> P2
    CASH["Cashier / Waiter"] --> P1 & P2 & P3 & P6
    KITCH["Kitchen Staff"] --> P1 & P4
    ADM["Admin"] --> P1 & P5 & P6
    RZP["Razorpay"] <--> P3
    RES["Resend"] <-- P1 & P3
    CLD["Cloudinary"] <-- P5

    P1(("1.0<br/>Authentication<br/>& RBAC"))
    P2(("2.0<br/>Order & Cart<br/>Capture"))
    P3(("3.0<br/>Payment-First<br/>Verification"))
    P4(("4.0<br/>Kitchen & Stock<br/>Processing"))
    P5(("5.0<br/>Admin, Catalog<br/>& BI Reports"))
    P6(("6.0<br/>Table & Live<br/>Display Sync"))

    D1[("D1: users / kitchen_users (Existing)")]
    D2[("D2: products / categories (Existing)")]
    D3[("D3: orders / order_items (Existing)")]
    D4[("D4: tables (Existing)")]
    D5[("D5: coupons (Existing)")]
    D6[("D6: notifications (Existing)")]
    D7[("D7: qr_sessions / system_settings (Proposed)")]

    P1 <--> D1
    P2 <--> D2 & D3 & D4 & D5 & D7
    P3 <--> D3 & D5
    P3 -->|"Confirmed Paid Order"| P4
    P4 <--> D2 & D3 & D6
    P5 <--> D1 & D2 & D4 & D5 & D6 & D7
    P6 <--> D3 & D4 & D7
    P6 -->|"Order # & Table #"| PUB["Live Table Display"]
```

---

## 9.4 DFD Level 2 — Admin Operations

```mermaid
flowchart LR
    ADM["Admin"] --> P51(("5.1<br/>Product &<br/>Stock CRUD"))
    ADM --> P52(("5.2<br/>Staff Approval<br/>Management"))
    ADM --> P53(("5.3<br/>Coupon & Table<br/>Configuration"))
    ADM --> P54(("5.4<br/>BI Analytics &<br/>CSV/PDF Export"))
    ADM --> P55(("5.5<br/>System Theme<br/>Control (Proposed)"))

    P51 <-->|"Product & Stock"| D2[("products / categories")]
    P51 -->|"Image File"| CLD["Cloudinary"]
    P51 -->|"Low Stock Alert"| D6[("notifications")]
    P52 <-->|"Approve / Reject / Remove"| D1[("users / kitchen_users")]
    P53 <-->|"Coupon Rules"| D5[("coupons")]
    P53 <-->|"Tables & QR Tokens"| D4[("tables")]
    P54 <--|"Paid Orders & Metrics"| D3[("orders / order_items")]
    P54 -->|"CSV / PDF / Chart Data"| ADM
    P55 <-->|"theme_mode"| D7[("system_settings (Proposed)")]
```

---

## 9.5 DFD Level 2 — Customer Ordering *(Proposed)*

```mermaid
flowchart LR
    CUST["Customer"] -->|"Scan QR Token"| P21(("2.1<br/>QR Table<br/>Resolution"))
    P21 <-->|"Validate qr_token"| D4[("tables")]
    P21 <-->|"Create Session"| D7[("qr_sessions (Proposed)")]
    P21 -->|"Table Context"| CUST

    CUST -->|"Browse & Filter"| P22(("2.2<br/>Public Menu<br/>& Stock Check"))
    P22 <--|"Active Items & Images"| D2[("products / categories")]

    CUST -->|"Items + Coupon"| P23(("2.3<br/>Cart & Coupon<br/>Calculation"))
    P23 <--|"Validate Coupon"| D5[("coupons")]
    P23 -->|"Subtotal, Discount, 5% GST"| CUST

    CUST -->|"Checkout + Customer Info"| P24(("2.4<br/>Create Pending<br/>Order"))
    P24 -->|"status=CART, pending"| D3[("orders / order_items")]
    P24 -->|"Redirect to Payment 3.0"| PAY["Payment Processing (3.0)"]
```

---

## 9.6 DFD Level 2 — Cashier POS

```mermaid
flowchart LR
    CASH["Cashier / Waiter"] --> P25(("2.5<br/>Floor Map &<br/>Table Select"))
    P25 <-->|"Table Status"| D4[("tables")]

    CASH -->|"Items + Qty + Coupon"| P26(("2.6<br/>Assisted Cart<br/>& Totaling"))
    P26 <--|"Active Products"| D2[("products")]
    P26 <--|"Coupon Rules"| D5[("coupons")]

    CASH -->|"Pay (Razorpay/Cash)"| PAY["Payment Processing (3.0)"]

    CASH -->|"Cancel Request"| P27(("2.7<br/>Controlled<br/>Cancellation"))
    P27 <-->|"Check kitchen_status == to_cook"| D3[("orders")]
    P27 -->|"Restore Stock"| D2
    P27 -->|"Reset Table available"| D4
    P27 -->|"Cancel Notification"| D6[("notifications")]
```

---

## 9.7 DFD Level 2 — Kitchen Processing

```mermaid
flowchart LR
    KITCH["Kitchen Staff"] --> P41(("4.1<br/>Fetch Paid<br/>KDS Queue"))
    P41 <--|"status=sent_to_kitchen & paid"| D3[("orders / order_items")]
    P41 -->|"Chronological Tickets + Urgency"| KITCH

    KITCH -->|"Tap Start Preparing / Ready"| P42(("4.2<br/>Stage<br/>Transition"))
    P42 <-->|"Update kitchen_status & timestamps"| D3

    P42 -->|"On Preparing (PPT Target)"| P43(("4.3<br/>Auto Inventory<br/>Deduction"))
    P43 <-->|"Decrement quantity & stock_status"| D2[("products")]
    P43 -->|"Low Stock <= 5"| D6[("notifications")]

    P42 -->|"Preparing / Completed Alert"| D6
    P42 -->|"Updated Status"| LTD["Live Table Display (6.0)"]
```

---

## 9.8 DFD Level 2 — Payment Processing

```mermaid
flowchart LR
    ACTOR["Customer / Cashier"] --> P31(("3.1<br/>Initialize<br/>Payment"))
    P31 -->|"Create Order (INR Paise)"| RZP["Razorpay API"]
    RZP -->|"razorpay_order_id"| P31
    P31 -->|"Save CART + pending"| D3[("orders")]

    ACTOR -->|"Razorpay Signature"| P32(("3.2<br/>Verify HMAC<br/>Signature"))
    P32 <-->|"verify_payment_signature()"| RZP
    P32 -->|"Update paid + sent_to_kitchen"| D3

    CASH["Cashier"] -->|"Cash Collected"| P33(("3.3<br/>Confirm Cash<br/>Payment"))
    P33 -->|"Insert paid + sent_to_kitchen"| D3

    P32 & P33 -->|"Increment used_count"| D5[("coupons")]
    P32 & P33 -->|"Deduct / Reserve Stock"| D2[("products")]
    P32 & P33 -->|"Async Itemized Invoice"| RES["Resend Email SDK"]
```

---

## 9.9 DFD Level 2 — Table Management

```mermaid
flowchart LR
    ADM["Admin"] -->|"Create/Edit/Delete Table"| P61(("6.1<br/>Table Layout<br/>& QR Setup"))
    P61 <-->|"Table Config & qr_token"| D4[("tables")]

    CASH["Cashier / Waiter"] -->|"Seat / Mark Served / Clean"| P62(("6.2<br/>Floor State<br/>Transitions"))
    P62 <-->|"available / occupied / dirty"| D4

    KDS["Kitchen (4.0)"] -->|"kitchen_status"| P63(("6.3<br/>Live Table<br/>Display Feed"))
    P63 <--|"Active Paid Orders"| D3[("orders")]
    P63 <--|"Table Names"| D4
    P63 -->|"Order # + Table # + Stage"| PUB["Live Table Display"]
```
