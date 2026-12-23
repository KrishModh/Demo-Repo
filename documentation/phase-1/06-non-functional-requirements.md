# 06 — Non-Functional Requirements

## 6.1 Performance Requirements

| ID | Category | Requirement | Target Metric |
| :--- | :--- | :--- | :--- |
| **NFR-PERF-01** | API Response Time | Standard REST CRUD and menu retrieval endpoints (`GET /api/pos/products`, `GET /api/kitchen/orders`) shall respond rapidly under normal cafe load. | ≤ 300 ms (p95) |
| **NFR-PERF-02** | Payment Verification Latency | Razorpay signature verification (`HMAC-SHA256`) and order state commit shall complete within a single synchronous request. | ≤ 1,500 ms |
| **NFR-PERF-03** | Synchronization Interval | KDS, Cashier Floor Map, and Live Table Display polling intervals shall keep displayed state fresh without overloading PostgreSQL. | 3–5 seconds polling (Phase 1); WebSockets in Future Scope |
| **NFR-PERF-04** | Image Delivery | Menu item and profile images shall be served via Cloudinary CDN with automatic format/quality optimization. | ≤ 1.0 s load on 4G |

---

## 6.2 Security Requirements

| ID | Category | Requirement |
| :--- | :--- | :--- |
| **NFR-SEC-01** | Password Hashing | All user and kitchen staff passwords and password-reset OTPs shall be hashed using Werkzeug `scrypt` with per-hash salts; plaintext passwords shall never be stored or logged. |
| **NFR-SEC-02** | Token Authentication | Staff sessions shall use signed JWTs (`Flask-JWT-Extended`) with configurable expiration (default: 8 hours). |
| **NFR-SEC-03** | Role-Based Access Control | Every staff endpoint shall enforce `@roles_required(...)` checking the JWT `role` claim (`admin`, `cashier`, `kitchen`). |
| **NFR-SEC-04** | Payment Integrity | Online payments shall never be trusted from client-side callbacks alone; the backend shall verify `razorpay_order_id`, `razorpay_payment_id`, and `razorpay_signature` using `RAZORPAY_SECRET`. |
| **NFR-SEC-05** | Privacy on Public Display | The Live Table Display shall expose zero customer PII (names, emails, phones) and zero order item details. |
| **NFR-SEC-06** | CORS & Secret Isolation | CORS shall restrict `/api/*` origins to configured portal URLs; all secrets (`DATABASE_URL`, `JWT_SECRET_KEY`, `RAZORPAY_SECRET`, `RESEND_API_KEY`, `CLOUDINARY_API_SECRET`) shall be loaded exclusively from environment variables. |

---

## 6.3 Reliability & Availability

| ID | Category | Requirement |
| :--- | :--- | :--- |
| **NFR-REL-01** | Transactional Atomicity | Order creation, `OrderItem` insertion, inventory deduction, and coupon `used_count` increments shall execute inside a single PostgreSQL ACID transaction with automatic rollback on failure. |
| **NFR-REL-02** | Connection Resilience | SQLAlchemy engine shall enable `pool_pre_ping=True` and `pool_recycle=300` to recover cleanly from transient PostgreSQL connection drops. |
| **NFR-REL-03** | Non-Blocking Email Dispatch | Invoice email dispatch via Resend shall execute asynchronously in a background thread (`start_invoice_email_thread`) so checkout response times are not blocked by SMTP/HTTP email latency. |
| **NFR-REL-04** | Health Monitoring | Backend shall expose `GET /api/health` for uptime monitoring and container readiness probes. |

---

## 6.4 Usability & Accessibility

| ID | Category | Requirement |
| :--- | :--- | :--- |
| **NFR-USE-01** | Role-Tailored UX | Each portal shall present only the controls relevant to its role (touch-friendly cards for POS/KDS, mobile-first layout for Customer QR, high-contrast TV layout for Live Table Display). |
| **NFR-USE-02** | Theme Consistency | Dark and Light themes controlled from Admin Dashboard shall maintain WCAG AA contrast ratios across all portals. |
| **NFR-USE-03** | Responsive Design | Customer QR Portal shall be mobile-first (360px+); Cashier POS and KDS shall optimize for tablets/desktops (768px+); Live Table Display shall scale cleanly to 1080p/4K kiosks. |

---

## 6.5 Maintainability & Scalability

| ID | Category | Requirement |
| :--- | :--- | :--- |
| **NFR-MNT-01** | Modular MVC-Service Separation | Backend shall maintain strict separation between `routes/`, `controllers/`, `models/`, `services/`, and `middleware/`. |
| **NFR-MNT-02** | Schema Versioning | Database schema changes shall be tracked via Alembic / `Flask-Migrate` migrations. |
| **NFR-SCL-01** | Stateless API | Flask API shall remain stateless (JWT-based) to allow horizontal scaling behind Gunicorn workers (`gunicorn==23.0.0`). |
