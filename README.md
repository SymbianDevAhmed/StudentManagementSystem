
# 🎓 Student Management System – Java

<p align="center">
  A Java application demonstrating object-oriented design, student and course management, grade calculation, and attendance tracking through an interactive console interface.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-26-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 26"/>
  <img src="https://img.shields.io/badge/Apache_Ant-Build_Tool-A81C7D?style=for-the-badge&logo=apacheant&logoColor=white" alt="Apache Ant"/>
  <img src="https://img.shields.io/badge/OOP-Object--Oriented_Programming-3776AB?style=for-the-badge" alt="OOP"/>
  <img src="https://img.shields.io/badge/Interface-Console-1F4E78?style=for-the-badge" alt="Console"/>
</p>

---

## 📌 About the Project

The **Student Management System** is a Java project developed to practise Object-Oriented Programming (OOP), collection management, CRUD-style operations, and data validation through an interactive academic management application.

The system allows users to manage students and courses, record academic grades, track student attendance, and display individual student summaries.

The application combines object-oriented design with the Java Collections Framework to manage relationships between students, courses, and academic records.

The current implementation operates through a menu-driven console interface and stores application data in memory during execution.

---

## ✨ Key Features

- 👤 **Student Management** — Add, edit, delete, and retrieve students using unique student IDs.
- 📚 **Course Management** — Create, update, delete, and retrieve courses with individual names and course hours.
- 📝 **Grade Management** — Record academic scores associated with existing students and courses.
- 📊 **Average Grade Calculation** — Calculate the arithmetic mean of a student's recorded grades.
- 📅 **Attendance Tracking** — Record attendance status and maintain the number of times each student is present.
- 📋 **Student Summary** — Display student information, recorded courses, grades, attendance, and average scores.
- 🔐 **Data Validation** — Check duplicate IDs, record existence, and valid grade ranges.
- 🔍 **ID-Based Searching** — Locate students and courses through their identifiers.
- 💻 **Interactive Console Menu** — Access academic management operations through a structured menu.

---

## 🧠 OOP Concepts Applied

| Concept | Description |
|---|---|
| **Classes and Objects** | Represent students, instructors, courses, and academic grades as Java objects. |
| **Encapsulation** | Store object attributes in private fields and provide access through getters and setters. |
| **Inheritance** | Extend the `Person` base class through `Student` and `Instructor`. |
| **Polymorphism** | Allow subclasses to provide specialised implementations of inherited behaviour. |
| **Method Overriding** | Override `displayInfo()` to display student-specific and instructor-specific information. |
| **Constructor Chaining** | Initialise inherited person attributes through `super()`. |
| **Association** | Connect grade records with existing student and course objects. |
| **Collections** | Manage students, courses, and grades using `List` and `ArrayList`. |
| **Key-Value Mapping** | Associate student IDs with attendance counts using `Map` and `HashMap`. |

---

## 🛠️ Technologies & Tools

<p align="center">
  <img src="https://img.shields.io/badge/Apache_NetBeans-IDE-1B6AC6?style=for-the-badge&logo=apachenetbeanside&logoColor=white" alt="Apache NetBeans"/>
  <img src="https://img.shields.io/badge/IntelliJ_IDEA-IDE-000000?style=for-the-badge&logo=intellijidea&logoColor=white" alt="IntelliJ IDEA"/>
  <img src="https://img.shields.io/badge/Java-Collections_Framework-3776AB?style=for-the-badge" alt="Java Collections Framework"/>
  <img src="https://img.shields.io/badge/Git-Version_Control-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git"/>
  <img src="https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
</p>

The repository includes an Apache NetBeans project configured with Java 26 and Apache Ant, alongside IntelliJ IDEA project configuration files.

The application uses the standard Java library, including:

- `ArrayList`
- `List`
- `HashMap`
- `Map`
- `Scanner`

No external application dependencies or database configuration are required.

---

## 📂 Project Structure

```text
StudentManagementSystem/
├── .idea/
├── nbproject/
│   ├── build-impl.xml
│   ├── genfiles.properties
│   ├── project.properties
│   └── project.xml
├── src/
│   └── studentmanagementsystem/
│       ├── StudentManagementSystem.java
│       ├── Person.java
│       ├── Student.java
│       ├── Instructor.java
│       ├── Course.java
│       └── Grade.java
├── .gitignore
├── build.xml
├── manifest.mf
├── StudentManagementSystem.iml
└── README.md
```

### Class Responsibilities

| Class | Responsibility |
|---|---|
| [`StudentManagementSystem`](src/studentmanagementsystem/StudentManagementSystem.java) | Application entry point, console menu, data collections, and academic management operations. |
| [`Person`](src/studentmanagementsystem/Person.java) | Base class defining common person attributes and information display behaviour. |
| [`Student`](src/studentmanagementsystem/Student.java) | Extends `Person` and introduces student-specific age information. |
| [`Instructor`](src/studentmanagementsystem/Instructor.java) | Extends `Person` and introduces instructor specialisation information. |
| [`Course`](src/studentmanagementsystem/Course.java) | Represents a course with an ID, name, and number of hours. |
| [`Grade`](src/studentmanagementsystem/Grade.java) | Associates a student and course with a recorded academic score. |

---

## 🔗 System Architecture

```mermaid
classDiagram
    direction TB
    Person <|-- Student
    Person <|-- Instructor
    Grade --> Student : references
    Grade --> Course : references
    StudentManagementSystem --> Student : manages
    StudentManagementSystem --> Course : manages
    StudentManagementSystem --> Grade : records
```

The application uses inheritance to represent shared person attributes, while grade records establish associations between students and courses.

The main application class coordinates data management, user interaction, attendance tracking, and grade calculations.

The `Instructor` class demonstrates inheritance and method overriding but is not currently integrated into the interactive management menu.

### Application Workflow

```mermaid
graph TD
    A["Start Application"] --> B["Display Main Menu"]
    B --> C["Manage Students"]
    B --> D["Manage Courses"]
    B --> E["Record Grades"]
    B --> F["Record Attendance"]
    B --> G["Display Students"]
    B --> H["Exit Application"]
    C --> B
    D --> B
    E --> B
    F --> B
    G --> B
```

---

## 🗃️ Data Management

The application maintains four in-memory data collections.

| Collection | Data Structure | Purpose |
|---|---|---|
| Students | `List<Student>` | Store registered student objects. |
| Courses | `List<Course>` | Store available academic courses. |
| Grades | `List<Grade>` | Store student-course grade records. |
| Attendance | `Map<Integer, Integer>` | Associate student IDs with attendance counts. |

```java
private static final List<Student> students = new ArrayList<>();
private static final List<Course> courses = new ArrayList<>();
private static final List<Grade> grades = new ArrayList<>();
private static final Map<Integer, Integer> attendance = new HashMap<>();
```

The collections are initialised when the application starts and remain available throughout the current execution session.

---

## 🖥️ Console Menu

The application provides an interactive console interface for accessing its academic management operations.

```text
===== Student Management System =====
1. Add Student
2. Edit Student
3. Delete Student
4. Add Course
5. Edit Course
6. Delete Course
7. Record Grade
8. Record Attendance
9. Display Students
10. Exit

Choose an option:
```

### Available Operations

| Option | Operation | Description |
|---:|---|---|
| 1 | Add Student | Register a student with an ID, name, and age. |
| 2 | Edit Student | Update the name and age of an existing student. |
| 3 | Delete Student | Remove a student from the student collection. |
| 4 | Add Course | Register a course with an ID, name, and hours. |
| 5 | Edit Course | Update the name and hours of an existing course. |
| 6 | Delete Course | Remove a course from the course collection. |
| 7 | Record Grade | Associate a student and course with an academic score. |
| 8 | Record Attendance | Record whether a selected student is present or absent. |
| 9 | Display Students | Display student information and academic summaries. |
| 10 | Exit | Close the console application. |

---

## ⚙️ Core Application Logic

### Student Management

Students are identified by unique integer IDs.

The application supports adding, editing, deleting, and retrieving student records using the following methods:

```java
addStudent()
findStudentById()
editStudent()
deleteStudent()
```

Before adding a student, the application searches the existing student collection to prevent duplicate IDs.

### Course Management

Courses contain an ID, name, and number of academic hours.

The application supports the following course management methods:

```java
addCourse()
findCourseById()
editCourse()
deleteCourse()
```

Course records are stored independently and referenced by academic grade objects.

### Grade Management

Each `Grade` object contains references to an existing student and course, together with a numerical score.

```java
Grade grade = new Grade(student, course, score);
grades.add(grade);
```

The interactive menu checks that both the student and course exist before recording a grade.

Scores below 0 or above 100 are rejected by the console input validation.

### Average Grade Calculation

The application calculates a student's average grade by summing all recorded scores associated with that student and dividing the total by the number of grade records.

```java
public static double calculateGrade(Student student) {

    double total = 0;
    int count = 0;

    for (Grade grade : grades) {

        if (grade.getStudent() == student) {
            total += grade.getScore();
            count++;
        }
    }

    if (count == 0) {
        return 0;
    }

    return total / count;
}
```

The calculation uses an unweighted arithmetic mean rather than weighting scores according to course hours.

If no grades have been recorded, the method returns `0`.

### Attendance Tracking

Attendance is managed through a `HashMap` that associates each student ID with their recorded presence count.

```java
int currentAttendance = attendance.getOrDefault(studentId, 0);

attendance.put(studentId, currentAttendance + 1);
```

When a student is marked as present, their attendance count increases by one.

When a student is marked as absent, the application displays an absence message without increasing the attendance count.

---

## 🔐 Data Validation & Business Rules

| Validation Rule | System Behaviour |
|---|---|
| Duplicate Student ID | Rejects the new student record. |
| Duplicate Course ID | Rejects the new course record. |
| Unknown Student ID | Displays a student-not-found message when required. |
| Unknown Course ID | Displays a course-not-found message when required. |
| Grade Below 0 | Rejects the entered score. |
| Grade Above 100 | Rejects the entered score. |
| Student Without Grades | Returns an average grade of `0`. |
| Student Without Attendance | Returns an attendance count of `0`. |
| Empty Student Collection | Displays a no-students-found message. |
| Invalid Numeric Menu Option | Displays an invalid-option message. |

The current implementation provides basic application-level validation for academic management operations.

---

## ▶️ How to Run

### Prerequisites

- Java Development Kit (JDK 26 for the existing NetBeans build configuration)
- Apache NetBeans or IntelliJ IDEA
- Apache Ant for building through the existing Ant configuration
- Git (optional)

### 1. Clone the Repository

```bash
git clone https://github.com/SymbianDevAhmed/StudentManagementSystem.git
cd StudentManagementSystem
```

### 2. Configure the Project

**Using Apache NetBeans**

1. Open the project directory in NetBeans.
2. Configure the Java platform to use JDK 26.
3. Allow NetBeans to load the existing Ant project configuration.

**Using IntelliJ IDEA**

1. Open the project directory in IntelliJ IDEA.
2. Configure a compatible Project SDK, such as JDK 26.
3. Ensure that `src` is marked as the Sources Root.

### 3. Run the Application

Navigate to:

[`StudentManagementSystem.java`](src/studentmanagementsystem/StudentManagementSystem.java)

Run the `main()` method and select an operation from the console menu.

### Using the Command Line

From the project root:

```bash
javac -d out src/studentmanagementsystem/*.java
java -cp out studentmanagementsystem.StudentManagementSystem
```

The application starts with empty student, course, grade, and attendance collections.

---

## 📊 Example Output

The following example demonstrates a student record created through the console menu, with two recorded grades and three recorded attendances.

```text
===== Students =====
ID: 101
Name: Ahmed
Age: 22
Courses and Grades:
- Java Fundamentals: 90.0
- Software Testing: 95.0
Attendance: 3
Average Grade: 92.5
--------------------
```

### Student Summary

| Attribute | Value |
|---|---|
| Student ID | 101 |
| Student Name | Ahmed |
| Age | 22 |
| Recorded Grade Entries | 2 |
| Attendance Count | 3 |
| Average Grade | 92.5 |

### Academic Grade Summary

| Course | Recorded Score |
|---|---:|
| Java Fundamentals | 90.0 |
| Software Testing | 95.0 |
| **Average Grade** | **92.5** |

The example represents an illustrative scenario based on the current application logic. Records must be entered through the console menu before displaying this summary.

---

## 🧪 Suggested Manual Test Scenarios

The following scenarios can be used to verify the application's core functionality.

| Test ID | Test Scenario | Expected Result |
|---|---|---|
| TC-01 | Add a student with a unique ID. | Student added successfully. |
| TC-02 | Add another student with the same ID. | Duplicate student ID rejected. |
| TC-03 | Edit an existing student. | Student information updated. |
| TC-04 | Delete an existing student. | Student removed from the student collection. |
| TC-05 | Add a course with a unique ID. | Course added successfully. |
| TC-06 | Add another course with the same ID. | Duplicate course ID rejected. |
| TC-07 | Record a valid grade of 90. | Grade recorded successfully. |
| TC-08 | Record a grade of -1. | Invalid score rejected. |
| TC-09 | Record a grade of 101. | Invalid score rejected. |
| TC-10 | Record grades of 90 and 95. | Average grade calculated as 92.5. |
| TC-11 | Mark a student as present. | Attendance count increases by one. |
| TC-12 | Mark a student as absent. | Attendance count remains unchanged. |
| TC-13 | Display students when no records exist. | No students found message displayed. |
| TC-14 | Enter an unsupported numeric menu option. | Invalid option message displayed. |
| TC-15 | Select the Exit option. | Application terminates. |

These scenarios are proposed manual checks based on the source code, not recorded test execution results.

---

## 📋 Project Scope

This project focuses on Java fundamentals, object-oriented design, academic record management, and basic data validation rather than a production-ready student information system.

### Current Limitations

- All application data is stored in memory and is lost when the application closes.
- No database integration or persistent storage.
- No authentication or role-based access control.
- Instructor management is not integrated into the interactive menu.
- No dedicated course enrolment management.
- Multiple grade records can be created for the same student and course.
- Attendance tracking counts presence without storing dates or historical attendance records.
- Deleting students or courses does not automatically remove associated grade or attendance records.
- Average grades are not weighted by course hours.
- Input validation does not comprehensively handle invalid numeric formats, ages, course hours, or non-finite scores.
- No automated test suite is included in the repository.

These limitations provide opportunities for future development, improved data consistency, and more comprehensive software testing.

---

## 🎯 Learning Objectives

- Apply Java fundamentals and Object-Oriented Programming to an academic management scenario.
- Design classes with clearly defined attributes and responsibilities.
- Implement inheritance, encapsulation, and method overriding.
- Understand polymorphism and constructor chaining.
- Establish relationships between students, courses, and academic records.
- Manage dynamic collections using `List` and `ArrayList`.
- Use `HashMap` for key-value-based attendance tracking.
- Implement CRUD-style operations and ID-based searching.
- Apply input validation and application business rules.
- Calculate academic averages using stored grade records.
- Build interactive console applications using `Scanner`.
- Design manual test scenarios for application functionality.
- Work with Apache Ant project configuration and version control.

---

## 👨‍💻 Author

**[Ahmed Gaber](https://github.com/SymbianDevAhmed)**
