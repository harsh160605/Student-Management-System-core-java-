# Student Management System (Core Java)

A lightweight, console-based **Student Management System** developed in Core Java. This application allows users to perform basic CRUD (Create, Read, Update, Delete) operations on student records directly from the command line.

---

## 🚀 Features

- **Add Student**: Create a new student record with a unique ID, Name, Age, and Marks.
- **Display Students**: View a list of all registered student records.
- **Search Student**: Query a specific student's details using their unique Student ID.
- **Update Student**: Modify an existing student's Name, Age, and Marks.
- **Delete Student**: Remove a student record from the system.
- **Input Validation**: Basic try-catch exception handling to manage invalid inputs during student registration.

---

## 🛠️ Technology Stack

- **Language**: Java (SE 8 or higher)
- **Standard Libraries**:
  - `java.util.ArrayList` (for dynamic data storage)
  - `java.util.Scanner` (for user inputs)

---

## 📁 File Structure

- **[Student.java](file:///c:/Users/harsh/Downloads/Java%20projects/Student.java)**: The entity class containing the Student model (fields, constructor, getters, setters, and `toString()` override).
- **[StudentManagementSystem.java](file:///c:/Users/harsh/Downloads/Java%20projects/StudentManagementSystem.java)**: The controller class containing the interactive CLI menu and logic for managing the collection of students.

---

## 💻 How to Run

Follow these steps to run the application on your local machine:

### 1. Prerequisites
Ensure you have the Java Development Kit (JDK) installed and configured on your system. You can verify it by running:
```bash
java -version
```

### 2. Compilation
Navigate to the project directory and compile the Java source files:
```bash
javac Student.java StudentManagementSystem.java
```

### 3. Execution
Launch the application:
```bash
java StudentManagementSystem
```

---

## 📝 Usage Example

```text
===== Student Management System =====
1. Add Student
2. Display Students
3. Search Student
4. Update Student
5. Delete Student
6. Exit
Enter Choice : 1

Enter ID : 101
Enter Name : John Doe
Enter Age : 20
Enter Marks : 88.5
Student Added Successfully!
```
