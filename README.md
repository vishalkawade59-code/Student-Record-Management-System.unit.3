# Student Record and Academic Management System (Version 3)

**Modular Programming and Persistent Data Management**

A beginner-friendly, modular Python console application for managing student academic records, subject marks, attendance tracking, grade calculation, and persistent report card generation using JSON and text files with comprehensive exception handling.

---

## Key Features

- **Modular Architecture:** Clean separation of concerns across `validators.py`, `calculations.py`, `file_handler.py`, `student_operations.py`, `report_generator.py`, and `main.py`.
- **Persistent Storage (JSON & Text):** Automatically loads student records from `data/students.json` on startup, saves updates permanently, exports formatted `.txt` report cards into `data/reports/`, and appends audit entries to `data/reports/activity_log.txt`.
- **Complete 12-Option Console Menu:** Supports registration, searching, updating, deletion, tabular display, average calculation, grade generation, attendance analysis, report card creation, manual save, manual reload, and clean exit.
- **Python Built-in Functions:** Demonstrates practical usage of `sum()`, `max()`, `min()`, `len()`, `sorted()`, `zip()`, and `enumerate()`.
- **Robust Exception Handling:** Gracefully recovers from invalid marks, incorrect/duplicate roll numbers, missing student records, missing or corrupted JSON files, invalid menu selections, and non-numeric input without crashing.

---

## Project Folder Structure

```text
Student-Record-Management-System-V3/
├── src/
│   ├── main.py
│   ├── student_operations.py
│   ├── calculations.py
│   ├── file_handler.py
│   ├── report_generator.py
│   └── validators.py
├── data/
│   ├── students.json
│   └── reports/
│       ├── report_CS101.txt
│       └── activity_log.txt
├── docs/
│   ├── functional_design.md
│   ├── algorithms.md
│   ├── flowcharts.md
│   ├── pseudocode.md
│   ├── function_documentation.md
│   ├── file_handling_documentation.md
│   ├── exception_handling_report.md
│   └── testing_report.md
├── screenshots/
│   └── README.md
├── README.md
└── .gitignore
```

---

## Requirements

- **Python 3.8+** (uses only the Python Standard Library: `json`, `os`, `sys`, `datetime` — no external packages required).

---

## How to Run

1. Open a terminal and navigate to the project root folder:
   ```bash
   cd Student-Record-Management-System-V3
   ```
2. Run the application:
   ```bash
   python src/main.py
   ```
3. On startup, the program automatically loads existing records from `data/students.json` (5 sample students are pre-loaded).

---

## Menu Options

1. **Register Student** — Add a new student with marks and attendance, then auto-save.
2. **Search Student** — Find students by Roll Number or partial Name.
3. **Update Student** — Modify name, department, semester, marks, or attendance.
4. **Delete Student** — Confirm and remove a student record permanently.
5. **Display All Students** — View a sorted summary table of all records.
6. **Calculate Average Marks** — View individual or class-wide average statistics.
7. **Generate Grades** — View letter grades (`A+` through `F`) and academic remarks.
8. **Calculate Attendance** — View attendance percentages and 75% eligibility status.
9. **Generate Student Report Card** — Print and save a `.txt` report card to `data/reports/`.
10. **Save Records** — Manually save in-memory records to `data/students.json`.
11. **Load Records** — Reload records from `data/students.json`.
12. **Exit** — Save records and exit cleanly.

---

## Documentation Index

- [Functional Design Document](docs/functional_design.md)
- [Algorithms](docs/algorithms.md)
- [Flowcharts (Mermaid)](docs/flowcharts.md)
- [Pseudocode](docs/pseudocode.md)
- [Function & Built-ins Documentation](docs/function_documentation.md)
- [File Handling Documentation](docs/file_handling_documentation.md)
- [Exception Handling Report](docs/exception_handling_report.md)
- [Project Testing Report](docs/testing_report.md)
