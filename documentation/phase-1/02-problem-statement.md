# 02 — Problem Statement

## 2.1 Background

Traditional cafes and quick-service restaurants frequently rely on fragmented manual processes—handwritten order slips, verbal kitchen relays, standalone cash registers, and end-of-day spreadsheet reconciliation. As order volume scales during peak hours, these disconnected workflows introduce operational bottlenecks, revenue leakage, and degraded guest experiences.

---

## 2.2 Core Limitations of Traditional Cafe Operations

Based on the BrewSync project blueprint (`Cafe_POS_Final_PPT.pptx`, Slide 2), traditional cafe workflows break down across four primary dimensions:

### 1. Slow, Error-Prone Ordering
- **Manual Friction:** Paper order slips and verbal relays between waiters and baristas/chefs frequently drop item modifiers, misread handwriting, or mix up table assignments.
- **Customer Wait Times:** Guests must wait for staff availability simply to browse menus, place repeat orders, or request bills.

### 2. Blind Kitchen Handoffs
- **Lack of Chronological Queueing:** Without a digital Kitchen Display System, kitchen staff lack a structured, time-ordered ticket queue (`To Cook` → `Preparing` → `Ready`).
- **Missing Urgency Cues:** Delayed orders are not visually flagged, leading to inconsistent preparation times and uncoordinated table service.
- **Unpaid Prep Waste:** Preparing orders before payment confirmation exposes the cafe to walk-outs and unpaid cancellations.

### 3. Table & Billing Confusion
- **Opaque Floor State:** Staff lose track of which tables are `Empty`, `Occupied` (and at what kitchen stage), or `Dirty` awaiting cleanup.
- **Disjointed Billing:** Juggling paper bills, cash drawers, and digital UPI/card terminals manually increases calculation errors and delays table turnover.

### 4. Manual Stock & Audit Gaps
- **Inventory Lag:** Manual stock counts lag behind real-time sales, causing staff to accept orders for out-of-stock items.
- **Uncontrolled Cancellations:** Without role-based locks and prep-stage cancellation restrictions, post-preparation cancellations create audit discrepancies and inventory shrinkage.

---

## 2.3 Problem Summary Statement

> *Traditional cafe operations lack an integrated, payment-first, role-isolated digital ecosystem capable of synchronizing self-service QR ordering, assisted POS billing, real-time kitchen ticket progression, privacy-safe public order status boards, automated inventory deduction, and centralized business analytics within a single transactional database.*

**BrewSync** directly addresses these limitations by unifying all five operational portals over a single **Flask + PostgreSQL** core with strict **payment-first dispatch** and **4-layer security**.
