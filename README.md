# 🎓 Student Management System – Java

<p align="center">
  A Java console application for managing students, courses, grades, and attendance.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-26-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 26"/>
  <img src="https://img.shields.io/badge/Ant-C71A36?style=for-the-badge" alt="Ant"/>
  <img src="https://img.shields.io/badge/OOP-Object--Oriented_Programming-3776AB?style=for-the-badge" alt="OOP Object--Oriented_Programming"/>
</p>

---

## 📌 About the Project

- **Students and courses** — Add, edit, and delete records by ID. Student IDs and course IDs must be unique within their respective lists.
- **Grades** — Select an existing student and course, enter a score from 0 to 100, and view the student's recorded scores and arithmetic average.
- **Attendance** — Enter `true` to increment a student's present count, or `false` to report an absence without incrementing it.
- **Student summaries** — Display each student's ID, name, age, courses with recorded grades, present count, and grade average.

Records are stored in memory. Each run starts with empty student and course lists.

---

## ✨ Key Features

- 📋 Add, edit, and delete records by ID.
- ⚙️ Record grades and calculate the average.
- 📊 Track attendance and display student summaries.

---

## 🚀 First demo

| Menu option | Example input |
|---|---|
| `1` Add Student | ID `1`, name `Ahmed`, age `20` |
| `4` Add Course | ID `101`, name `Java`, hours `3` |
| `7` Record Grade | Student `1`, course `101`, score `85` |
| `8` Record Attendance | Student `1`, present `true` |
| `9` Display Students | Ahmed appears with Java at 85, an average of 85, and a present count of 1. |

Options `2` and `3` edit or delete a student, `5` and `6` edit or delete a course, and `10` exits.

---

## 🧠 OOP Concepts Applied

| Class | Responsibility |
|---|---|
| `StudentManagementSystem` | Runs the menu, validates IDs and grades, and stores records in collections. |
| `Person`, `Student`, `Instructor` | Demonstrate inheritance and overriding `displayInfo()`. The menu manages student records. |
| `Course` | Stores the course ID, name, and hours. |
| `Grade` | Links a student and course to a recorded score. |

Browse the [Java source](src/studentmanagementsystem/) and the [Ant build file](build.xml).

---

## 🛠️ Technologies & Tools

<p align="center">
  <img src="https://img.shields.io/badge/Ant-1B6AC6?style=for-the-badge" alt="Ant"/>
  <img src="https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Repository"/>
</p>

The checked-in NetBeans project uses Ant.

---

## 📂 Project Structure

```text
StudentManagementSystem/
├── src/studentmanagementsystem/
│   ├── Person.java
│   ├── Student.java
│   ├── Instructor.java
│   ├── Course.java
│   ├── Grade.java
│   └── StudentManagementSystem.java
├── build.xml
└── README.md
```

---

## ▶️ How to Run

1. Install JDK 26 and Apache NetBeans. The checked-in [project configuration](nbproject/project.properties) targets Java 26.
2. Clone the repository and open its root folder as a project in NetBeans.
3. Choose JDK 26 as the project's Java platform and select **Run Project**. The entry point is [`StudentManagementSystem.java`](src/studentmanagementsystem/StudentManagementSystem.java).

With Ant and JDK 26 available on the command line, you can also run `ant run` from the repository root.

---

## 🎯 Learning Objectives

- Use object relationships, collections, and input validation in a menu-driven application.

---

## 👨‍💻 Developer

**[Ahmed Gaber](https://github.com/SymbianDevAhmed)**
