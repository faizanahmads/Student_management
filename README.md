
# Student Management System V10.0

A simple **Student Management System** developed using Python. This console-based application allows users to manage student information, including adding, deleting, modifying, and viewing student records.

## Features

The system provides the following functions:

1. **Add Student Information**
   - Enter a student's name.
   - Enter a student's gender.
   - Enter a student's phone number.
   - Save the information in the student records list.

2. **Delete Student Information**
   - Delete a student record by entering the student ID.

3. **Edit Student Information**
   - Modify an existing student's name.
   - Update the student's gender.
   - Update the student's phone number.

4. **View All Student Information**
   - Display all student records.
   - Show student ID, name, gender, and phone number.

5. **Exit the System**
   - Exit the program with a confirmation prompt.

## Technologies Used

- **Programming Language:** Python 3
- **Data Structure:** List and Dictionary
- **Input/Output:** Python `input()` and `print()` functions
- **Control Flow:** While loops and conditional statements
- **Functions:** User-defined functions

## Project Structure

```text
Student-Management-System/
│
├── student_management.py
└── README.md
```

## How to Run

### 1. Install Python

Make sure Python 3 is installed on your computer.

Check your Python version:

```bash
python --version
```

### 2. Clone the Repository

```bash
git clone https://github.com/your-username/Student-Management-System.git
```

### 3. Navigate to the Project Directory

```bash
cd Student-Management-System
```

### 4. Run the Program

```bash
python student_management.py
```

## Program Menu

When the program starts, the following menu will appear:

```text
==============================
Student Management System V10.0
1. Add Student Information
2. Delete Student Information
3. Edit Student Information
4. Query all student information
0. Exit the system
==============================
```

Enter the corresponding number to perform an operation.

## Example Usage

### Adding a Student

```text
Please enter the number corresponding to the function: 1

Please enter the new students name: John
Please enter the new students gender: Male
Please enter the new student phone number: 1234567890

Added successfully!
```

### Viewing Student Information

```text
Student information is as follows:
==============================
No.    Name    Gender    Phone Number
1      John    Male      1234567890
```

### Editing Student Information

Select option `3` and enter the student ID and updated information.

### Deleting Student Information

Select option `2` and enter the student ID you want to delete.

## Data Storage

Student information is stored in a Python list called `stu_info`.

Each student record is represented as a dictionary containing three fields:

```python
{
    'name': 'John',
    'sex': 'Male',
    'phone': '1234567890'
}
```

**Note:** This version stores student information in memory. All records will be lost when the program exits.

## Future Improvements

- Add input validation.
- Prevent duplicate student records.
- Add search functionality by student name or ID.
- Implement permanent data storage using JSON or a database.
- Improve error handling for invalid student IDs.
- Add a graphical user interface (GUI).

## Author

**Faizan Ahmad**

## License

This project is available for educational and learning purposes.
