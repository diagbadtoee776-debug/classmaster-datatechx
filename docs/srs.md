# 📄 Software Requirements Specification (SRS)
## Project: ClassMaster by DataTechx

## 1. Introduction
This document outlines the functional and non-functional requirements for the ClassMaster system. It serves as the primary technical guide for the 11DEVELOPERS engineering team.

## 2. Functional Requirements

### 2.1 Authentication & Authorization
*   **FR-01:** The system shall provide a secure login screen requiring username and password.
*   **FR-02:** Upon login, the system shall identify the user's role (Principal, VP, Sponsor, Teacher) and render the appropriate dashboard.

### 2.2 School Setup (White-Labeling)
*   **FR-03:** The Principal/Admin shall be able to input School Name, Address, Motto, and upload a Logo.
*   **FR-04:** The Admin shall be able to select the Grading Scale (e.g., Liberian 1-9, International A-F) and define the passing threshold.

### 2.3 User & Class Management
*   **FR-05:** The Admin shall be able to create Teacher accounts and assign them "Hats" (e.g., Subject Teacher for Grade 7 Math, Class Sponsor for Grade 8).
*   **FR-06:** The Class Sponsor shall be able to add students to their class, including Name, Sex, and Sponsor/Guardian info.

### 2.4 Grade Entry & Management
*   **FR-07:** Subject Teachers shall be able to enter scores for customizable categories (Quiz, Assignment, Test, Period Exam) for each student.
*   **FR-08:** The system shall automatically calculate totals and averages in real-time as scores are entered.
*   **FR-09:** Teachers shall have a "Save Draft" and "Submit to Sponsor" action for each grading period.

### 2.5 Attendance Tracking
*   **FR-10:** Subject Teachers shall be able to mark students as Present, Absent, or Late for their specific class periods.

### 2.6 Report Generation
*   **FR-11:** The Class Sponsor shall have a "Generate All Report Cards" button that creates a unified PDF document containing individual report cards for all students in the class.
*   **FR-12:** The generated report card shall include the school header, student info, grades table, attendance summary, teacher remark, and the unique Serial Number.

## 3. Non-Functional Requirements

### 3.1 Performance & Hardware Constraints
*   **NFR-01:** The frontend application must load in under 2 seconds on a standard 4GB RAM laptop using a modern web browser.
*   **NFR-02:** The system must be optimized for mobile web browsers (specifically targeting Android devices like the Tecno Spark series).

### 3.2 Reliability & Offline Capability
*   **NFR-03:** The system must utilize local browser storage (IndexedDB) or a lightweight local database to allow basic functionality (like grade entry) when the internet connection is lost.

### 3.3 Usability
*   **NFR-04:** The UI must be intuitive enough that a teacher with minimal computer literacy can enter grades and print a report card with less than 10 minutes of training.
*   **NFR-05:** The system must support high-contrast modes and clear typography for readability on low-resolution screens.

### 3.4 Security
*   **NFR-06:** Passwords must be hashed (e.g., using bcrypt) before storage.
*   **NFR-07:** API endpoints must enforce Role-Based Access Control (RBAC) to prevent unauthorized data access.