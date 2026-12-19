# Exam Scheduler

**Exam Scheduler** is a standalone Java/JavaFX desktop application developed for **SE302 (Software Engineering)** at **Izmir University of Economics** (Section 2, Team 3). It helps student affairs staff automatically generate, view, refine, and export conflict-free exam schedules completely offline.

## Key Features
* **Bulk CSV Import & Validation:** Imports classrooms, courses, students, and attendance lists from CSV files with format/consistency validation and safe re-importing.
* **Automatic Conflict-Free Scheduling:** Uses a backtracking algorithm that enforces all mandatory constraints:
  * No student has two exams in the same time slot.
  * No student has exams in consecutive time slots on the same day.
  * No student has more than two exams on the same day.
  * No classroom hosts more than one exam in the same time slot.
  * Crowded courses exceeding a single room's capacity are split across multiple classrooms in the same time slot, with individual student seating tracked.
* **Four Schedule Views:** View the generated timetable by **Course**, **Classroom**, **Student**, or **Day**.
* **Manual Adjustments & Data Editing:** Move exams manually (with instant constraint validation) and add/edit/delete courses, classrooms, students, and registrations.
* **CSV & PDF Export:** Export any of the four views to UTF-8 CSV or printable A4 PDF files.
* **Offline Persistence:** Stores all imported data and generated schedules locally in an embedded SQLite database—no external database server required.

## Team — Section 2, Team 3
* **Ali Veysel Avcı**
* **Arda Karakaş**
* **Buse Güvenç**
* **Eren Gündoğdu**
* **Eylül Candan**
* **Ramazan Koç**

## Quick Links
* **[[Installation and Setup|Installation-and-Setup]]** — System requirements, setup file, and building from source.
* **[[User Guide|User-Guide]]** — Step-by-step instructions for importing data, generating schedules, and exporting.
* **[[Architecture and Design|Architecture-and-Design]]** — Package structure, core classes, and database overview.
* **[[Testing and Troubleshooting|Testing-and-Troubleshooting]]** — Running unit tests and resolving common issues.
