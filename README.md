
# 🎉 Smart Event Management System


## 📌 About The Project

**Smart Event Management System** is a database project developed using **MySQL**. It is designed to store and manage information related to event planning and ticket management.

The database helps organize event details, venue capacity, organizer and attendee information, ticket bookings, and payment records. It also demonstrates a range of SQL concepts for retrieving and analyzing data.

## ✨ Key Features

- 🏛️ **Venue Management** — Store venue names, locations, and capacities.
- 👨‍💼 **Organizer Management** — Maintain organizer contact information.
- 👥 **Attendee Management** — Store attendee details.
- 🎤 **Event Management** — Manage event dates, venues, organizers, ticket prices, and seat availability.
- 🎟️ **Ticket Booking** — Track ticket bookings, booking dates, and ticket statuses.
- 💳 **Payment Tracking** — Maintain payment amounts, dates, and statuses.
- 📊 **Event Analytics** — Analyze revenue, bookings, attendance, and ticket demand.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| 🐬 MySQL | Relational database management |
| 💻 SQL | Database creation, manipulation, and querying |
| 🧩 MySQL Workbench / MySQL CLI | Suggested tools for executing the SQL script |

## 🗄️ Database Structure

The database name is `smart_event_management`.

It contains **6 main tables**:

| Table | Description |
|---|---|
| `Venues` | Venue names, locations, and capacities |
| `Organizers` | Organizer names and contact details |
| `Attendees` | Attendee names and contact details |
| `Events` | Event details, dates, prices, seats, and related venue and organizer IDs |
| `Tickets` | Ticket bookings, attendees, booking dates, and statuses |
| `Payments` | Ticket payment amounts, statuses, and dates |

### 🔗 Table Relationships

- Each event is linked to a venue using `venue_id`.
- Each event is linked to an organizer using `organizer_id`.
- Each ticket is linked to an event using `event_id`.
- Each ticket is linked to an attendee using `attendee_id`.
- Each payment is linked to a ticket using `ticket_id`.
- A unique constraint on `(event_id, attendee_id)` prevents duplicate ticket records for the same attendee and event.

## 📚 SQL Concepts Covered

This project demonstrates practical use of the following SQL concepts:

| Category | Concepts |
|---|---|
| 🏗️ DDL | `CREATE DATABASE`, `CREATE TABLE` |
| 📝 DML | `INSERT`, `UPDATE`, `DELETE` |
| 🔍 Filtering | `WHERE`, `LIKE`, `IS NULL`, `NOT` |
| 🔗 Joins | `INNER JOIN`, `LEFT JOIN`, `RIGHT JOIN`, `UNION` |
| 📊 Aggregate Functions | `COUNT()`, `SUM()`, `AVG()`, `MAX()`, `MIN()` |
| 🧮 Grouping & Sorting | `GROUP BY`, `HAVING`, `ORDER BY`, `LIMIT` |
| 🧠 Subqueries | Nested queries and derived tables |
| 📆 Date Functions | `CURDATE()`, `NOW()`, `MONTH()`, `DATEDIFF()`, `DATE_FORMAT()` |
| 🔤 String Functions | `UPPER()`, `TRIM()`, `COALESCE()` |
| 🪟 Window Functions | `RANK()`, `COUNT() OVER()`, `PARTITION BY` |
| ⚙️ Conditional Logic | `CASE` expressions |

## 🚀 Getting Started

### ✅ Prerequisites

Before running this project, make sure you have:

- MySQL Server installed.
- MySQL Workbench or access to the MySQL command-line client.
- The SQL script for this project.

### ⚙️ Installation & Execution

1. Clone or download this repository.
2. Open the SQL script in MySQL Workbench or your preferred MySQL client.
3. Execute the database and table creation statements.
4. Execute the `INSERT` statements to add the sample records.
5. Run the `SELECT` queries to explore the database.
6. Try the `UPDATE` and `DELETE` statements to practice modifying records.

### 🗃️ Database Creation

```sql
CREATE DATABASE smart_event_management;
USE smart_event_management;
```

## 💡 Example Use Cases

You can use the project queries to:

- 📍 Find venues located in Jamnagar.
- 🎵 Retrieve events with names matching a search term.
- 💰 Calculate total revenue from successful payments.
- 🏆 Find the event with the highest attendee count.
- 📅 Find upcoming events and calculate days remaining.
- 🎟️ Identify events with available seats.
- 👥 Find attendees who booked tickets for multiple events.
- 📈 Rank events according to successful payment revenue.
- 💳 Check ticket payment statuses.
- 🔎 Find events that do not have ticket bookings.

## 📁 Project Structure

```text

│
├── README.md
└── smart_event_management.sql
|---output.txt
```

> 📝 **Note:** `smart_event_management.sql` is a suggested SQL filename. Replace it with the actual filename used in your repository.

## ⚠️ Important Notes

- The SQL script contains sample `INSERT`, `UPDATE`, and `DELETE` statements.
- Run the `DELETE` examples carefully because they permanently remove the selected sample records.
- The script's analytical queries use `CURDATE()` and `NOW()`, so date-dependent results will vary according to the execution date.
- The sample data is intended for learning and demonstration.

## 🎯 Project Objective

The objective of this project is to demonstrate how a relational database can support event management workflows, including venue allocation, organizer and attendee records, ticket booking, payment tracking, and reporting.

## 👨‍💻 Author

**INDRAJIT SINH**



