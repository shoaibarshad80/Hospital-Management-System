# Hospital Management System (C++)

![Language](https://img.shields.io/badge/C++-00599C?logo=cplusplus&logoColor=white) ![Platform](https://img.shields.io/badge/platform-Desktop-24292F?logo=project&logoColor=white) ![Stars](https://img.shields.io/github/stars/shoaibarshad80/Hospital-Management-System?style=social) ![Last%20Commit](https://img.shields.io/github/last-commit/shoaibarshad80/Hospital-Management-System/main?label=last%20commit)

A **menu-driven console-based Hospital Management System** developed in **C++**, implementing **Object-Oriented Programming (OOP)** and **core Data Structures** to simulate real hospital operations.

This project is designed for **academic learning** and demonstrates efficient data handling, role-based access, and patient workflow management.

## Project Overview

The system supports **three user roles**:

- **Admin**
- **Doctor**
- **Patient**

Each role has specific permissions to ensure proper management of hospital data such as patients, doctors, appointments, emergencies, and billing.

## Key Features

### Authentication System
- Role-based login (Admin / Doctor / Patient)
- Password-protected access
- Maximum login attempt control

### Patient Management
- Patient registration & login
- View and update patient details
- Billing and payment management

### Medical History Management
- Linked List-based medical records
- Add and view patient treatment history
- Date-wise medical notes

### Efficient Data Handling (Data Structures)
- **AVL Tree** - patient storage and fast searching
- **Queue** - appointment scheduling (FIFO)
- **Priority Queue** - emergency handling (severity-based)
- **Hash Map / Map** - doctor-patient assignment and scheduling
- **Linked List** - medical history records

### Appointment Scheduling
- Schedule patient appointments
- Doctor-wise timetable display

### Emergency Management
- Severity-based emergency queue
- High-priority patients handled first

### Doctor Management
- Add doctors with specialization
- Assign patients to doctors
- View doctor schedules

## Technologies & Concepts Used

- **Language:** C++
- **Programming Paradigm:** Object-Oriented Programming (OOP)
- **Data Structures:** AVL Trees, Queues, Priority Queues, Linked Lists, Hash Maps
- **Application Type:** Console-based system

## Project Structure

```
Hospital-Management-System/
|-- src/
|   `-- Hospital Managment System.cpp
|-- README.md
`-- .gitignore
```

## How to Compile & Run

```bash
git clone https://github.com/shoaibarshad80/Hospital-Management-System.git
cd Hospital-Management-System
g++ "src/Hospital Managment System.cpp" -o hospital
./hospital
```

## Default Login Credentials

| Role    | Password     |
|---------|--------------|
| Admin   | `admin123`   |
| Doctor  | `doctor123`  |
| Patient | `patient123` |

## Learning Outcomes

Practical use of data structures (AVL trees, queues, priority queues, hash maps, linked lists) in a realistic role-based application, and applying OOP design to model hospital workflows.

---

⭐ **Found this project useful? Give it a star — it really helps!**

Connect: [GitHub](https://github.com/shoaibarshad80) · [Portfolio](https://shoaibarshad-seven.vercel.app) · [LinkedIn](https://linkedin.com/in/shoaib-arshad-24200339b)
