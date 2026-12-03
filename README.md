# 🎓 ClassMaster by DataTechx

**An offline-first, multi-role school management and automated report card generation system.**

![DataTechx](https://img.shields.io/badge/Powered%20by-DataTechx-orange)
![Status](https://img.shields.io/badge/Status-In%20Development-blue)
![Team](https://img.shields.io/badge/Team-11DEVELOPERS-green)

---

## 📖 About ClassMaster

ClassMaster is a comprehensive digital solution designed specifically for the Liberian education system. It replaces the traditional, error-prone paper-based grading system with a secure, web-based platform that works seamlessly on low-end devices. 

Built to handle the unique workflow of local schools, it supports multiple roles (Principal, Vice Principal, Class Sponsor, Subject Teacher) and automates the complex calculations required for end-of-term report cards.

## ✨ Key Features

### 🏫 White-Label Support
* Fully customizable for any school.
* Upload school logo (auto-converts to report card watermark).
* Set custom school motto, address, and theme colors.
* Unique Serial Number generation for every report card to prevent forgery.

### 🎭 Multi-Role Access Control
* **Principal:** School-wide oversight, final approval, and student promotion.
* **Vice Principal:** Quality assurance and grade verification.
* **Class Sponsor:** Manages a specific class, aggregates subject grades, and generates report cards.
* **Subject Teacher:** Enters grades and takes attendance for specific subjects across multiple classes.

### 📊 Flexible Grading Engine
* Customizable grading structures (Quizzes, Assignments, Tests, Periods, Exams).
* Supports both Liberian Public School scales (1-9) and International scales (A-F).
* Period-by-period grade entry with auto-calculation of Semester and Yearly averages.

### 🖨️ Automated Report Generation
* One-click generation of all student report cards at the end of the semester.
* Replicates the official Ministry of Education / Local School report card formats.
* Includes automated Promotion Statements.

## 📚 Project Documentation

This project is built with strict engineering standards. All technical and product specifications are located in the `docs/` folder:

* 📄 **[Product Requirements Document (PRD)](./docs/prd.md)** - The business vision, goals, and user personas.
* 📄 **[Software Requirements Specification (SRS)](./docs/srs.md)** - Functional and non-functional technical requirements.
* 📜 **[Business Rules](./docs/business-rules.md)** - The strict logic and laws the system must enforce.
* 🏗️ **[System Architecture](./docs/architecture.md)** - High-level overview, tech stack, and data flow.
* 🗄️ **[Database Schema](./docs/database-schema.md)** - Entity relationships and table structures.

## 🛠️ Tech Stack

* **Frontend:** React.js (Vite) - Lightweight, fast, runs on 4GB RAM laptops.
* **Backend:** Python (FastAPI) - High performance, low memory footprint.
* **Database:** Cloud PostgreSQL (Supabase) or Local SQLite for offline mode.
* **PDF Generation:** Client-side JS libraries for lightweight report printing.

## 📁 Project Structure

```text
classmaster-datatechx/
│
├── client/                 # React.js Frontend (Vite)
│   ├── src/                # Components, Pages, CSS
│   └── public/             # Static assets
│
├── server/                 # Python FastAPI Backend
│   ├── main.py             # API entry point
│   ├── models/             # Database models
│   └── routes/             # API endpoints
│
├── docs/                   # Project Documentation
│   ├── prd.md              # Product Requirements
│   ├── srs.md              # Software Requirements
│   ├── business-rules.md   # Business Logic
│   ├── architecture.md     # System Architecture
│   └── database-schema.md  # Database Tables
│
└── README.md               # This file