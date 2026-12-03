# 📜 Business Rules
## Project: ClassMaster by DataTechx

These are the strict, non-negotiable laws that the ClassMaster system must enforce at all times.

### 1. Role & Access Rules
*   **Rule 1.1:** A Subject Teacher can ONLY view and edit grades for the specific subjects and classes they are assigned to.
*   **Rule 1.2:** A Class Sponsor can ONLY generate report cards for the specific class they sponsor.
*   **Rule 1.3:** Only the Principal has the authority to "Lock" grades and authorize student promotion at the end of the academic year.

### 2. Grading & Submission Workflow Rules
*   **Rule 2.1:** A Subject Teacher can save grades as a "Draft" as many times as they want.
*   **Rule 2.2:** Once a Subject Teacher clicks "Submit to Sponsor", the grades are locked for the teacher. They cannot edit them unless the Sponsor "Returns" them with a comment.
*   **Rule 2.3:** A Class Sponsor CANNOT generate final report cards until 100% of the assigned Subject Teachers for that class have submitted their grades.

### 3. Calculation & Promotion Rules
*   **Rule 3.1:** The system must automatically calculate Period Averages, Semester Averages, and Yearly Averages based on the weights defined in the School Setup.
*   **Rule 3.2:** A student is only eligible for promotion to the next grade if their Yearly Average meets the minimum passing threshold defined in the School Setup (e.g., 70%).
*   **Rule 3.3:** Class positioning (1st, 2nd, 3rd) must be calculated automatically based on the Yearly Average. Ties must be handled gracefully (e.g., two 1st places, next is 3rd).

### 4. Security & Integrity Rules
*   **Rule 4.1:** Every generated PDF report card MUST have a unique, system-generated Serial Number (e.g., `PHS-2026-0042`).
*   **Rule 4.2:** Once the Principal approves and locks the final grades for a semester, NO user (including the Principal) can edit the grades without creating a formal "Amendment Request" log.
*   **Rule 4.3:** The school logo uploaded in settings must be applied as a faint, un-removable watermark on all printed report cards to prevent forgery.

### 5. Attendance Rules
*   **Rule 5.1:** Attendance is taken per period, per subject. The Subject Teacher teaching that specific period is responsible for marking it.
*   **Rule 5.2:** The final report card must aggregate all subject attendance to show Total Days Present, Total Days Absent, and Attendance Percentage.