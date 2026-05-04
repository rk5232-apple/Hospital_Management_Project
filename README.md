# Hospital Management System 

This project is an advanced console-based Hospital Management System implemented in C++17. It is designed as an academic/learning project to demonstrate modern C++ and Object-Oriented Programming concepts in a real-world domain.

## Key Features

- Patient management: register, update, search, admit, discharge, view admitted patients
- Doctor management: register doctors, view all doctors, search, filter by specialization, issue prescriptions
- Staff management: add and view non-medical staff
- Appointment management: book, view, cancel, and complete appointments
- Billing system: generate bills, view all bills, view bills by patient, mark bills as paid
- Reports & analytics: hospital summary, admitted patients, doctors by specialization, polymorphism demo

## C++ and OOP Concepts Used

- Abstraction, inheritance, polymorphism, and encapsulation via an abstract `Person` base class and derived classes like `Patient`, `Doctor`, and `Staff`
- Operator overloading (e.g., comparison operators for entities)
- Function templates and generic utilities
- File I/O (loading and saving data to text files for persistence between runs)
- Standard Template Library (STL): `vector`, `map`, `algorithm`, `string`
- Exception handling (`try`/`catch`) for robust error handling
- Menu-driven console UI with reusable utility functions

## Technical Details

- Language: C++17
- Build: Any modern C++ compiler (g++, clang++, MSVC)
- Input/Output: Text-based console UI
- Data Storage: Simple file-based persistence (no database required)

## How to Run

1. Compile the source file:
   ```bash
   g++ -std=c++17 -O2 main.cpp -o hospital
   ```
2. Run the executable:
   ```bash
   ./hospital
   ```

On Windows (MinGW or similar):
```bash
g++ -std=c++17 -O2 main.cpp -o hospital.exe
hospital.exe
```

## Educational Purpose

This project is ideal for demonstrating:

- Application development using OOP design concepts
- UML-based thinking (classes like `Person`, `Patient`, `Doctor`, `Appointment`, `Bill`, `Hospital`)
- Clean separation of responsibilities through menus and manager functions
- Practical use of STL containers and file handling in C++
