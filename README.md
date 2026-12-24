# BrewSync — Final Year Capstone Project (First Evaluation Package)

> **Project Title:** BrewSync — Integrated Point of Sale & Smart Cafe Management System  
> **University:** Parul University  
> **Team:** Krish Modh (Team Leader), Shiv Patel, Mayuresh Wani, Mohak Patel  
> **Title Finalization Date:** 17 December 2026 | **First Evaluation Date:** 28 December 2026

---

## 1. Directory Structure (`Final_Year_First_Evaluation/`)

This package has been restructured, upgraded, and formatted specifically for **B.Tech Final Year Capstone Project – First Evaluation** in a clean, formal university report style:

```text
Final_Year_First_Evaluation/
├── Documentation/
│   ├── First_Evaluation_Project_Documentation.docx   # Concise 15-Page Formal A4 Word Report (Cover Page + Ch. 1–7 + Review; No Diagrams)
│   └── First_Evaluation_Project_Documentation.pdf    # Print-Ready 15-Page A4 PDF Report (Cover Page -> Ch. 1 directly; No Diagrams)
├── Diagrams/
│   ├── System_Architecture (.mmd, .svg, .png)        # Three-Tier System Architecture
│   ├── Use_Case_Diagram (.mmd, .svg, .png)           # UML Use Case Diagram (All 5 Actors)
│   ├── DFD_Level_0 (.mmd, .svg, .png)                # Context Diagram (Process 0.0)
│   ├── DFD_Level_1 (.mmd, .svg, .png)                # 6 Core Subsystems & 7 Data Stores
│   ├── ER_Diagram (.mmd, .svg, .png)                 # 10 Existing + 4 Proposed PostgreSQL Tables
│   ├── Activity_Diagram (.mmd, .svg, .png)           # 5-Swimlane Payment-First Order Lifecycle
│   ├── Main_System_Flowchart (.mmd, .svg, .png)      # Unified End-to-End Operational Flowchart
│   ├── Module_Flowcharts (.mmd, .svg, .png)          # Consolidated 5-Subsystem Workflow Overview
│   ├── Module_Flowchart_Auth_Security (.mmd/.svg/.png)
│   ├── Module_Flowchart_Customer_QR (.mmd/.svg/.png)
│   ├── Module_Flowchart_Cashier_POS (.mmd/.svg/.png)
│   ├── Module_Flowchart_Kitchen_KDS (.mmd/.svg/.png)
│   ├── Module_Flowchart_Admin_Governance (.mmd/.svg/.png)
│   ├── Sequence_Diagram (.mmd, .svg, .png)           # Razorpay HMAC Payment-First Sequence
│   └── Gantt_Chart (.mmd, .svg, .png)                # Phase 1 Verified + Estimated Post-Eval Timeline
├── Evaluation_Preparation/
│   ├── First_Evaluation_Questions_Answers.docx       # 18 Core Evaluation Q&As + 18 Technical Viva Q&As
│   └── First_Evaluation_Questions_Answers.pdf        # Print-Ready A4 PDF Viva Preparation Guide
└── README.md
```

---

## 2. Key First Evaluation Upgrades Over Previous Draft

1. **First-Evaluation Focused Chapter Structure (Chapters 1–7 + Dedicated Review Section):**
   - Consolidated Technology Stack into **Chapter 2 (2.6)** alongside Hardware/Software/Feasibility.
   - Streamlined **Chapter 5 (Implementation Status)** to report honest interim status (**Completed**, **Partially Completed**, **Not Started**) without over-inflating final-submission-only sections (full test execution logs, performance benchmarks, deployment runbooks, and user manuals are clearly deferred to Phase 2 / Final Evaluation).
   - Added **Chapter 6 (Project Planning and Team Distribution)** with development methodology, verified Phase 1 vs. estimated post-evaluation phases, a professional **Gantt Chart**, explicit team member responsibilities, and Phase 1/Phase 2 task distribution.
   - Added the dedicated **`FIRST EVALUATION – PROJECT REVIEW`** 11-point faculty summary section.
2. **Formal Academic Styling (DOCX, PDF & Diagrams):**
   - Clean white-background diagrams (`#FFFFFF`) with formal slate-navy university typography, crisp directional arrows, zero text overlap, and 2x-DPI PNG renders.
   - Classic formal B.Tech academic report layout (restrained navy-slate hierarchy, justified paragraphs, A4 margins, running headers/footers, accurate TOC, List of Figures, and List of Tables).
3. **Backup Preservation:**
   - Earlier documentation inside `brewsync-evaluation-docs/` and previous build scripts remain completely untouched as backup.

---

## 3. Pre-Submission Placeholder Checklist

Missing institutional metadata has been explicitly marked `[INFORMATION REQUIRED]` (never invented). Before printing or binding, open the `.docx` files in Microsoft Word to fill in:

1. **Faculty / Institute Name, Department Name, and B.Tech Branch** (Cover Page, Certificate, Acknowledgement).
2. **Student Enrollment Numbers** for Krish Modh, Shiv Patel, Mayuresh Wani, and Mohak Patel (Cover Page, Certificate, Declaration).
3. **Internal Project Guide Name & Designation**, **Head of Department Name**, and **Principal / Dean Name** (Cover Page, Certificate, Acknowledgement).
4. **Academic Year** (e.g., `2026–2027`) and **Campus Location**.
5. **Refresh Word TOC Page Numbers:** Press `Ctrl + A`, then `F9` -> *Update entire table* in Microsoft Word.
6. **Live Interface Screenshots:** Capture real running screenshots of `admin/` (`:5174`), `cashier/` (`:5173`), and `kitchen/` (`:5175`) prior to your live demonstration to replace the `[INFORMATION REQUIRED]` notes in Section 5.7.
