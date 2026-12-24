# CMPE314 - Lab 2: Resource Allocation & Project Plan

**Group Members:**
- Zakaria El Milki (22321066)
- Omar Rodi (22311992)

---

## Part 1: Sample Gantt Chart with Staff

![Part 1 Gantt Chart](part1-gantt.png)

### Why We Assigned Staff This Way
We divided the tasks based on each person's role from the demo staff list so nobody is stuck doing two big tasks at the exact same time:

- **Alex Chen (PM):** Handled Requirements Gathering and Use Case Analysis at the start, then helped with UAT and Documentation.
- **Jamie Lee (Backend/Lead):** Took care of System Architecture, Database Design, and Backend Development since those are all connected. Also helped with API Integration and Bug Fixing.
- **Taylor Smith (Frontend):** Worked on UI/UX Prototyping and Frontend Development at the same time Jamie worked on the backend, then joined for API Integration and Bug Fixing.
- **Morgan Brown (QA):** Handled Testing (Unit + Integration) and User Acceptance Testing.
- **Casey Johnson (DevOps/Support):** Set up the dev environment early on, then handled Deployment Preparation, Final Deployment, and Documentation.

---

## Part 2: Term Project Plan & Gantt Chart

### Plan Overview
For our term project, we broke the work down into 5 main stages: requirements, design, coding (frontend and backend), testing, and documentation. After finishing the requirements and repo setup, we can work on the frontend and backend at the same time to save time.

### Team Roles
- **Zakaria El Milki:** Requirements, UI/UX wireframes, frontend development, UAT/bug fixing, and documentation.
- **Omar Rodi:** GitHub/environment setup, architecture & database design, backend API, unit/integration testing, deployment, and documentation.

### Assumptions
- Task durations are estimated in days assuming steady work from both of us.
- We finish requirements before starting the UI and database design.
- Documentation is written during the testing phase so it's ready before final deployment.

### Task List

| Task ID | Task Name | Duration (days) | Dependencies | Assigned To |
| :--- | :--- | :--- | :--- | :--- |
| P1 | Define User Stories & Requirements | 3 | - | Zakaria |
| P2 | Set Up GitHub Repo & Environment | 1 | - | Omar |
| P3 | Create UI/UX Wireframes | 4 | P1 | Zakaria |
| P4 | Design Architecture & Database | 3 | P1 | Omar |
| P5 | Backend API Development | 6 | P2, P4 | Omar |
| P6 | Frontend Development | 6 | P2, P3 | Zakaria |
| P7 | Frontend & Backend Integration | 3 | P5, P6 | Zakaria & Omar |
| P8 | Unit & Integration Testing | 4 | P7 | Omar |
| P9 | User Acceptance Testing & Bug Fixing | 3 | P8 | Zakaria |
| P10 | Technical Docs & Final Report | 4 | P8 | Zakaria & Omar |
| P11 | Final Deployment | 2 | P9, P10 | Omar |
| P12 | Project Completed (Milestone) | 0 | P11 | Both |

### Term Project Gantt Chart

![Part 2 Gantt Chart](part2-gantt.png)

---

## Lab 3 - Use Case Diagrams

In this lab, we identified the actors, use cases and
relationships for an Online Bookstore and our term
project, a Car Rental System.

### Part 1: Online Bookstore

<img width="1840" height="1520" alt="bookstore" src="https://github.com/user-attachments/assets/8ba2856a-4250-4460-9ea8-aec6f679ed76" />

### Part 2: Car Rental System

<img width="1840" height="1520" alt="car-rental" src="https://github.com/user-attachments/assets/12ac32f9-0ea2-4dab-aa52-9fb79d853815" />


### Actors and Use Case Descriptions

[View complete Lab 3 documentation](lab3.html)
