# Architecture and Design

Exam Scheduler follows a modular layered architecture under the base package `edu.ieu.examscheduler`, separating domain models, persistence, I/O, scheduling logic, and the JavaFX user interface.

## Package Structure

| Package | Responsibility | Key Classes |
| :--- | :--- | :--- |
| `edu.ieu.examscheduler.model` | Core domain entities and relationships | `Student`, `Course`, `Classroom`, `TimeSlot`, `ExamPeriod`, `Exam`, `Schedule` |
| `edu.ieu.examscheduler.data` | Central in-memory state, editing, and SQLite persistence | `DataManager` (Singleton), `DatabaseManager`, `DataEditor`, `DatabaseException` |
| `edu.ieu.examscheduler.io` | CSV data import and CSV/PDF schedule export | `CSVImporter`, `ScheduleExporter` |
| `edu.ieu.examscheduler.scheduler` | Constraint validation, automatic scheduling, and manual moves | `ConstraintValidator`, `ScheduleGenerator`, `ExamMover` |
| `edu.ieu.examscheduler.ui` | JavaFX main window, four views, dialogs, and help menu | `MainWindow`, `ScheduleView`, `CourseView`, `ClassroomView`, `StudentView`, `DayView`, `ImportDialog`, `ExamPeriodDialog`, `MoveExamDialog`, `ManageDataDialog`, `HelpMenu` |

## Core Model Design
* **`Student` ↔ `Course`:** Many-to-many enrollment relationship used for conflict detection.
* **`Exam`:** Links one `Course` to one `TimeSlot` and one or more `Classroom` objects (`List<Classroom>`), plus a `seating` map (`Map<Student, Classroom>`) to track each student's room when a crowded course is split across multiple classrooms.
* **`Schedule`:** Holds the `ExamPeriod`, all scheduled `Exam` objects, an `outdated` flag, and query methods for all four views (`getExamByCourse`, `getExamsByClassroom`, `getExamsByStudent`, `getExamsByDay`).

## Scheduling & Persistence
* **Scheduling (`ScheduleGenerator` & `ConstraintValidator`):** Uses recursive backtracking with constraint pruning to satisfy all mandatory constraints (no student overlap, no consecutive slots on the same day, max 2 exams/day per student, no classroom double-booking, sufficient total capacity) while aiming for an even distribution across days.
* **Persistence (`DatabaseManager`):** Uses an embedded SQLite database to automatically save and restore imported entities, exam period settings, and generated schedules across restarts.
