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

<img width="1840" height="1520" alt="bookstore" src="https://github.com/user-attachments/assets/cf3ff4b3-b888-4554-b778-9dd97b7959c9" />

### Part 2: Car Rental System

<img width="1840" height="1520" alt="car-rental" src="https://github.com/user-attachments/assets/a36c1f2b-7d9f-40fb-a4eb-f52c5b9eb8cb" />


### Actors and Use Case Descriptions

[lab3.md](https://github.com/user-attachments/files/36806984/lab3.md)---
title: CMPE314 Use Case Diagrams
---
# CMPE314 · Use Case Diagrams

**Group Members:**
- Zakaria El Milki (22321066)
- Omar Rodi (22311992)

## Part 1 — Online Bookstore

![Online Bookstore use case diagram](bookstore.png)

[Editable draw.io diagram](bookstore.drawio)

### Actors

| Actor | Role |
|---|---|
| Customer | Browses the catalogue and checks book details without an account. |
| Registered Customer | Inherits the Customer role and can sign in, add books to a cart and order them. |
| Administrator | Maintains the catalogue and tracks orders. |
| Payment Gateway | Approves or declines payment requests. |
| Email System | Delivers order confirmations and status notifications. |

### Use cases

| Use case | Description |
|---|---|
| Browse / Search Books | Customers browse the catalogue or search by title, author or genre. |
| View Book Details | Customers check a book's price, description and reviews. |
| Add to Cart | Registered customers select books for purchase. |
| Log In | A registered customer signs in. This extends Place Order when the session has expired. |
| Place Order | The customer submits the cart for checkout. This includes entering checkout details and processing payment. |
| Enter Checkout Details | The customer supplies shipping and payment information. |
| Process Payment | The bookstore sends a payment request to the gateway and receives its decision. |
| Email Confirmation | This extends Place Order only when payment succeeds. The email system sends the customer a confirmation. |
| Manage Inventory | The administrator adds books, updates prices and stock quantities, and removes out-of-print titles. |
| View Order Status | The administrator checks the current state of an order. |
| Update Order Status | The administrator marks an order as shipped or delivered. Each change includes notifying the customer. |
| Notify Status Change | The system emails the customer the updated order status. |

## Part 2 — Car Rental System

Customers can compare cars, reserve a vehicle online and cancel a future booking. Rental staff manage the fleet and record pickups and returns. We assume customers pay online when booking and receive updates by email.

![Car Rental System use case diagram](car-rental.png)

[Editable draw.io diagram](car-rental.drawio)

### Actors

| Actor | Role |
|---|---|
| Customer | Searches by rental dates and compares vehicles. |
| Registered Customer | Inherits the Customer role and can sign in, reserve a car or cancel a reservation. |
| Rental Staff | Maintain the fleet, review bookings and record vehicle pickups and returns. |
| Payment Gateway | Processes rental payments and reports the result. |
| Email System | Delivers booking confirmations and rental updates. |

### Use cases

| Use case | Description |
|---|---|
| Search Available Cars | The customer enters pickup and return dates to find available cars. |
| View Car Details | The customer checks the daily price, seats and transmission. |
| Cancel Reservation | A registered customer can cancel a future booking before pickup. |
| Log In | A registered customer signs in. Login extends Reserve Car if the session has expired. |
| Reserve Car | The customer selects a car and rental period. The system collects driver details and requests payment. |
| Enter Driver Details | The customer provides contact and driving licence details. |
| Process Payment | The gateway approves or declines the rental payment. A declined payment leaves the car unbooked. |
| Email Confirmation | After successful payment, the system emails the booking reference, dates and total cost. |
| Manage Fleet | Staff add vehicles, update rates and mark cars unavailable for maintenance. |
| View Reservations | Staff look up a reservation to check the driver, vehicle and rental dates. |
| Update Rental Status | Staff record pickup or return. Each status change triggers a notification. |
| Notify Status Change | The system emails the customer when staff change the rental status. |


