# 18 — Technical Specifications

## 18.1 Verified Software Stack

### Frontend Portals (React 18 + Vite)
- **Framework:** `react` `^18.3.1`, `react-dom` `^18.3.1`
- **Build Tool:** `vite` (`^8.0.16` in `admin/package.json`)
- **Routing:** `react-router-dom` `^7.1.1` (React Router v6+ compatible API)
- **HTTP Client:** `axios` `^1.7.9`
- **Icons:** `lucide-react` `^0.468.0`
- **Analytics Visualization (Planned):** `chart.js` + `react-chartjs-2` (per PPT Slide 6 & 7)
- **Styling:** Vanilla CSS (`global.css`, `auth.css`, `pos.css`, `admin.css`, `dashboard.css`)

### Backend API (Python Flask)
- **Web Framework:** `Flask==3.1.0`
- **WSGI Server:** `gunicorn==23.0.0`
- **ORM & Migrations:** `Flask-SQLAlchemy==3.1.1`, `SQLAlchemy==2.0.36`, `Flask-Migrate==4.0.7`
- **Database Driver:** `psycopg[binary]==3.2.3` (PostgreSQL)
- **Authentication & CORS:** `Flask-JWT-Extended==4.7.1`, `Flask-Cors==5.0.0`
- **PDF Generation:** `reportlab` (used in `reports_controller.py`; planned for invoice PDFs)
- **Cloud SDKs:** `razorpay==1.4.2`, `cloudinary==1.41.0`, `resend==2.5.1`
- **Configuration:** `python-dotenv==1.0.1`

---

## 18.2 Environment Configuration (Non-Secret Template)

| Variable | Tier | Purpose |
| :--- | :--- | :--- |
| `DATABASE_URL` | Backend | PostgreSQL connection string (`postgres://` auto-normalized to `postgresql://`) |
| `JWT_SECRET_KEY` | Backend | Signing key for `Flask-JWT-Extended` |
| `JWT_ACCESS_TOKEN_HOURS` | Backend | Token lifetime (default: `8`) |
| `FRONTEND_CASHIER_URL`, `FRONTEND_ADMIN_URL`, `FRONTEND_KITCHEN_URL` | Backend | Allowed CORS origins (`5173`, `5174`, `5175`) |
| `FRONTEND_CUSTOMER_URL`, `FRONTEND_DISPLAY_URL` *(Proposed)* | Backend | CORS origins for Customer QR and Live Table Display portals |
| `RAZORPAY_KEY_ID`, `RAZORPAY_SECRET` | Backend | Razorpay order creation and HMAC signature verification |
| `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` | Backend | Product & employee image CDN uploads |
| `RESEND_API_KEY`, `RESEND_FROM_EMAIL` | Backend | OTP verification & invoice emails |
| `VITE_API_BASE_URL` | Frontend | Base URL for Axios REST client |

---

## 18.3 Recommended Hardware & Deployment Requirements

- **Development / Evaluation Environment:** Python 3.11+, Node.js 20+, PostgreSQL 15+, 4 GB RAM minimum.
- **Production Cafe Deployment:**
  - **Backend:** Linux container / PaaS running Gunicorn (`2–4` workers) + Managed PostgreSQL.
  - **Frontends:** Static CDN hosting for all 5 Vite production builds (`dist/`).
  - **Client Devices:** Customer smartphones (4G/Wi-Fi), Cashier tablet/POS terminal, Kitchen 15"+ display, Wall-mounted 1080p TV/Kiosk for Live Table Display, Admin laptop.

---

## 18.4 Future Scope Roadmap (PPT Slide 9)

1. **Progressive Web App (PWA):** Service-worker caching and installable offline-resilient portals.
2. **WebSocket Real-Time Synchronization:** Flask-SocketIO push events for instant KDS and Live Table Display updates.
3. **AI Demand Forecasting:** Time-series demand prediction for automated inventory restock recommendations.
4. **Multi-Branch Management:** Branch-scoped catalogs, staff, tables, and consolidated analytics.
5. **Advanced Business Intelligence:** Customer lifetime value, cohort retention, and predictive margin analytics.
