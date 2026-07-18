<img width="959" height="566" alt="DB CAT 1" src="https://github.com/user-attachments/assets/7ab83b15-8bd5-44d6-9b88-3be9ad5765d4" />
<img width="959" height="566" alt="DB CAT 2" src="https://github.com/user-attachments/assets/9b262bf0-e9dc-40ea-af77-42d4080a3ac3" />
<img width="959" height="563" alt="DB CAT 3" src="https://github.com/user-attachments/assets/45c5d8bb-6d94-4be5-9dca-bf8a37fe0a4d" />
<img width="957" height="563" alt="FLTR ASG" src="https://github.com/user-attachments/assets/92bf76fc-0033-4415-8643-5991937f3ac5" />
<img width="959" height="571" alt="FLTR ASG 2" src="https://github.com/user-attachments/assets/5f387b59-cae0-45af-82df-29a527cc6092" />
# Lab 3: Flutter Environment Audit and MySQL Database Design

## Overview
This lab focused on verifying a complete development environment by configuring Flutter and MySQL, then demonstrating that both tools work correctly through practical tasks.

## Exercise A: Flutter Environment Audit and First Widget
- Ran `flutter doctor -v` to verify the Flutter installation and review detailed diagnostics.
- Identified additional information available in the verbose output that is not shown in the standard `flutter doctor` command.
- Created a new Flutter project named **lab3_flutter** in Visual Studio Code.
- Modified the default application text in `lib/main.dart` to display **"Hello from Felix Kimiri"**.
- Ran the application and verified that Hot Reload updated the app successfully.

## Exercise B: MySQL Database Design and Querying
- Connected to MySQL using the VS Code terminal.
- Created a database named **lab3_db**.
- Designed and created a **products** table with the required fields and constraints.
- Inserted five sample product records across multiple categories.
- Executed SQL queries to:
  - Display all products.
  - Retrieve products from a specific category using a `WHERE` clause.
  - Sort products by price in ascending order using `ORDER BY`.

## Files Included
- `lab3_flutter/` – Flutter project.
- `main.dart` – Modified Flutter application.
- `lab3_db.sql` – SQL script containing database creation, table creation, inserts, and queries.
- `README.md` – Assignment documentation.
- `screenshots/` – Evidence of Flutter output and MySQL query results.

## Key Concepts Learned
- Using `flutter doctor -v` to verify a Flutter development environment.
- Understanding the structure of a Flutter application and Hot Reload.
- Creating databases and tables in MySQL.
- Applying SQL constraints such as `NOT NULL` and `DEFAULT`.
- Writing basic SQL queries using `SELECT`, `WHERE`, and `ORDER BY`.
- Understanding why `DECIMAL(10,2)` is preferred over `FLOAT` for storing currency values due to its precision.

## Outcome
The development environment was successfully verified, a Flutter application was created and modified, and a MySQL database was designed, populated, and queried successfully.
