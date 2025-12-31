# ✈️ Airline Reservation & Management System (C++)

A **console-based Airline Reservation and Management System** developed in **C++** using **Object-Oriented Programming (OOP)** and **Data Structures (DSA)** concepts.

This project simulates real-world airline booking operations for educational purposes and follows strict constraints such as **no STL containers**.

---

## 📌 Project Type
🖥 **Console-Based Application**

---

## 🎯 Features

### 👤 Passenger (User)
- Register & Login
- Search available flights
- View aircraft seat layout
- Book seats
- Cancel bookings
- Automatic waitlist handling

### 🛠 Admin
- Secure admin login
- Add new flights
- Cancel flights
- View all passengers
- View flight details
- Undo last admin action (using Stack)

---

## 🧠 Concepts Used

### 🧱 Object-Oriented Programming
- Classes & Objects
- Encapsulation
- Abstraction
- Modular design

### 📊 Data Structures (Manually Implemented)
| Data Structure | Purpose |
|----------------|--------|
| Binary Search Tree (BST) | Passenger storage & login |
| Linked List | Flight management |
| Queue | Waitlist handling (FIFO) |
| Stack | Undo admin actions |
| 2D Array | Aircraft seat layout |

🚫 **No STL containers** (`vector`, `map`, `stack`, `queue`) were used.

---

## 🧩 System Architecture (Overview)

- Passengers stored in a **BST**
- Flights stored in a **Linked List**
- Seats managed using **2D array (rows × columns)**
- Waitlist implemented as **Queue**
- Admin undo functionality implemented using **Stack**

---

## 🛫 Seat Management

- Aircraft has **10 rows × 6 seats (A–F)**
- `[ ]` → Available seat  
- `[X]` → Booked seat
- If flight is full → passenger added to waitlist
- On cancellation → seat auto-assigned to waitlist passenger

---

## 📚 Libraries Used

```cpp
#include <iostream>   // Input/Output
#include <string>     // String handling
#include <iomanip>    // Output formatting
#include <ctime>      // Booking ID generation
#include <cstdlib>    // exit()
#include <limits>     // Input buffer handling
```

---

## 📸 Demo Screenshots

### 1️⃣ Main Menu & User Login
Shows the initial menu, user authentication, and role selection.

![Main Menu & User Login](demo-1.png)

### 2️⃣ Passenger Side – Flight Search & Seat Booking
Demonstrates flight listing, seat layout (2D matrix), and booking process.

![Passenger Side](demo-2.png)

### 3️⃣ Admin Side – Flight Management & Undo Operation
Shows admin functionalities such as adding/canceling flights and undoing actions using stack.

![Admin Side](demo-3.png)

---
