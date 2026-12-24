---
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
