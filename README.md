# Online Judge Platform

## 1. Project Overview

**Online Judge Platform** is a C++-based competitive programming system developed as a **2nd-semester Object-Oriented Programming (OOP) project**. It allows users to register, log in, browse programming problems, participate in contests, submit solutions, and receive automated verdicts.

The project focuses on applying the four pillars of OOP — **Encapsulation, Abstraction, Inheritance, and Polymorphism** — along with custom data structures, a Virtual File System (VFS), GUI development, and automated code evaluation.

---

## 2. Key Features

* User registration, verification, and login
* User-specific storage through VFS
* Problem bank with multiple difficulty levels
* Different contest types and randomized problem selection
* Countdown-based contests
* Online coding and code submission
* Automated test-case evaluation and verdict generation
* Scoring based on correctness, attempts, and time
* Save and resume functionality
* Contest history and saved solutions
* Dashboard, timer, problem browser, and result screens
* Account deletion and data removal

---

## 3. Technologies & Concepts Used

* **C++**
* **Object-Oriented Programming**
* **Custom Data Structures**
* **Virtual File System (VFS)**
* **GUI Development**
* **Dynamic Memory Management**

The project implements the four OOP pillars and uses custom structures instead of STL containers. Character-array based string handling was also used instead of `std::string`.

---

## 4. How It Works

Users first register and verify their accounts before logging in. After login, they can browse problems or participate in contests with different difficulty profiles.

During a contest, users solve problems through the coding environment and submit their solutions. The submitted code is compiled and tested against predefined test cases, and the system generates a verdict based on the results.

Users can save unfinished solutions and resume them later. At the end of a contest, scores are calculated using **correctness, attempts, and time efficiency**, and users can choose whether to keep or discard their contest code.

---

## 5. Development Process

The project was developed in stages:

1. Designed the system architecture and class relationships.
2. Implemented registration, verification, and login.
3. Integrated the VFS for persistent storage.
4. Developed the problem bank and contest system.
5. Implemented inheritance and polymorphism for contest types.
6. Added code submission, evaluation, scoring, and save/resume functionality.
7. Developed the GUI and navigation.
8. Tested functionality, memory management, and data persistence.

The system was organized into separate UI, business logic, domain, and persistence layers.

---

## 6. What I Learned

This project strengthened my understanding of:

* C++ and OOP
* Custom data structures
* Dynamic memory management
* System architecture
* GUI development
* Data persistence
* Code evaluation
* Debugging and testing

It also provided practical exposure to **user management, controlled access, data handling, and code execution** from a Cyber Security perspective.

---

## 7. Requirements

* C++ compiler
* Required GUI libraries and dependencies
* Project source and header files
* Required project resources
* Custom VFS components

The project was developed under constraints such as **no STL containers, no `std::string`, no external databases, and no kernel-level sandboxing**.

---

## 8. How to Run

1. Clone or download the project.
2. Install and configure the required C++ compiler and GUI dependencies.
3. Open the project in a compatible development environment.
4. Compile the source files using the given C++ compilation command : " g++ *.cpp -o judge -lsfml-graphics -lsfml-window -lsfml-system "
5. Run the generated executable.
6. Register, log in, and access the problem bank or contests.
7. Submit solutions and view the generated verdicts and results.

---

## 9. Project Structure

```text id="g8r4q2"
Online-Judge/
├── Source Files (.cpp)
├── Header Files (.h)
├── VFS Components
├── Custom Data Structures
├── User Management
├── Problem Bank
├── Contest System
├── Evaluation Engine
├── UI Components
└── UML Design
```

The project follows a modular architecture separating the UI, business logic, domain objects, and persistence layer.

---

## 10. Security & Technical Considerations

The platform includes user authentication, identity verification, session management, controlled access, and user-specific data storage.

The code evaluation system does **not use kernel-level sandboxing**, as specified by the project requirements. Submitted code is compiled and executed using a standard approach, with input/output redirected for test-case comparison. The project also emphasizes proper memory management and cleanup.

---

## 11. Future Improvements

Possible future improvements include:

* Secure code-execution sandboxing
* Stronger authentication
* Leaderboards and rankings
* Improved scoring and analytics
* Larger problem bank
* Enhanced code editor
* Better UI/UX
* Additional security features

---

## 12. Project Purpose

The main purpose of this project was to apply **OOP concepts to a complete real-world-style application** rather than isolated programming exercises.

It provided practical experience in **C++, OOP, custom data structures, memory management, GUI development, persistence, system architecture, and automated code evaluation**.

As a Cyber Security student, this project also helped connect programming and software-design concepts with areas such as **authentication, data management, access control, and secure system design**.

## 13. Demo video:
https://github.com/user-attachments/assets/c5a1386e-98e1-4870-a72f-2996a90f8fdc
