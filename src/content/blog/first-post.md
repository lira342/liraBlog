---
title: 'Sql'
description: 'Lorem ipsum dolor sit amet'
pubDate: 'Jul 08 2022'
heroImage: '../../assets/sql1.jpg'
---

🗃️ What Does SQL Do?
SQL lets you:

📄 Create databases and tables

✍️ Insert new data

🕵️ Query (search) for specific data

✏️ Update existing records

❌ Delete data

🔒 Control user access and database permissions


✍️ Example SQL Commands
sql
Copy
Edit
-- Create a table
CREATE TABLE customers (
  id INT,
  name VARCHAR(50),
  email VARCHAR(100)
);

-- Insert data
INSERT INTO customers (id, name, email)
VALUES (1, 'Alice', 'alice@example.com');

-- Query data
SELECT name, email FROM customers;

-- Update data
UPDATE customers SET name = 'Alicia' WHERE id = 1;

-- Delete data
DELETE FROM customers WHERE id = 1;



🧠 Where Is SQL Used?
SQL is used in almost every backend system that stores structured data, including:

Websites (like user logins and product catalogs)

Apps (messaging, scheduling, profiles)

Business software (sales, inventory, reports)

Popular relational databases that use SQL:

MySQL

PostgreSQL

SQLite

SQL Server

Oracle Database