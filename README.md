# 🎓 Student Course Planner (C Language)

A menu-driven **Student Course Planner** developed using the C programming language. This project helps students manage their academic courses, track completed subjects, plan semester schedules, and check course prerequisites, scheduling conflicts, and credit limits.

## 📌 Features

- **Course Catalog:** Displays course codes, names, credits, semester availability, time slots, and prerequisites.
- **Student Registration:** Register students using their Student ID and name.
- **Completed Courses Tracking:** Mark courses as completed and view completed courses.
- **Semester Course Planning:** Add eligible courses to a student's semester plan.
- **Prerequisite Validation:** Prevents students from adding courses without completing required prerequisite courses.
- **Scheduling Conflict Detection:** Detects overlapping course time slots.
- **Credit Limit Validation:** Prevents semester plans from exceeding the maximum recommended credit limit of 18 credits.
- **Course Suggestions:** Suggests courses for which a student meets the prerequisite requirements.
- **Circular Dependency Detection:** Checks for circular dependencies in the prerequisite structure using DFS (Depth-First Search).
- **Dynamic Memory Allocation:** Uses `realloc()` to dynamically manage semester course plans.

## 🛠️ Technologies Used

- **Programming Language:** C
- **Concepts Used:**
  - Structures (`struct`)
  - Arrays
  - Functions
  - Pointers
  - Dynamic Memory Allocation
  - Recursion
  - Depth-First Search (DFS)
  - Conditional Statements
  - Loops

## 📂 Project Structure

```text
Student-Course-Planner/
│
├── main.c
└── README.md
```

## ⚙️ Requirements

To compile and run this project, you need:

- GCC Compiler
- C-supported IDE or terminal
- Windows, Linux, or macOS

## 🚀 How to Run

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/Student-Course-Planner.git
```

### 2. Navigate to the Project Directory

```bash
cd Student-Course-Planner
```

### 3. Compile the Program

```bash
gcc main.c -o course_planner
```

### 4. Run the Program

**Windows:**

```bash
course_planner.exe
```

**Linux/macOS:**

```bash
./course_planner
```

## 📋 Menu Options

| Option | Function |
|---|---|
| 1 | Display Course Catalog |
| 2 | Register Student |
| 3 | Mark Course as Completed |
| 4 | Add Course to Semester Plan |
| 5 | Display Semester Plan |
| 6 | Suggest Eligible Courses |
| 7 | Check Prerequisite Cycles |
| 8 | Display Completed Courses |
| 9 | Exit |

## 📚 Course Information

The program includes 10 predefined courses, from `C101` to `C110`, with course details such as:

- Course code
- Course name
- Credit value
- Semester offered
- Time slot
- Prerequisite courses

## 🧠 Concepts Demonstrated

This project demonstrates the practical implementation of fundamental and intermediate C programming concepts, including structures, pointers, functions, arrays, dynamic memory allocation, recursion, and graph traversal.

## ⚠️ Limitations

- Course information is predefined in the program.
- Student data is stored in memory and is not saved permanently after the program exits.
- Student names are currently entered without spaces.
- The program supports a limited number of students and courses.

## 🎯 Project Objective

The objective of this project is to develop a simple academic course-planning system that demonstrates how C programming concepts can be used to solve practical student scheduling and course-management problems.

---

**Language:** C  
**Project Type:** Console-Based Application  
**Author:** Akhil Maurya
