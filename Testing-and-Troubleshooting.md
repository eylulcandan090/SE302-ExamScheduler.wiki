# Testing and Troubleshooting

## Automated Test Suite
The project uses **JUnit 5**. Run the full test suite with:

```bash
mvn clean test
```

There are **90 unit tests**, all passing. They cover:
* the model classes (`Exam`, `Schedule`),
* the constraint validator and the scheduling algorithm, including the "no valid schedule" report,
* manual exam moves (`ExamMover`),
* CSV import with valid and invalid sample files,
* manual data editing (`DataEditor`),
* CSV and PDF export of all four views,
* the SQLite storage (`DatabaseManager`).

## Manual Testing
Every requirement was also tested by hand with the sample data: import, exam period, generation (10 × 3 works, 9 × 3 shows an explanation), the four views, valid and invalid manual moves, manual data editing, export, restart of the application, and installation with the setup file on a clean Windows without Java (Windows Sandbox). Screenshots are in the final project report.

## Troubleshooting

| Problem | Solution |
| :--- | :--- |
| **"No valid schedule could be found"** | The exam period is too short. Follow the suggestion in the message, for example use at least 10 days with 3 slots for the sample data. |
| **"Please import the data and define the exam period first"** | Import the classrooms and the course registrations and define the exam period before generating. |
| **The schedule is marked "Outdated"** | The data or the exam period changed after the schedule was generated. Click **Regenerate** (or **Generate Schedule**). |
| **Import summary lists problems** | Each problem shows the file, line number and reason. Fix those lines in the CSV file and import it again. |
| **Exported CSV opens in one column in Excel** | Excel with a Turkish (or other) locale expects `;` as separator. Use **Data → Text to Columns → Delimited → Comma**. |
| **Windows SmartScreen blocks the setup** | Choose **More info → Run anyway**. The setup file is not code-signed. |
| **Start from a clean state** | Close the application and delete `%APPDATA%\ExamScheduler\examscheduler.db`. |
| **`installer\build.bat`: "ExamScheduler already exists"** | Close any running Exam Scheduler, then run the script again. |
| **`iscc` is not recognized** | Add the Inno Setup folder to the `PATH`, e.g. `$env:Path += ";C:\Program Files\Inno Setup 7"` in PowerShell. |