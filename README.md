Library Management System

A simple console-based Library Management System written in C++. This project demonstrates the use of object-oriented programming, classes, vectors, and basic CRUD operations.

Features
Add new books
Display all books
Search for a book by ID
Issue a book
Return a book
Menu-driven interface
Technologies Used
C++
Standard Template Library (STL)
Object-Oriented Programming (OOP)
Project Structure
LibraryManagementSystem/
│
├── main.cpp
└── README.md
How It Works

Each book contains:

Book ID
Title
Author
Issue status

The system stores books in a vector and allows users to manage them through a simple menu.

Menu Options
1. Add Book
2. Display Books
3. Search Book
4. Issue Book
5. Return Book
6. Exit
Compilation

Using g++:

g++ main.cpp -o library
Run
./library

On Windows:

library.exe
Sample Output
===== Library Management System =====
1. Add Book
2. Display Books
3. Search Book
4. Issue Book
5. Return Book
6. Exit

Enter choice: 1

Enter Book ID: 101
Enter Title: Clean Code
Enter Author: Robert C. Martin

Book added successfully.
Concepts Demonstrated
Classes and Objects
Constructors
Encapsulation
Vectors
Loops
Conditional Statements
Functions
User Input and Output
Future Enhancements
File handling for persistent storage
User authentication
Student/member management
Book categories
Due date tracking
Fine calculation system
Data validation
Admin dashboard
Learning Outcomes

By building this project, you can gain practical experience with:

Object-oriented design in C++
Managing collections using STL vectors
Building menu-driven applications
Implementing real-world CRUD operations
