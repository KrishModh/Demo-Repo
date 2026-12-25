# BrewSync – Smart Cafe Management & Ordering System

**University:** Parul University  
**Team Leader:** Krish Modh  
**Team Members:** Shiv Patel, Mayuresh Wani, Mohak Patel

## About BrewSync

BrewSync is a role-based, multi-portal cafe management and ordering system designed to replace manual cafe workflows with a single digital platform. It connects dedicated web portals around one centralized Python Flask REST API and a PostgreSQL database using a **Payment-First Order Routing** workflow, where payment is verified before orders reach the kitchen.

> **Branch Note:** This branch currently contains only the Phase-1 project documentation and Mermaid diagrams. The application source code (`admin/`, `cashier/`, `kitchen/`, `customer/`, `display/`, `backend/`), dependency files (`package.json`, `requirements.txt`), and `.env.example` are not present in this branch.

## Problem Statement

- Handwritten order slips and verbal kitchen relays cause missed modifiers, wrong items, and delays during peak hours.
- Unpaid orders sent directly to the kitchen lead to walk-out losses and wasted ingredients.
- Staff lack an at-a-glance view of **Empty**, **Occupied**, and **Dirty** tables.
- Kitchen staff lack a chronological digital queue and delay cues for older orders.
- Verbal cancellations after preparation starts create food waste and audit gaps.
- Manual stock tracking, billing, GST calculations, and end-of-day reporting are slow and error-prone.

## Proposed Solution

- Centralize all cafe roles behind a single REST API and relational PostgreSQL database with role-based access control.
- Verify online payments (Razorpay HMAC-SHA256) or cash confirmation before dispatching any order to the kitchen.
- Lock cancellations once kitchen preparation begins, while allowing pre-prep cancellations to restore stock and table status.
- Track table states through a color-coded floor map and display active readiness on a public, privacy-first board.
- Automate three-tier inventory tracking and generate exportable sales reports for administrators.

## Main Features

Status below reflects the Phase-1 baseline documented in `Documentation/Information/`.

- **Payment-First Order Routing:** Verifies Razorpay or Cash payment before sending orders to the kitchen *(Cashier flow implemented; Customer QR flow planned)*.
- **4-Layer Staff Security:** Email OTP verification (Resend), salted `scrypt` password hashing, 8-hour JWT authentication, role-based access control, and Admin approval for staff accounts *(documented as implemented)*.
- **Pre-Prep Cancellation Lock:** Blocks cancellation once an order enters preparation; pre-prep cancellations restore stock and table state *(documented as implemented)*.
- **Three-Tier Inventory Tracking:** Tracks `IN_STOCK`, `LOW_STOCK` (<= 5), and `OUT_OF_STOCK` statuses with automatic order-time deduction *(documented as implemented)*.
- **Sales Reporting & Exports:** Filtered sales and busy-hour reports with CSV and PDF export *(implemented; Chart.js graphs and PDF invoice email attachments planned)*.
- **Contactless QR Ordering & Live Table Display:** Zero-login table QR ordering and a zero-PII readiness board *(planned for Phase 2)*.

## System Modules / Portals

| Module / Portal | Target Role | Documented Status | Summary |
|---|---|---|---|
| **Authentication & Security** | Admin, Cashier, Kitchen | Implemented (baseline) | Staff signup, email OTP, Admin approval gate, JWT login, and RBAC. |
| **Customer QR Ordering (`customer/`)** | Customer | Planned (Phase 2) | Table QR binding, menu browsing, cart, coupons, Razorpay checkout, and order tracking. |
| **Cashier / Waiter POS (`cashier/`)** | Cashier / Waiter | Core implemented; floor map partial | Assisted POS orders, Cash/Razorpay billing, order history, and floor-map status tracking. |
| **Payment-First & Invoicing** | Customer, Cashier | Cashier done; QR & PDF partial | Server-side pricing, 5% GST, payment verification, atomic DB commit, and async email invoices. |
| **Kitchen Display System (`kitchen/`)** | Kitchen Staff | Core implemented; urgency partial | Paid-only FIFO queue (`To Cook -> Preparing -> Ready`), prep cancel lock, and stock indicators. |
| **Live Table Display (`display/`)** | Public Guest | Planned (Phase 2) | Read-only `PREPARING` / `READY TO SERVE` board showing only order and table numbers. |
| **Admin Dashboard (`admin/`)** | Admin | Core implemented; charts/QR/theme partial | Menu/category CRUD, stock alerts, staff approvals, coupons, tables, and CSV/PDF reports. |

## Technology Stack

The following stack is recorded in `Documentation/Information/02_Technology_Stack.md` from the Phase-1 baseline documentation (no package manifests are present in this branch to re-verify versions directly).

- **Frontend:** React (`^18.3.1`), React DOM (`^18.3.1`), Vite (`^8.0.16`), Vanilla CSS, `react-router-dom` (`^7.1.1`), `axios` (`^1.7.9`), `lucide-react` (`^0.468.0`)
- **Backend:** Python 3.11+, Flask (`3.1.0`), Gunicorn (`23.0.0`), `python-dotenv` (`1.0.1`)
- **Database:** PostgreSQL 15+, `psycopg[binary]` (`3.2.3`), SQLAlchemy (`2.0.36`), Flask-SQLAlchemy (`3.1.1`), Flask-Migrate (`4.0.7`)
- **Auth & Reporting:** `Flask-JWT-Extended` (`4.7.1`), `Flask-Cors` (`5.0.0`), Werkzeug `scrypt`, ReportLab
- **External Integrations:** Razorpay (`1.4.2`), Cloudinary (`1.41.0`), Resend (`2.5.1`)
- **Planned (not yet installed):** `chart.js`, `react-chartjs-2`

## Project Structure

Current structure of this documentation branch:

```text
Demo-Repo/
├── Documentation/
│   ├── Diagram/
│   │   ├── Activity_Diagram.mmd
│   │   ├── DFD_Level_0.mmd
│   │   ├── DFD_Level_1.mmd
│   │   ├── ER_Diagram.mmd
│   │   ├── Sequence_Diagram.mmd
│   │   ├── System_Architecture.mmd
│   │   └── Use_Case_Diagram.mmd
│   ├── Flowcharts/
│   │   ├── Main_System_Flowchart.mmd
│   │   ├── Module_Flowcharts.mmd
│   │   ├── Module_Flowchart_Admin_Governance.mmd
│   │   ├── Module_Flowchart_Auth_Security.mmd
│   │   ├── Module_Flowchart_Cashier_POS.mmd
│   │   ├── Module_Flowchart_Customer_QR.mmd
│   │   └── Module_Flowchart_Kitchen_KDS.mmd
│   └── Information/
│       ├── 01_Project_Information.md
│       ├── 02_Technology_Stack.md
│       ├── 03_Problem_Statement.md
│       ├── 04_Proposed_Solution.md
│       ├── 05_Project_Scope_and_Modules.md
│       └── 06_System_Overview.mmd
└── README.md
```

## System Requirements

Required to view this branch:
- Any Markdown and Mermaid-compatible viewer (e.g., GitHub, VS Code with a Mermaid preview extension).

Required to run the application once the source code is available (per Phase-1 documentation):
- Python 3.11+
- Node.js 20+
- PostgreSQL 15+
- Multi-core x64 machine with at least 4 GB RAM (8 GB recommended) and internet access for external APIs.

## Installation and Setup

Installation commands cannot be verified in this branch because no application source code, `package.json`, `requirements.txt`, or database migration files are present here.

To view the documentation locally:

```bash
git clone <repository-url>
cd Demo-Repo
```

When setting up the full application source code (in a separate branch or archive), follow the backend Python/Flask setup, apply Alembic (`Flask-Migrate`) database migrations, and install frontend dependencies inside each portal directory.

## Environment Variables

No `.env.example` or backend configuration file exists in this branch. Based on the Phase-1 documentation, the following configuration areas must be set in the application environment (exact variable names should be confirmed against the source code):

- PostgreSQL database connection URL
- JWT signing secret key
- Razorpay API credentials and secret key
- Cloudinary media storage credentials
- Resend email service API key

Never commit real credentials, passwords, API keys, or tokens to the repository.

## Running the Application

Startup scripts are not included in this branch. Per `Documentation/Diagram/System_Architecture.mmd` and the Phase-1 documentation, the planned local service ports for the full application are:

- **Backend API (Flask):** Port `5000`
- **Cashier / Waiter POS (`cashier/`):** Port `5173`
- **Admin Dashboard (`admin/`):** Port `5174`
- **Kitchen Display System (`kitchen/`):** Port `5175`
- **Customer QR (`customer/`) & Live Display (`display/`):** Planned for Phase 2

## Team Members

| Name | Role |
|---|---|
| Krish Modh | Team Leader |
| Shiv Patel | Team Member |
| Mayuresh Wani | Team Member |
| Mohak Patel | Team Member |

## Project Status

- **Current Stage:** Phase 1 — Analysis, System Design, Planning, and Documentation (Title finalized: 17 December 2026; First Evaluation: 28 December 2026).
- **Completed in this branch:** System architecture/UML/DFD/ER/sequence diagrams, flowcharts, and Phase-1 summary documentation under `Documentation/`.
- **Planned next (per Phase-1 roadmap):**
  - **Phase 2 (Est. Weeks 1–5):** Extension database tables, public API endpoints, Customer QR portal, and Live Table Display kiosk.
  - **Phase 3 (Est. Weeks 6–8):** Complete partial floor-map states, KDS urgency/stock badges, Chart.js analytics, printable table QRs, PDF invoice emails, and global theme settings.
  - **Phase 4 (Est. Weeks 9–12):** Testing, rate limiting, staging verification, and final submission.
