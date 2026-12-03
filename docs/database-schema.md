# 🗄️ Database Schema
## Project: ClassMaster by DataTechx

This document outlines the core database entities and their relationships.

## 1. Core Entities

### `schools`
*Stores white-label information for each school using the system.*
*   `id` (PK)
*   `name` (String)
*   `address` (String)
*   `motto` (String)
*   `logo_url` (String)
*   `grading_scale` (Enum: 'liberian_1_9', 'international_a_f')
*   `passing_threshold` (Integer, e.g., 70)

### `users`
*Stores login credentials and roles.*
*   `id` (PK)
*   `username` (String, Unique)
*   `password_hash` (String)
*   `full_name` (String)
*   `role` (Enum: 'principal', 'vice_principal', 'sponsor', 'subject_teacher')
*   `school_id` (FK -> schools)

### `academic_years`
*Tracks different school years to allow historical data and promotions.*
*   `id` (PK)
*   `year_name` (String, e.g., "2025-2026")
*   `is_active` (Boolean)

### `classes`
*e.g., Grade 7, Grade 8, JHS 3.*
*   `id` (PK)
*   `name` (String)
*   `school_id` (FK -> schools)

### `subjects`
*e.g., Mathematics, English, Science.*
*   `id` (PK)
*   `name` (String)
*   `school_id` (FK -> schools)

### `students`
*The learners.*
*   `id` (PK)
*   `first_name` (String)
*   `last_name` (String)
*   `sex` (Enum: 'M', 'F')
*   `class_id` (FK -> classes)
*   `academic_year_id` (FK -> academic_years)

## 2. Relationship & Workflow Entities

### `teacher_assignments`
*The "Many Hats" table. Defines what a teacher teaches and what class they sponsor.*
*   `id` (PK)
*   `user_id` (FK -> users)
*   `class_id` (FK -> classes)
*   `subject_id` (FK -> subjects, Nullable)
*   `role_type` (Enum: 'subject_teacher', 'class_sponsor')

### `grading_categories`
*Allows schools to customize how grades are calculated (Quiz, Test, Period, Exam).*
*   `id` (PK)
*   `name` (String, e.g., "Period 1 Exam")
*   `max_score` (Integer)
*   `weight` (Float)
*   `academic_year_id` (FK -> academic_years)

### `scores`
*The actual grades entered by teachers.*
*   `id` (PK)
*   `student_id` (FK -> students)
*   `subject_id` (FK -> subjects)
*   `category_id` (FK -> grading_categories)
*   `score` (Float)
*   `status` (Enum: 'draft', 'submitted', 'approved', 'locked')
*   `submitted_by` (FK -> users)

### `attendance`
*Daily or period-based attendance records.*
*   `id` (PK)
*   `student_id` (FK -> students)
*   `date` (Date)
*   `status` (Enum: 'present', 'absent', 'late')
*   `marked_by` (FK -> users)

### `report_cards`
*Metadata for generated PDFs.*
*   `id` (PK)
*   `student_id` (FK -> students)
*   `academic_year_id` (FK -> academic_years)
*   `serial_number` (String, Unique, e.g., "PHS-2026-0042")
*   `generated_at` (Timestamp)
*   `is_promoted` (Boolean)