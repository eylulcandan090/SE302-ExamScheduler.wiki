
# User Guide

This guide walks through the complete workflow of preparing an exam schedule in **Exam Scheduler**. An offline copy of the user manual is also available inside the app under **Help → User Manual**.

## 1. Importing Data (CSV)
Open **File → Import CSV...** (or click **Import CSV** on the toolbar) to load your files:
* **Classrooms (`AllClassroomsAndTheirCapacities.csv`):** Classroom name and integer seating capacity.
* **Courses (`AllCourses.csv`):** List of course codes.
* **Students (`AllStudents.csv`):** List of student IDs.
* **Attendance Lists (`AllAttendanceLists.csv`):** Course-to-student registrations.

The importer validates all rows (missing/non-numeric capacities, duplicate IDs, unknown students/courses) and reports any errors without crashing. Re-importing a modified file replaces the previous data without creating duplicates and marks any existing schedule as **outdated**.

## 2. Defining the Exam Period
Open the **Exam Period** settings dialog to configure:
* **Number of Days** in the exam period.
* **Time Slots per Day** and the **Start Time** for each slot (e.g., `09:00`, `13:30`).

Changing the exam period also marks any previously generated schedule as **outdated**.

## 3. Generating the Schedule
Click **Generate Schedule** to run the automatic backtracking scheduler:
* If a valid schedule exists, every course is assigned to one day/time slot and one or more classrooms, and students in split courses are assigned individual seats.
* If no valid schedule satisfies all mandatory constraints, the application does **not** produce an invalid schedule; instead, it reports which exams could not be placed and suggests increasing the number of days or time slots.

## 4. Viewing the Schedule
Use the four read-only views in the main window (each includes a searchable left panel):
* **Course View:** Shows day, time slot, start time, assigned classroom(s), and student count per classroom for each course.
* **Classroom View:** Shows every time slot in the exam period for a selected classroom, marking unused slots as `Free`.
* **Student View:** Shows all exams of a selected student along with the exact classroom where that student is seated.
* **Day View:** Groups all exams of a selected day by time slot.

## 5. Manual Adjustments & Data Management
* **Move Exam:** Select an exam and move it to another time slot or classroom. The system validates all mandatory constraints immediately and rejects any invalid move with a clear explanation.
* **Manage Data:** Add, edit, or delete individual courses, classrooms, students, and registrations directly from the UI.

## 6. Exporting the Schedule
Click **File → Export...** (or the **Export** button) to export the current schedule in either **CSV** (UTF-8) or **PDF** (printable A4 table) format for any of the four views (`course`, `classroom`, `student`, `day`).
