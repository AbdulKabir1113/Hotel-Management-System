# 🏨 Hotel Reservation System (JDBC Project)

A console-based **Hotel Reservation System** developed using **Core Java, JDBC, and MySQL**.
This project allows users to perform hotel reservation operations through a menu-driven interface while interacting directly with a MySQL database.

---

## 🚀 Features

* Reserve a Room
* View Reservations
* Update Reservation Details
* Delete Reservations
* Database Connectivity using JDBC
* CRUD Operations
* Exception Handling
* Menu-Driven Console Application

---

## 🛠 Technologies Used

* Core Java
* JDBC
* MySQL
* Object-Oriented Programming (OOP)

---

## 📂 Project Structure

HotelReservationSystem.java

Functions Included:

* reservation()
* viewReservations()
* updateReservation()
* deleteReservation()
* reservationExists()

---

## 🗄 Database Schema

Database: `hotel_db`

Table: `reservations`

```sql
CREATE TABLE reservations (
reservtion_id INT AUTO_INCREMENT PRIMARY KEY,
guest_name VARCHAR(255) NOT NULL,
room_no INT NOT NULL,
contact_no VARCHAR(10) NOT NULL,
reservation_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## ⚙ Setup Instructions

### 1. Clone Repository

```bash
git clone YOUR_GITHUB_LINK
```

### 2. Open Project in Eclipse / IntelliJ

Import as Java Project.

### 3. Create Database

```sql
CREATE DATABASE hotel_db;
USE hotel_db;
```

Execute the table creation query.

### 4. Configure Database Credentials

Update:

```java
private static final String url =
"jdbc:mysql://localhost:3306/hotel_db";

private static final String username =
"root";

private static final String password =
"root";
```

### 5. Run Application

Run `HotelReservationSystem.java`

---

## ▶ Example Menu

```text
HOTEL MANAGEMENT SYSTEM

1. Reserve a room
2. View Reservation
3. Update Reservation
4. Delete Reservation
0. Exit
```

---

## 📚 Concepts Implemented

* JDBC Architecture
* PreparedStatement
* ResultSet
* CRUD Operations
* MySQL Connectivity
* Exception Handling
* OOP Concepts

---

## 🎯 Learning Outcome

This project helped me understand:

* Connecting Java with MySQL
* Performing CRUD operations
* Using PreparedStatement
* Writing menu-driven applications
* Backend development fundamentals

---


If you like this project, feel free to ⭐ the repository.
