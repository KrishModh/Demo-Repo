# 08 — System Architecture

## 8.1 Architectural Overview

**BrewSync** follows a **Three-Tier Modular Client-Server Architecture** (`Cafe_POS_Final_PPT.pptx`, Slide 7):
1. **Presentation Tier:** Five decoupled **React 18 + Vite** single-page applications (SPAs) communicating over HTTPS/JSON REST APIs via **Axios**.
2. **Application Tier:** A centralized **Python Flask 3.1.0** REST API organized into `routes/` (Blueprints), `middleware/` (JWT & RBAC), `controllers/` (business logic), `services/` (external integrations & seeders), and `models/` (SQLAlchemy ORM).
3. **Data & Cloud Tier:** A relational **PostgreSQL** database (`psycopg` 3.2.3 + `Flask-Migrate`/Alembic) integrated with **Razorpay** (payments), **Cloudinary** (media CDN), and **Resend** (transactional OTP and invoice emails).

---

## 8.2 Complete System Architecture

```mermaid
flowchart TB
    subgraph T1["TIER 1 · PRESENTATION (5 React 18 + Vite Portals)"]
        P1["Customer QR Ordering Portal<br/>(Proposed · Guest Mobile Web)"]
        P2["Cashier / Waiter POS Portal<br/>(Existing + Floor Map Enhancements)"]
        P3["Kitchen Display System (KDS)<br/>(Existing + Urgency/Stock Sync)"]
        P4["Live Table Display<br/>(Proposed · Public Kiosk Screen)"]
        P5["Admin Dashboard<br/>(Existing + Chart.js & Theme Control)"]
    end

    subgraph T2["TIER 2 · APPLICATION (Central Python Flask REST API)"]
        GW["Flask App + CORS + Error Handlers"]
        MW["Security Middleware<br/>JWT-Extended + @roles_required RBAC"]
        subgraph MOD["Modular Blueprints & Controllers"]
            C1["Auth & Kitchen Auth"]
            C2["Admin & Staff Approvals"]
            C3["POS & Public Menu/QR"]
            C4["Payment-First Checkout"]
            C5["Kitchen & Live Display"]
            C6["Coupons, Notifications & BI Reports"]
        end
        ORM["Flask-SQLAlchemy 3.1.1 + Flask-Migrate"]
    end

    subgraph T3["TIER 3 · DATA & CLOUD INTEGRATIONS"]
        DB[("PostgreSQL<br/>ACID Relational DB")]
        RZP["Razorpay Gateway<br/>Checkout & HMAC Verify"]
        CLD["Cloudinary CDN<br/>Menu & Profile Images"]
        RES["Resend SDK<br/>OTP & PDF Invoice Emails"]
    end

    P1 & P2 & P3 & P4 & P5 -->|HTTPS / REST JSON (Axios)| GW
    GW --> MW --> MOD --> ORM --> DB
    C4 <-->|Order Create & Signature Verify| RZP
    C2 -->|Image Upload| CLD
    C1 & C4 -->|OTP & Invoice Emails| RES
```

---

## 8.3 Multi-Portal Architecture

BrewSync isolates operational responsibilities across five role-specific portals while maintaining a single source of truth in PostgreSQL:

```mermaid
flowchart LR
    CORE["Central Flask API + PostgreSQL"]

    CORE <-->|"Public QR Token + Razorpay"| CUST["1. Customer QR Portal<br/>(Role: Guest Customer)"]
    CORE <-->|"JWT (cashier) + Floor Map"| CASH["2. Cashier / Waiter POS<br/>(Role: cashier)"]
    CORE <-->|"JWT (kitchen) + Paid Queue"| KDS["3. Kitchen Display System<br/>(Role: kitchen)"]
    CORE -->|"Public Read-Only Poll (5s)"| LTD["4. Live Table Display<br/>(Role: Public Screen)"]
    CORE <-->|"JWT (admin) + BI/Config"| ADM["5. Admin Dashboard<br/>(Role: admin)"]
```

- **Existing in ZIP:** `admin/` (Port 5174), `cashier/` (Port 5173), `kitchen/` (Port 5175).
- **Proposed in Phase 1:** `customer/` (QR Ordering Portal) and `display/` (Live Table Display), configured via additional CORS origins (`FRONTEND_CUSTOMER_URL`, `FRONTEND_DISPLAY_URL`).

---

## 8.4 Frontend-Backend Communication Architecture

```mermaid
sequenceDiagram
    participant UI as React 18 Portal (Axios)
    participant CORS as Flask-Cors
    participant JWT as JWT / RBAC Middleware
    participant CTRL as Flask Controller
    participant DB as PostgreSQL

    UI->>CORS: HTTP Request (Authorization: Bearer <JWT>)
    CORS->>JWT: Validate Origin & Route Policy
    alt Protected Staff Route
        JWT->>JWT: verify_jwt_in_request() & check role claim
        JWT-->>UI: 401/403 if invalid/unauthorized
    end
    JWT->>CTRL: Dispatch to Controller
    CTRL->>DB: SQLAlchemy Query / ACID Transaction
    DB-->>CTRL: Model Result / Commit
    CTRL-->>UI: JSON Response ({ data / message })
```

---

## 8.5 API Architecture

The Flask application registers modular Blueprints under `/api/*` (`backend/app/__init__.py`):

```mermaid
flowchart LR
    API["/api/*"]
    API --> A1["/api/auth/* (Existing)<br/>Signup, OTP, Login, Reset, Profile"]
    API --> A2["/api/kitchen/auth/* (Existing)<br/>Kitchen Signup, OTP, Login"]
    API --> A3["/api/admin/* (Existing)<br/>Dashboard, Products, Tables, Staff, Customers"]
    API --> A4["/api/cashier/* & /api/pos/* (Existing)<br/>POS Menu, Tables, Stats, History"]
    API --> A5["/api/payments/* (Existing)<br/>Razorpay Create/Verify, Cash Charge"]
    API --> A6["/api/kitchen/* (Existing)<br/>Orders Queue, Stats, Status Update"]
    API --> A7["/api/orders/* & /api/coupons/* (Existing)<br/>Cancel Order, Coupon CRUD/Apply"]
    API --> A8["/api/reports/* & /api/notifications/* (Existing)<br/>BI Analytics, CSV/PDF, Alerts"]
    API --> A9["/api/public/* & /api/settings/* (Proposed)<br/>QR Session, Guest Checkout, Live Board, Theme"]
```

---

## 8.6 Database Architecture

PostgreSQL serves as the single ACID-compliant relational store:
- **Pooling & Resilience:** `SQLALCHEMY_ENGINE_OPTIONS = {'pool_pre_ping': True, 'pool_recycle': 300}`.
- **Migrations:** Managed via `Flask-Migrate` (Alembic) under `backend/migrations/`.
- **Existing Core Tables (10):** `users`, `kitchen_users`, `employees`, `tables`, `categories`, `products`, `orders`, `order_items`, `coupons`, `notifications`.
- **Proposed Extension Tables (4):** `qr_sessions`, `system_settings`, `payments`, `inventory_logs`.

```mermaid
flowchart TB
    APP["Flask Controllers"] --> SA["SQLAlchemy 2.0 ORM"]
    SA --> POOL["Connection Pool<br/>(pre_ping=True, recycle=300s)"]
    POOL --> PG[("PostgreSQL Database<br/>10 Existing + 4 Proposed Tables")]
    MIG["Flask-Migrate / Alembic"] -.->|Schema Versioning| PG
```

---

## 8.7 Authentication Architecture

BrewSync implements a **4-Layer Security Pipeline**:

```mermaid
flowchart LR
    L1["Layer 1: Resend Email OTP<br/>6-digit code, 5-min expiry"] --> L2["Layer 2: Werkzeug scrypt<br/>Salted password & reset-OTP hashing"]
    L2 --> L3["Layer 3: Flask-JWT-Extended<br/>8-hour signed Bearer token + role claim"]
    L3 --> L4["Layer 4: Custom Flask RBAC<br/>@roles_required('admin'|'cashier'|'kitchen')"]
```

- **Staff Onboarding Gate:** Even after email OTP verification (`is_verified = True`), Cashier and Kitchen accounts remain blocked from login until an Admin sets `approval_status = 'approved'`.
- **Customer QR Guest Flow (Proposed):** Uses an unauthenticated, table-scoped `qr_token` / `qr_session_id` rather than a staff JWT, isolating guest access strictly to public menu browsing, coupon validation, Razorpay checkout, and own-order status tracking.

---

## 8.8 External Integration Architecture

```mermaid
flowchart LR
    FLASK["BrewSync Flask Backend"]

    subgraph RZP_BOX["Razorpay Payment Gateway"]
        R1["client.order.create(amount_paise, INR)"]
        R2["client.utility.verify_payment_signature()"]
        R3["client.payment.fetch()"]
    end

    subgraph CLD_BOX["Cloudinary Media CDN"]
        C1["cloudinary.uploader.upload(file)"]
        C2["HTTPS CDN URL stored in Product / Employee"]
    end

    subgraph RES_BOX["Resend Email SDK"]
        E1["send_otp_email() (Sync)"]
        E2["send_invoice_email() (Async Thread + Proposed PDF)"]
    end

    FLASK <-->|payment_controller.py| RZP_BOX
    FLASK -->|cloudinary_service.py| CLD_BOX
    FLASK -->|email_service.py| RES_BOX
```
