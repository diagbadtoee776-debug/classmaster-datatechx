# 📄 Product Requirements Document (PRD)
## Project: ClassMaster by DataTechx
**Version:** 1.0.0
**Status:** In Development
**Author:** O. DIAGBA SACKOR & 11DEVELOPERS Team

---

## 1. Executive Summary
**ClassMaster** is a comprehensive, web-based school management and automated report card generation system designed specifically for the Liberian education context. It digitizes the traditional, paper-based grading workflow, allowing schools to calculate grades, track attendance, and generate official Ministry of Education-compliant report cards in minutes rather than days.

## 2. Problem Statement
In local high schools, end-of-term grading is a massive bottleneck:
*   **Manual Errors:** Teachers manually add CA, Period, and Exam scores, leading to calculation mistakes.
*   **Time-Consuming:** Handwriting or manually typing 40+ report cards takes days of stressful work.
*   **Lack of Accountability:** It is difficult to track which teacher submitted grades and who is responsible for specific students.
*   **Hardware Constraints:** Many schools lack high-end computers or reliable internet, making heavy cloud-based SaaS products unusable.

## 3. Target Audience
*   **Primary:** High School Teachers, Class Sponsors, and Principals in Liberia.
*   **Secondary:** Students and Parents (consumers of the generated report cards).
*   **Tertiary:** School Administrators and Ministry of Education officials.

## 4. Goals & Success Metrics
*   **Efficiency:** Reduce the time required to generate a full class of report cards from 3 days to under 15 minutes.
*   **Accuracy:** Achieve 100% mathematical accuracy in grade calculations and class positioning.
*   **Accessibility:** Ensure the system runs smoothly on low-end devices (e.g., 4GB RAM laptops, Tecno Spark Android phones).
*   **Adoption:** Successfully deploy in at least 2 local pilot schools within the first 6 months.

## 5. User Personas & Roles
The system enforces strict Role-Based Access Control (RBAC):

1.  **Subject Teacher:** Teaches specific subjects across multiple classes. Responsible for taking subject-specific attendance and entering period-by-period grades.
2.  **Class Sponsor (Homeroom Teacher):** "Owns" a specific class. Receives submitted grades from all Subject Teachers for that class. Writes final remarks and triggers report card generation.
3.  **Vice Principal (Academic):** Reviews and verifies grades across the school before final approval.
4.  **Principal:** The final authority. Approves grades, locks the system, and authorizes student promotion to the next academic year.

## 6. Core Features

### 6.1 White-Label & Customization
*   Schools can upload their logo, which automatically serves as a faint watermark on all generated report cards.
*   Customizable school name, motto, address, and theme colors.
*   Support for both Liberian Public School grading scales (1-9) and International scales (A-F).

### 6.2 The Grading Engine
*   **Dynamic Structure:** Teachers can define their own grading categories (e.g., Quiz 1, Assignment, Test, Period 1-6, Semester Exam).
*   **Period-by-Period Entry:** Grades are entered per period, per subject, per student.
*   **Auto-Calculation:** The system automatically calculates Period Averages, Semester Averages, and Yearly Averages.

### 6.3 Automated Reporting
*   **Bulk Generation:** One-click generation of PDF report cards for an entire class.
*   **Official Formatting:** Replicates the exact layout of local school report cards (e.g., the Pleboo High School Green Card).
*   **Security:** Every generated report card receives a unique, un-editable Serial Number to prevent forgery.
*   **Promotion Statements:** Automatically generates the official "Eligible for Promotion" statement based on yearly averages.

### 6.4 Offline/Online Flexibility
*   The system must be lightweight enough to run on local networks or via Progressive Web App (PWA) standards for offline usage when internet is unavailable.

## 7. Technical Constraints
*   **Frontend:** Must be lightweight (React + Vite) to run on 4GB RAM machines without freezing.
*   **Backend:** Must be highly efficient (Python FastAPI) with low memory overhead.
*   **Database:** Must support local offline storage (SQLite/IndexedDB) with optional cloud sync (PostgreSQL/Supabase).

## 8. Future Roadmap (Post v1.0)
*   SMS/WhatsApp integration for sending report cards to parents.
*   Student portal for viewing grades online.
*   Fee management and bursar integration.