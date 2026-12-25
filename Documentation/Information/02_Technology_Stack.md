# Technology Stack

## Frontend Technologies
- **Core:** React (`^18.3.1`), React DOM (`^18.3.1`)
- **Build Tool / Dev Server:** Vite (`^8.0.16`)
- **Styling:** Vanilla CSS
- **Runtime:** Node.js 20+ *(development environment)*

## Backend Technologies
- **Language & Framework:** Python 3.11+, Flask (`3.1.0`)
- **WSGI Server:** Gunicorn (`23.0.0`)
- **Environment Config:** `python-dotenv` (`1.0.1`)

## Database
- **Database Engine:** PostgreSQL 15+
- **Driver:** `psycopg[binary]` (`3.2.3`)
- **ORM & Migrations:** SQLAlchemy (`2.0.36`), Flask-SQLAlchemy (`3.1.1`), Flask-Migrate (`4.0.7`) / Alembic

## Frameworks and Libraries
- **Frontend Routing & HTTP:** `react-router-dom` (`^7.1.1`), `axios` (`^1.7.9`)
- **UI Icons:** `lucide-react` (`^0.468.0`)
- **Security & Auth:** `Flask-JWT-Extended` (`4.7.1`, 8-hour HS256 JWT), `Flask-Cors` (`5.0.0`), Werkzeug `scrypt` password/OTP hashing

## External Services and Integrations
- **Payment Gateway:** Razorpay SDK (`1.4.2`) — online INR order creation and HMAC-SHA256 payment verification
- **Media / CDN:** Cloudinary SDK (`1.41.0`) — menu item and staff profile image hosting
- **Email Service:** Resend SDK (`2.5.1`) — 6-digit OTP verification and asynchronous order invoice emails
