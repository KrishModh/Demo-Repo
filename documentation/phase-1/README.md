# BrewSync — Phase 1 System Analysis, Design & Technical Documentation

> **Final Year University Project — System Analysis & Design Package (Phase 1)**
>
> | Field | Details |
> | :--- | :--- |
> | **Project Name** | **BrewSync** (Integrated Point of Sale & Smart Cafe Management System) |
> | **University** | Parul University |
> | **Project Title Finalization Date** | 17 December 2026 |
> | **First Evaluation Date** | 28 December 2026 |
> | **Team Leader** | Krish Modh |
> | **Team Members** | Shiv Patel, Mayuresh Wani, Mohak Patel |
> | **Primary Blueprint** | `Cafe_POS_Final_PPT.pptx` (10 Slides) |
> | **Technical Implementation Reference** | `Odoo-x-Parul-University-Hackathon-Final-Round-main.zip` |

---

## 1. Purpose of This Documentation Package

This documentation package presents the complete, academic-grade **System Analysis and Design (SAD)** specification for **BrewSync**, an integrated, multi-portal Point of Sale (POS) and Smart Cafe Management System. In accordance with project governance rules:

1. **Blueprint Fidelity:** Every role, portal, module, integration, and business rule defined in the official project presentation (`Cafe_POS_Final_PPT.pptx`) is represented in full.
2. **Implementation Honesty:** Existing source code from the technical reference archive (`Odoo-x-Parul-University-Hackathon-Final-Round-main.zip`) is documented accurately with exact file paths, models, controllers, and API endpoints.
3. **Clear Distinction:** Source-code-supported functionality is explicitly separated from **Proposed / Expected / Planned** functionality required to fulfill the complete BrewSync vision.

---

## 2. Document Index

| # | Document | Description |
| :--- | :--- | :--- |
| 01 | [01-project-overview.md](./01-project-overview.md) | System vision, 5-portal ecosystem, user roles, and technology summary |
| 02 | [02-problem-statement.md](./02-problem-statement.md) | Traditional cafe operational bottlenecks and problem analysis |
| 03 | [03-project-objectives-and-scope.md](./03-project-objectives-and-scope.md) | 10 project objectives, scope boundaries, expected benefits, and future scope |
| 04 | [04-requirement-analysis.md](./04-requirement-analysis.md) | Stakeholder analysis, portal-wise requirements, and PPT-vs-ZIP conflict resolution |
| 05 | [05-functional-requirements.md](./05-functional-requirements.md) | Complete numbered functional requirements across all 5 portals and core services |
| 06 | [06-non-functional-requirements.md](./06-non-functional-requirements.md) | Performance, security, reliability, usability, and scalability specifications |
| 07 | [07-feature-traceability-matrix.md](./07-feature-traceability-matrix.md) | Complete Feature Traceability Matrix (Categories A, B, C, D) |
| 08 | [08-system-architecture.md](./08-system-architecture.md) | 3-Tier, Multi-Portal, API, DB, Auth, and External Integration architectures |
| 09 | [09-data-flow-design.md](./09-data-flow-design.md) | Context Diagram (Level 0), Level 1 DFD, and six Level 2 DFDs |
| 10 | [10-uml-design.md](./10-uml-design.md) | Use Case, Activity, Sequence, Class, Component, Deployment, and State Machine diagrams |
| 11 | [11-database-design.md](./11-database-design.md) | Existing vs. proposed entities, ER diagram, keys, cardinalities, and data dictionary |
| 12 | [12-business-logic.md](./12-business-logic.md) | 12-point business logic specification for every BrewSync feature |
| 13 | [13-system-workflows.md](./13-system-workflows.md) | End-to-end working models and payment-first order lifecycle |
| 14 | [14-api-design.md](./14-api-design.md) | Existing Flask REST API inventory and proposed API specifications |
| 15 | [15-ui-ux-design.md](./15-ui-ux-design.md) | Portal-wise screen inventory, navigation flows, layouts, and UI/error states |
| 16 | [16-security-design.md](./16-security-design.md) | 4-layer security model, JWT lifecycle, RBAC, OTP, Razorpay verification, and validation |
| 17 | [17-assumptions-and-design-decisions.md](./17-assumptions-and-design-decisions.md) | Explicit technical assumptions and PPT-vs-ZIP reconciliation decisions |
| 18 | [18-technical-specifications.md](./18-technical-specifications.md) | Software/hardware stack, dependencies, environment config, and future roadmap |
| 19 | [19-phase-1-summary.md](./19-phase-1-summary.md) | Executive summary and complete PPT-to-Documentation Coverage Report |

---

## 3. Diagram Directory Structure

All Mermaid (`.mmd`) diagram source files are organized under `diagrams/`:

- `diagrams/architecture/` — System, Multi-Portal, Communication, API, DB, Auth, and Integration diagrams
- `diagrams/dfd/` — DFD Level 0, Level 1, and six Level 2 diagrams
- `diagrams/uml/` — Use Case, Activity, Sequence, Class, Component, Deployment, and State Machine diagrams
- `diagrams/database/` — Complete Proposed Entity-Relationship (ER) diagram
- `diagrams/workflows/` — End-to-end Payment-First Order Lifecycle and Portal Workflows

---

## 4. Terminology Convention

To maintain strict academic and engineering transparency:
- **Existing / Implemented**: Functionality verified directly in `Odoo-x-Parul-University-Hackathon-Final-Round-main.zip`.
- **Partially Available**: Core backend or frontend building blocks exist in the ZIP, but end-to-end PPT workflow integration is incomplete.
- **Proposed / Planned / Expected / Intended**: Functionality specified in `Cafe_POS_Final_PPT.pptx` that is designed in Phase 1 and scheduled for full implementation in Phase 2.
