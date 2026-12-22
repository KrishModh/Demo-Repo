# 10 — UML Design

## 10.1 Use Case Diagram

```mermaid
flowchart LR
    CUST(["Customer (Guest)"])
    CASH(["Cashier / Waiter"])
    KITCH(["Kitchen Staff"])
    ADM(["Admin"])
    PUB(["Public Guest"])

    subgraph SYS["BrewSync Smart Cafe Ecosystem"]
        UC1["Scan Table QR & Browse Menu (Proposed)"]
        UC2["Manage Cart & Apply Coupon"]
        UC3["Pay via Razorpay (Pay-First)"]
        UC4["Track Live Order Status (Proposed)"]
        UC5["Manage Floor Map (Empty/Occupied/Dirty)"]
        UC6["Create Assisted POS Order & Collect Cash/RZP"]
        UC7["Cancel Pre-Prep Order"]
        UC8["Process KDS Queue (To Cook -> Preparing -> Ready)"]
        UC9["View Live Table Display (Proposed)"]
        UC10["Manage Products, Stock & Categories"]
        UC11["Approve / Reject / Manage Staff"]
        UC12["Configure Tables, QR Codes & Coupons"]
        UC13["View Chart.js Analytics & Export CSV/PDF"]
        UC14["Control System-Wide Dark/Light Theme (Proposed)"]
        UC15["Staff Signup, Email OTP & JWT Login"]
    end

    CUST --> UC1 & UC2 & UC3 & UC4
    CASH --> UC15 & UC5 & UC6 & UC2 & UC3 & UC7
    KITCH --> UC15 & UC8
    PUB --> UC9
    ADM --> UC15 & UC10 & UC11 & UC12 & UC13 & UC14
```

---

## 10.2 Activity Diagrams

### 10.2.1 Customer QR Ordering Activity *(Proposed)*

```mermaid
flowchart TD
    S([Start]) --> A["Scan Table QR Code"]
    A --> B{"Valid Active Table?"}
    B -->|No| ERR["Show Invalid/Inactive Table Error"] --> Z([End])
    B -->|Yes| C["Bind Table Session & Load Public Menu"]
    C --> D["Add Items to Cart & Optional Coupon"]
    D --> E["Enter Name, Email, Phone"]
    E --> F["Initiate Razorpay Checkout"]
    F --> G{"Signature Verified?"}
    G -->|No| FAIL["Keep Order Pending / Show Retry"] --> F
    G -->|Yes| H["Set status=sent_to_kitchen, payment_status=paid"]
    H --> I["Send Invoice Email (Async) & Dispatch to KDS"]
    I --> J["Show Live Order Tracker (To Cook -> Preparing -> Ready)"]
    J --> Z
```

### 10.2.2 Payment Confirmation Activity (Razorpay & Cash)

```mermaid
flowchart TD
    S([Start]) --> M{"Payment Method?"}
    M -->|Razorpay| R1["Create Razorpay Order (INR Paise)"]
    R1 --> R2["Save Order (status=CART, payment_status=pending)"]
    R2 --> R3["Customer Completes Checkout Modal"]
    R3 --> R4["Verify HMAC Signature via Razorpay SDK"]
    R4 --> R5{"Valid Signature?"}
    R5 -->|No| R6["Return HTTP 400 Verification Failed"] --> Z([End])
    R5 -->|Yes| OK["Mark paid + sent_to_kitchen"]
    M -->|Cash (Cashier Only)| C1["Validate Table, Items & Coupon"]
    C1 --> OK
    OK --> INV["Deduct/Confirm Stock & Increment Coupon used_count"]
    INV --> EM["Trigger Async Resend Invoice Email"]
    EM --> Z
```

### 10.2.3 Cashier Order Creation & Cancellation Activity

```mermaid
flowchart TD
    S([Start]) --> L["Cashier Logs In (JWT)"]
    L --> FM["View Floor Map (Empty / Occupied / Dirty)"]
    FM --> SEL["Select Table & Add Menu Items to Cart"]
    SEL --> CPN["Apply Coupon (Optional) & Enter Customer Info"]
    CPN --> PAY{"Collect Payment"}
    PAY -->|Cash| PC["POST /api/payments/charge-cash"]
    PAY -->|Razorpay| PR["POST /api/payments/create-order -> /verify"]
    PC & PR --> KDS["Order Dispatched to KDS (To Cook)"]
    KDS --> CAN{"Cancel Requested?"}
    CAN -->|No| Z([End])
    CAN -->|Yes| CHK{"kitchen_status == to_cook?"}
    CHK -->|No (Preparing/Ready)| LOCK["Reject HTTP 400: Prep Already Started"] --> Z
    CHK -->|Yes| REST["Cancel Order, Restore Stock & Reset Table"] --> Z
```

### 10.2.4 Kitchen Order Processing Activity

```mermaid
flowchart TD
    S([Start]) --> L["Kitchen Staff Logs In (JWT)"]
    L --> Q["Poll Paid KDS Queue (status=sent_to_kitchen)"]
    Q --> V["View Tickets Sorted Chronologically + Urgency Cues"]
    V --> T1["Tap 'Start Preparing' (to_cook -> preparing)"]
    T1 --> SD["Record kitchen_started_at & Sync Stock Deduction"]
    SD --> N1["Emit 'preparing' Notification & Update Live Display"]
    N1 --> T2["Tap 'Mark Ready' (preparing -> completed/Ready)"]
    T2 --> N2["Record kitchen_completed_at, Emit 'completed' & Show Ready on Live Display"]
    N2 --> Z([End])
```

### 10.2.5 Admin Product Management & Table Status Activity

```mermaid
flowchart LR
    subgraph ADM_ACT["Admin Product Management"]
        AS([Start]) --> A1["Open Inventory Tab"]
        A1 --> A2["Fill Product Form + Image"]
        A2 --> A3["Upload Image to Cloudinary CDN"]
        A3 --> A4["Save Product & Compute Stock Status"]
        A4 --> A5{"quantity <= 5?"}
        A5 -->|Yes| A6["Create Low Stock Notification"]
        A5 -->|No| AE([End])
        A6 --> AE
    end

    subgraph TBL_ACT["Table Status Management"]
        TS([Start]) --> T1["Table Empty (available)"]
        T1 -->|"Order Paid"| T2["Table Occupied (Paid·To Cook/Prep/Ready)"]
        T2 -->|"Order Served & Guest Leaves"| T3["Table Dirty (dirty)"]
        T3 -->|"Staff Marks Clean"| T1
    end
```

---

## 10.3 Sequence Diagrams

### 10.3.1 Customer QR Ordering & Payment-First Sequence *(Proposed)*

```mermaid
sequenceDiagram
    actor Guest as Customer
    participant QR as Customer QR Portal
    participant API as Flask API
    participant RZP as Razorpay
    participant DB as PostgreSQL
    participant RES as Resend
    participant KDS as KDS & Live Display

    Guest->>QR: Scan Table QR (/menu?table=TOKEN)
    QR->>API: GET /api/public/tables/TOKEN
    API->>DB: Verify active CafeTable & create QRSession
    DB-->>API: Table & Session Info
    API-->>QR: Table Context + Public Menu

    Guest->>QR: Add items, apply coupon, enter contact info
    Guest->>QR: Click "Pay & Order"
    QR->>API: POST /api/public/payments/create-order
    API->>RZP: client.order.create(amount_paise, INR)
    RZP-->>API: razorpay_order_id
    API->>DB: Insert Order (status=CART, payment_status=pending)
    API-->>QR: { order_id, razorpay_key, amount }

    Guest->>RZP: Complete Payment in Razorpay Modal
    RZP-->>QR: { razorpay_payment_id, razorpay_signature }
    QR->>API: POST /api/public/payments/verify
    API->>RZP: verify_payment_signature()
    RZP-->>API: Valid
    API->>DB: Update Order (paid, sent_to_kitchen), deduct stock, commit
    API-)RES: Async send_invoice_email(order)
    API-->>QR: 200 OK (Order Confirmed)
    KDS->>API: Poll /api/kitchen/orders & /api/public/live-display
    API-->>KDS: New Paid Ticket in TO COOK
```

### 10.3.2 Authentication & Staff Approval Sequence *(Existing)*

```mermaid
sequenceDiagram
    actor Staff as Cashier / Kitchen Staff
    participant UI as Staff Portal
    participant API as Flask Auth API
    participant DB as PostgreSQL
    participant RES as Resend SDK
    actor Admin as Admin

    Staff->>UI: Submit Signup Form
    UI->>API: POST /api/auth/signup (or /api/kitchen/auth/signup)
    API->>DB: Save User (scrypt hash, is_verified=False, approval_status=pending)
    API->>RES: Send 6-digit OTP (5-min expiry)
    API-->>UI: 201 Created

    Staff->>UI: Enter 6-digit OTP
    UI->>API: POST /api/auth/verify-otp
    API->>DB: Set is_verified=True
    API-->>UI: Verified (Awaiting Admin Approval)

    Admin->>UI: Approve Staff Request
    UI->>API: PATCH /api/admin/employee-requests/<id>/approve
    API->>DB: Set approval_status='approved'

    Staff->>UI: Login with Email & Password
    UI->>API: POST /api/auth/login
    API->>DB: Check password (scrypt), is_verified, approval_status, is_active
    API-->>UI: 200 OK + 8h JWT (with role claim)
```

---

## 10.4 Class Diagram (Existing SQLAlchemy + Proposed Conceptual Classes)

```mermaid
classDiagram
    class User {
        +int id PK
        +string name
        +string email
        +string password_hash
        +UserRole role
        +bool is_active
        +bool is_verified
        +string approval_status
        +set_password(pw)
        +check_password(pw)
    }

    class Employee {
        +int id PK
        +int user_id FK
        +string cafe_name
        +string employee_code
        +string phone
        +string profile_image_url
    }

    class KitchenUser {
        +int id PK
        +string name
        +string email
        +string password_hash
        +string role
        +string employee_code
        +bool is_verified
        +string approval_status
    }

    class CafeTable {
        +int id PK
        +string table_name
        +int seat_capacity
        +bool is_active
        +string status
        +string qr_token [Proposed]
    }

    class Category {
        +int id PK
        +string name
        +string slug
        +int display_order
    }

    class Product {
        +int id PK
        +int category_id FK
        +string name
        +string image_url
        +decimal price
        +int quantity
        +string stock_status
        +bool is_active
    }

    class Order {
        +int id PK
        +string order_number
        +int table_id FK
        +int cashier_id FK
        +OrderStatus status
        +decimal subtotal
        +decimal gst
        +decimal discount_amount
        +decimal final_total
        +string payment_status
        +string payment_method
        +string kitchen_status
        +bool inventory_deducted
    }

    class OrderItem {
        +int id PK
        +int order_id FK
        +int product_id FK
        +string product_name
        +int quantity
        +decimal unit_price
        +decimal line_total
    }

    class Coupon {
        +int id PK
        +string code
        +string discount_type
        +decimal discount_value
        +decimal min_order_amount
        +int max_usage
        +int used_count
        +bool is_active
    }

    class Notification {
        +int id PK
        +string title
        +string message
        +string type
        +bool is_read
    }

    class QRSession {
        <<Proposed>>
        +int id PK
        +int table_id FK
        +string session_token
        +datetime expires_at
        +bool is_active
    }

    class SystemSettings {
        <<Proposed>>
        +int id PK
        +string theme_mode
        +int urgent_threshold_mins
        +datetime updated_at
    }

    User "1" -- "0..1" Employee : has
    User "1" -- "0..*" Order : processes
    CafeTable "1" -- "0..*" Order : hosts
    CafeTable "1" -- "0..*" QRSession : binds
    Category "1" -- "0..*" Product : groups
    Order "1" *-- "1..*" OrderItem : contains
    Product "0..1" -- "0..*" OrderItem : referenced_in
```

---

## 10.5 Component & Deployment Diagrams

### 10.5.1 Component Diagram

```mermaid
flowchart TB
    subgraph FE["Frontend SPAs (React 18 + Vite)"]
        FE_CUST["Customer QR App (Proposed)"]
        FE_CASH["Cashier POS App (Existing)"]
        FE_KDS["Kitchen KDS App (Existing)"]
        FE_LTD["Live Table Display App (Proposed)"]
        FE_ADM["Admin Dashboard App (Existing)"]
    end

    subgraph BE["Flask Backend (backend/app)"]
        RT["Blueprints / Routes"]
        MW["JWT & RBAC Middleware"]
        CTRL["Controllers"]
        SVC["Services (Cloudinary, Resend, Razorpay)"]
        MDL["SQLAlchemy Models"]
    end

    FE_CUST & FE_CASH & FE_KDS & FE_LTD & FE_ADM -->|Axios REST JSON| RT
    RT --> MW --> CTRL --> MDL
    CTRL --> SVC
    MDL --> PG[("PostgreSQL")]
```

### 10.5.2 Deployment Diagram

```mermaid
flowchart LR
    subgraph CLIENTS["Client Devices"]
        MOB["Customer Mobile Browser<br/>(QR Portal)"]
        POS_TAB["Cashier Tablet/PC<br/>(POS Portal)"]
        KDS_MON["Kitchen Monitor<br/>(KDS Portal)"]
        TV["Cafe Wall TV/Kiosk<br/>(Live Table Display)"]
        ADM_PC["Admin Laptop<br/>(Admin Dashboard)"]
    end

    subgraph WEB["Frontend Hosting (Static CDN / Vite Build)"]
        CDN["React 18 Static Bundles"]
    end

    subgraph APP_SRV["Application Server (Gunicorn + Flask 3.1)"]
        FLASK["BrewSync Flask API (:5000)"]
    end

    subgraph DATA_EXT["Managed Data & Cloud"]
        PG[("PostgreSQL DB")]
        RZP["Razorpay Cloud"]
        CLD["Cloudinary CDN"]
        RES["Resend API"]
    end

    MOB & POS_TAB & KDS_MON & TV & ADM_PC -->|HTTPS| CDN
    CDN -->|REST API / HTTPS| FLASK
    FLASK -->|TCP/SSL| PG
    FLASK -->|HTTPS| RZP & CLD & RES
```

---

## 10.6 State Machine Diagrams

### 10.6.1 Order & Kitchen Lifecycle State Machine

```mermaid
stateDiagram-v2
    [*] --> CART_Pending : Checkout Initiated
    CART_Pending --> Cancelled : Payment Abandoned / Timeout
    CART_Pending --> Paid_ToCook : Razorpay Verified OR Cash Confirmed
    Paid_ToCook --> Cancelled : Cashier/Admin Cancel (Stock Restored)
    Paid_ToCook --> Preparing : Chef Taps Start Preparing (Cancel Locked)
    Preparing --> Ready : Chef Taps Mark Ready (completed)
    Ready --> Served : Waiter Delivers Order (Proposed)
    Served --> [*]
    Cancelled --> [*]
```

### 10.6.2 Table Status State Machine

```mermaid
stateDiagram-v2
    [*] --> Empty : Table Created (available)
    Empty --> Occupied : Paid Order Assigned
    Occupied --> Dirty : Guest Departs / Marked Served (Proposed)
    Dirty --> Empty : Waiter Marks Clean
    Occupied --> Empty : Pre-Prep Order Cancelled
```
