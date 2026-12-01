<div align="center">

# 🏨 Hotel Management System

### A relational database engine for reservations, rooms, staff & revenue — built on MySQL

![MySQL](https://img.shields.io/badge/MySQL-8.0%2B-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![SQL](https://img.shields.io/badge/Language-SQL-F29111?style=for-the-badge)
![Tables](https://img.shields.io/badge/Tables-6-2ea44f?style=for-the-badge)
![Normalization](https://img.shields.io/badge/Normal%20Form-3NF-8250df?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=for-the-badge)

**Module:** UB004CS · **Assignment:** 005

[Overview](#-overview) · [ER Diagram](#-entity-relationship-diagram) · [Data Dictionary](#-data-dictionary) · [Quick Start](#-quick-start) · [Queries](#-query-showcase) · [Reports](#-business-intelligence-reports)

</div>

---

## 📖 Overview

The **Hotel Management System** is a fully normalized MySQL database that models the day-to-day operations of a hotel: guest records, room inventory and pricing tiers, front-desk bookings, staff management and payment settlement.

The schema enforces business rules **at the database level** (not in application code) using `PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `NOT NULL`, `DEFAULT` and `CHECK` constraints, so invalid data, such as a check-out date before check-in or a negative price, is rejected before it is ever stored.

### ✨ Highlights

| | Feature | Detail |
|---|---|---|
| 🧱 | **6 normalized tables** | Guest, Room_Type, Room, Staff, Booking, Payment (3NF) |
| 🛡️ | **14 integrity constraints** | 6 named `CHECK` rules · 5 foreign keys · 3 `UNIQUE` keys |
| 🌱 | **Realistic seed data** | 10 guests · 10 rooms · 10 staff · 15 bookings · 15 payments |
| 📊 | **3 management reports** | Room performance, financial ledger, receptionist performance |
| 🔍 | **Full SQL toolkit demonstrated** | Filtering, sorting, pattern matching, 3 join types, aggregation |

---

## 🗺️ Entity-Relationship Diagram

```mermaid
erDiagram
    GUEST      ||--o{ BOOKING   : "makes"
    STAFF      ||--o{ BOOKING   : "processes"
    ROOM       ||--o{ BOOKING   : "is reserved in"
    ROOM_TYPE  ||--|{ ROOM      : "categorizes"
    BOOKING    ||--o| PAYMENT   : "is settled by"

    GUEST {
        INT Guest_ID PK
        VARCHAR First_Name
        VARCHAR Last_Name
        VARCHAR Email UK
        VARCHAR Phone
        VARCHAR Address
    }
    ROOM_TYPE {
        INT Type_ID PK
        VARCHAR Type_Name
        DECIMAL Price_Per_Night
    }
    ROOM {
        INT Room_ID PK
        VARCHAR Room_Number UK
        INT Type_ID FK
        VARCHAR Status
    }
    STAFF {
        INT Staff_ID PK
        VARCHAR Staff_Name
        VARCHAR Role
        DECIMAL Salary
    }
    BOOKING {
        INT Booking_ID PK
        INT Guest_ID FK
        INT Room_ID FK
        INT Staff_ID FK
        DATE Check_In_Date
        DATE Check_Out_Date
        DECIMAL Total_Amount
    }
    PAYMENT {
        INT Payment_ID PK
        INT Booking_ID FK, UK
        DATE Payment_Date
        VARCHAR Payment_Method
        DECIMAL Amount_Paid
    }
```

**Relationship summary**

- A **Guest** can make many **Bookings**; each booking belongs to one guest.
- A **Room_Type** groups many **Rooms**; every room has exactly one type.
- A **Room** can appear in many **Bookings** over time.
- A **Staff** member (receptionist) processes many **Bookings**.
- Each **Booking** has **at most one Payment** (enforced with a `UNIQUE` foreign key).

---

## 📚 Data Dictionary

### `Guest`
| Column | Type | Constraints | Description |
|---|---|---|---|
| `Guest_ID` | `INT` | PK | Unique guest identifier |
| `First_Name` | `VARCHAR(50)` | NOT NULL | Guest first name |
| `Last_Name` | `VARCHAR(50)` | NOT NULL | Guest last name |
| `Email` | `VARCHAR(100)` | UNIQUE | Contact email, no duplicate accounts |
| `Phone` | `VARCHAR(20)` | | Contact number |
| `Address` | `VARCHAR(255)` | | Residential address |

### `Room_Type`
| Column | Type | Constraints | Description |
|---|---|---|---|
| `Type_ID` | `INT` | PK | Unique category identifier |
| `Type_Name` | `VARCHAR(50)` | NOT NULL | e.g. *Deluxe Suite* |
| `Price_Per_Night` | `DECIMAL(10,2)` | NOT NULL, `CHK_Price` (> 0) | Nightly rate |

### `Room`
| Column | Type | Constraints | Description |
|---|---|---|---|
| `Room_ID` | `INT` | PK | Unique room identifier |
| `Room_Number` | `VARCHAR(10)` | UNIQUE | Door number, e.g. `301` |
| `Type_ID` | `INT` | FK → `Room_Type`, NOT NULL | Room category |
| `Status` | `VARCHAR(20)` | DEFAULT `'Available'`, `CHK_Status` | `Available` · `Occupied` · `Maintenance` |

### `Staff`
| Column | Type | Constraints | Description |
|---|---|---|---|
| `Staff_ID` | `INT` | PK | Unique employee identifier |
| `Staff_Name` | `VARCHAR(100)` | NOT NULL | Full name |
| `Role` | `VARCHAR(50)` | NOT NULL | Job title |
| `Salary` | `DECIMAL(10,2)` | `CHK_Salary` (>= 0) | Monthly salary |

### `Booking`
| Column | Type | Constraints | Description |
|---|---|---|---|
| `Booking_ID` | `INT` | PK | Unique reservation reference |
| `Guest_ID` | `INT` | FK → `Guest`, NOT NULL | Who booked |
| `Room_ID` | `INT` | FK → `Room`, NOT NULL | Which room |
| `Staff_ID` | `INT` | FK → `Staff`, NOT NULL | Who processed it |
| `Check_In_Date` | `DATE` | NOT NULL | Arrival date |
| `Check_Out_Date` | `DATE` | NOT NULL, `CHK_Booking_Dates` (> check-in) | Departure date |
| `Total_Amount` | `DECIMAL(10,2)` | NOT NULL, `CHK_Total_Amount` (>= 0) | Invoice total |

### `Payment`
| Column | Type | Constraints | Description |
|---|---|---|---|
| `Payment_ID` | `INT` | PK | Unique payment identifier |
| `Booking_ID` | `INT` | FK → `Booking`, UNIQUE | One payment per booking |
| `Payment_Date` | `DATE` | NOT NULL | Settlement date |
| `Payment_Method` | `VARCHAR(50)` | NOT NULL | Cash · Credit Card · Debit Card · Digital Wallet |
| `Amount_Paid` | `DECIMAL(10,2)` | NOT NULL, `CHK_Amount_Paid` (>= 0) | Amount received |

---

## 🛡️ Built-in Business Rules

| Rule | Enforced by |
|---|---|
| A room rate must be positive | `CHK_Price` |
| Salaries and payments can never be negative | `CHK_Salary`, `CHK_Amount_Paid`, `CHK_Total_Amount` |
| Check-out must be after check-in | `CHK_Booking_Dates` |
| A room can only be `Available`, `Occupied` or `Maintenance` | `CHK_Status` |
| Two guests cannot share an email | `UNIQUE (Email)` |
| Two rooms cannot share a door number | `UNIQUE (Room_Number)` |
| A booking cannot be paid twice | `UNIQUE (Booking_ID)` on `Payment` |
| No orphan bookings or payments | Foreign keys on every relationship |

---

## 🚀 Quick Start

### Prerequisites
- **MySQL 8.0.16+**: required for `CHECK` constraints to be actively enforced (earlier versions parse but ignore them)
- MySQL Workbench, DBeaver, or the `mysql` command-line client

### Option A: Command line
```bash
git clone https://github.com/Rishas2006/UB004CS_Assignment005.git
cd UB004CS_Assignment005

mysql -u root -p < "Hotel Management System.sql"
```

### Option B: MySQL Workbench
1. Open **MySQL Workbench** and connect to your server.
2. Go to **File → Open SQL Script…** and select `Hotel Management System.sql`.
3. Click the ⚡ **Execute** button.
4. Refresh the **Schemas** panel to see the `HotelManagement` database.

### Verify the installation
```sql
USE HotelManagement;
SHOW TABLES;
SELECT COUNT(*) AS bookings FROM Booking;   -- expected: 15
```

> 💡 **Re-running the script?** Drop the database first: `DROP DATABASE IF EXISTS HotelManagement;`

---

## 🔍 Query Showcase

The script demonstrates the core SQL skill set, each one on real hotel data.

| Concept | Purpose | Example |
|---|---|---|
| `SELECT` (columns) | Project specific fields | Staff name, role and salary |
| `WHERE` | Filter rows | All credit-card payments |
| `ORDER BY` | Multi-column sort | Guests by last name, then first name |
| `LIKE` | Pattern matching | Guests with an `@email.com` address |
| `INNER JOIN` | Combine matching rows | Booking + Guest + Room details |
| `LEFT JOIN` | Keep all left rows | Every room, with or without bookings |
| `RIGHT JOIN` | Keep all right rows | Every payment, with its booking |
| `GROUP BY` + `SUM` | Aggregate | Salary budget per role |
| `COUNT` | Tally | Bookings per room category |

**Example: three-table join**
```sql
SELECT B.Booking_ID, G.First_Name, G.Last_Name,
       R.Room_Number, B.Check_In_Date, B.Check_Out_Date
FROM Booking B
INNER JOIN Guest G ON B.Guest_ID = G.Guest_ID
INNER JOIN Room  R ON B.Room_ID  = R.Room_ID;
```

---

## 📊 Business Intelligence Reports

Three management-level reports turn raw tables into decisions.

### Report 1: Room Occupancy & Popularity Summary
*Which room categories earn the most?*

| Room Category | Total Bookings | Gross Revenue | Avg. Booking Value |
|---|---:|---:|---:|
| Standard Double | 5 | 1,190.00 | 238.00 |
| Standard Single | 4 | 450.00 | 112.50 |
| Presidential Suite | 3 | 2,700.00 | 900.00 |
| Deluxe Suite | 3 | 1,650.00 | 550.00 |

> 📌 **Insight:** Standard Double is the most-booked category, but the Presidential Suite earns the most revenue, delivering **45%** of total revenue from only 3 bookings.

### Report 2: Guest Financial Settlements Ledger
*Which bookings have an outstanding balance?*

Compares each invoice (`Total_Amount`) against what was received (`Amount_Paid`) and lists only bookings with a difference.

> ✅ **Result with the sample data:** returns **no rows**. All 15 bookings are settled in full (total invoiced: **5,990.00**).

### Report 3: Front Desk Receptionist Performance
*Who is driving bookings?*

| Employee | Reservations Processed | Total Sales Volume |
|---|---:|---:|
| Bob White | 7 | 3,040.00 |
| Alice Green | 8 | 2,950.00 |

> 📌 **Insight:** Alice processes more reservations, but Bob generates higher total sales value.

---

## 💳 Payment Mix (Sample Data)

| Method | Transactions | Amount |
|---|---:|---:|
| Credit Card | 7 | 3,250.00 |
| Debit Card | 2 | 1,050.00 |
| Digital Wallet | 2 | 940.00 |
| Cash | 4 | 750.00 |

---

## 📁 Repository Structure

```
UB004CS_Assignment005/
├── Hotel Management System.sql   # Schema + seed data + queries + reports
└── README.md                     # Project documentation
```

The SQL script is organized in this order:

1. **Database creation:** `HotelManagement`
2. **DDL:** table definitions with constraints
3. **DML:** sample data inserts (parents before children, to satisfy foreign keys)
4. **Queries:** filtering, joins and aggregation
5. **Reports:** the three management reports

---

## 🔮 Future Enhancements

- [ ] `AUTO_INCREMENT` surrogate keys
- [ ] Indexes on foreign keys and date columns for faster reporting
- [ ] Stored procedure to create a booking and calculate `Total_Amount` automatically
- [ ] Trigger to flip `Room.Status` on check-in / check-out
- [ ] Overlap protection to prevent double-booking the same room
- [ ] Reusable `VIEW`s for the three reports
- [ ] Role-based access (`GRANT`) for receptionists vs. managers
- [ ] Additional entities: services, housekeeping tasks, reviews

---

## 🧰 Tech Stack

| Layer | Technology |
|---|---|
| Database | MySQL 8.0+ |
| Language | SQL (DDL, DML, DQL) |
| Modelling | Mermaid ER diagram |
| Version control | Git & GitHub |

---

## 👤 Author

|**RISVIKA MOHANARAJ**|
**Rishas2006**
GitHub: [@Rishas2006](https://github.com/Rishas2006)

---

<div align="center">

⭐ *If you found this project useful, consider giving it a star.* ⭐

</div>
