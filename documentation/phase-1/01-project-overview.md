# 01 — Project Overview

## 1.1 Project Identity

| Attribute | Value |
| :--- | :--- |
| **Project Title** | **BrewSync** — Integrated Point of Sale & Smart Cafe Management System |
| **Institution** | Parul University |
| **Project Title Finalization Date** | 17 December 2026 |
| **First Evaluation Date** | 28 December 2026 |
| **Team Leader** | Krish Modh |
| **Team Members** | Shiv Patel, Mayuresh Wani, Mohak Patel |
| **Document Phase** | Phase 1 — System Analysis & Design |

> **Branding Note:** Early hackathon prototype artifacts in the reference codebase used working labels such as `Cafe POS` or `Velluto Cafe`. All final Phase 1 documentation and target system specifications standardize exclusively on **BrewSync**.

---

## 1.2 Executive Summary

**BrewSync** is an integrated, role-based, multi-portal cafe operations and Point of Sale (POS) ecosystem designed to replace disconnected manual workflows with a unified, payment-first digital platform. Built around a centralized **Python Flask REST API** and **PostgreSQL** relational database, BrewSync connects **five dedicated React 18 portals** tailored to each operational stakeholder in a modern cafe:

1. **Customer QR Ordering Portal** *(Role 01 — Customer)*: Self-service table QR scanning, menu browsing, Razorpay payment, and automatic kitchen dispatch upon payment confirmation.
2. **Cashier / Waiter POS Portal** *(Role 02 — Cashier / Waiter)*: Interactive floor map (`Empty`, `Occupied`, `Dirty`), assisted order entry, Razorpay or Cash collection before kitchen dispatch, and automated invoice delivery.
3. **Kitchen Display System (KDS)** *(Role 03 — Kitchen Staff)*: Chronological queue of payment-confirmed orders progressing through `To Cook` → `Preparing` → `Ready`, with urgency cues and automated inventory synchronization.
4. **Live Table Display** *(Role 05 — Public Screen)*: Privacy-first, in-cafe public status board mirroring kitchen preparation progress by table number and order number without exposing item details.
5. **Admin Dashboard** *(Role 04 — Admin)*: Centralized command center for Chart.js sales and busy-hour analytics, three-tier inventory health monitoring, staff onboarding and approvals, coupon management, virtual floor plan configuration, and system-wide Dark/Light theme control.

---

## 1.3 Core Architectural Principle: Payment-First Ordering

A defining business rule of BrewSync is **Payment-First Order Routing**:
- **No unpaid order is ever forwarded to the Kitchen Display System.**
- Both self-service **Customer QR orders** (verified via Razorpay cryptographic signature) and waiter-assisted **Cashier POS orders** (verified via Razorpay or confirmed Cash collection) must pass payment validation in the Flask backend before entering the KDS `To Cook` queue.
- Once kitchen preparation (`Preparing`) begins, **order cancellation is locked** to prevent food waste and maintain financial audit integrity.

---

## 1.4 Technology Stack Summary

| Layer | Technologies |
| :--- | :--- |
| **Presentation Tier** | React 18 (`18.3.1`), Vite, React Router, Axios, Chart.js *(planned for Admin analytics)*, Vanilla CSS |
| **Application Tier** | Python, Flask (`3.1.0`), Flask-SQLAlchemy (`3.1.1`), Flask-Migrate (`4.0.7`), Flask-JWT-Extended (`4.7.1`), Flask-Cors (`5.0.0`), ReportLab |
| **Data Tier** | PostgreSQL (`psycopg` `3.2.3`, SQLAlchemy `2.0.36`) |
| **External Cloud Services** | **Razorpay** (online checkout & HMAC signature verification), **Cloudinary** (menu & profile image CDN), **Resend SDK** (OTP emails & itemized invoice delivery) |
| **Security** | 4-Layer Security: Resend Email OTP, Werkzeug `scrypt` password hashing, JWT bearer tokens, Custom Flask RBAC (`@roles_required`) |
