# Installation and Setup

## System Requirements
* **Operating System:** Windows 10 or 11 (64-bit)
* **Java:** Not required for end users. The setup file contains the application together with its own Java 21 runtime (tested on a clean Windows without Java).
* **Network:** None required. The application runs completely offline.
* **Database:** None required. An embedded SQLite database is created automatically.

## Option 1: End-User Installation (Recommended)
1. Open the **[Releases](https://github.com/eylulcandan090/SE302-ExamScheduler/releases)** page of this repository.
2. Download **`ExamScheduler-Setup-1.0.0.exe`** from the latest release (**v1.0.0**).
3. Double-click the file and follow the setup wizard. If Windows SmartScreen appears, choose **More info → Run anyway**.
4. Start **Exam Scheduler** from the Start menu or the desktop shortcut.

The application is installed for the current user into `%LOCALAPPDATA%\Programs\ExamScheduler` (no administrator rights needed). It can be removed with **Uninstall Exam Scheduler** or from Windows **Settings → Apps**.

Your data and the last schedule are stored in `%APPDATA%\ExamScheduler\examscheduler.db`. Deleting this file resets the application to an empty state.

## Option 2: Building and Running from Source (Developers)

### Prerequisites
* **JDK 21**
* **Apache Maven 3.9+**
* **Git** (or download the *Source code (zip)* from the release)

### Steps
1. Clone the repository:
   ```bash
   git clone https://github.com/eylulcandan090/SE302-ExamScheduler.git
   cd SE302-ExamScheduler
   ```
2. Run the application:
   ```bash
   mvn clean javafx:run
   ```
3. Run the unit tests:
   ```bash
   mvn clean test
   ```

## Building the Setup File
Additional requirement: **Inno Setup 6 or 7** with `iscc` on the `PATH`.

```bat
installer\build.bat
```

The script builds the application JAR with Maven, creates an application folder with its own Java runtime using `jpackage`, and compiles `installer\ExamScheduler.iss` into `installer\output\ExamScheduler-Setup-1.0.0.exe`.

## Sample Data
The sample CSV files are in `src/test/resources/csv`. Import `sampleData_AllClassroomsAndTheirCapacities.csv` as **Classrooms** and `sampleData_AllAttendanceLists.csv` as **Course Registrations**. The sample data (10 classrooms, 20 courses, 239 students) can be scheduled with at least **10 days × 3 slots**.