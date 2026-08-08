## SQL Commands
SQL is a declarative language, you tell the database what you want. So an SQL command is simply an instruction you write to make the database do something (create objects, insert data, fetch data, control access, manage transactions).

![[Pasted image 20260730113828.png]]

| Category | Full Form                    | What it does              | Common Commands                       | Real meaning                       |
| -------- | ---------------------------- | ------------------------- | ------------------------------------- | ---------------------------------- |
| DDL      | Data Definition Language     | Creates/changes structure | CREATE, ALTER, DROP, TRUNCATE, RENAME | Build/modify the database & tables |
| DML      | Data Manipulation Language   | Changes actual data       | INSERT, UPDATE, DELETE, MODIFY        | Add/edit/remove rows               |
| DQL      | Data Query Language          | Reads data                | SELECT                                | Fetch rows/columns                 |
| DCL      | Data Control Language        | Permissions/security      | GRANT, REVOKE                         | Who can do what?                   |
| TCL      | Transaction Control Language | Commit/undo operations    | COMMIT, ROLLBACK, SAVEPOINT           | All-or-nothing safety              |

**Note:** SQL keywords are typically **case-insensitive** (CREATE = create), but **object names** (like database/table names) can be case-sensitive depending on settings/OS.

### Database Setup Commands

**A. Create Database**
```mysql
CREATE DATABASE tuf_sql_2;
```
Database is created and appears in DB list.

**B. Show Databases**
```mysql
SHOW DATABASES;
```

**C. Use a Database**
```mysql
USE tuf_sql;
```
After `USE`, all your queries run inside that selected database.

**D. Drop Database**
```mysql
DROP DATABASE tuf_sql_2;
```
**Note:** `DROP DATABASE` is irreversible in most cases. It removes the whole database.

**E. Safe Create (IF NOT EXISTS)**
```mysql
CREATE DATABASE IF NOT EXISTS tuf_sql;
```
This prevents errors if the database already exists.


#### Common SQL Data Types

Data Types define what kind of data a column can store in a table.

|Data Type|Stores|Common Use|Example|
|---|---|---|---|
|**INT**|Whole numbers|IDs, counts, ages|`age INT`|
|**BIGINT**|Very large whole numbers|Population, large counters|`views BIGINT`|
|**VARCHAR(n)**|Variable-length text up to n characters|Names, emails, usernames|`email VARCHAR(50)`|
|**TEXT**|Long text|Descriptions, blogs, reviews|`description TEXT`|
|**DATE**|Date only|Birthdate, signup date|`dob DATE`|
|**DATETIME/TIMESTAMP**|Date + time|Logins, payment times, event logs|`created_at DATETIME`|
|**BOOLEAN** (often TINYINT)|true/false (1/0)|Flags: is_active, is_admin|`is_active BOOLEAN`|
|**DECIMAL(p,s)**|Exact decimal numbers|Money, balances|`balance DECIMAL(10,2)`|

---
#### Creating Tables and Basic Commands

**Create Table**
```mysql
CREATE TABLE IF NOT EXISTS users (
  user_id INT,
  name VARCHAR(30),
  email VARCHAR(50),
  is_active BOOLEAN,
  account_balance DECIMAL(10,2),
  signup_datetime DATETIME,
  last_seen DATETIME
);
```

**Show Tables**
```mysql
SHOW TABLES;
```

The database tuf_sql contains a single table named users, as shown under Tables_in_tuf_sql.

**Drop Table**
```mysql
DROP TABLE users;
```

```mysql
DROP TABLE IF EXISTS users;
```

`IF EXISTS` prevents errors when the table is already missing.

---

#### INSERT and SELECT (Basics)

**A. Insert a single row**
```mysql
INSERT INTO users (user_id, name, email)
VALUES (1, 'Raj', 'raj@gmail.com');
```

**B. Insert multiple rows**
```mysql
INSERT INTO users (user_id, name, email)
VALUES
  (2, 'Mark', 'mark@gmail.com'),
  (3, 'Albert', 'albert@gmail.com'),
  (4, 'Peter', 'peter@gmail.com');
```

**C. Select data**
```mysql
SELECT * FROM users;
```

**Note:** Avoid `SELECT *` in real systems for huge tables. Prefer selecting only required columns.

**D. Select specific columns + Alias**
```mysql
SELECT
  name,
  email AS mail_id
FROM users;
```

---

#### Primary Key, Foreign Key, Composite Primary Key

**A. Primary Key**

A **Primary Key** uniquely identifies each row in a table. It must be **unique** and **NOT NULL**.

Two ways to define a Primary Key
```mysql
-- Way 1 (inline)
CREATE TABLE users (
  user_id INT PRIMARY KEY,
  name VARCHAR(30),
  email VARCHAR(50)
);

-- Way 2 (at the end)
CREATE TABLE users (
  user_id INT,
  name VARCHAR(30),
  email VARCHAR(50),
  PRIMARY KEY (user_id)
);
```

**B. Foreign Key**

A **Foreign Key** links one table to another table’s primary key (creates a relationship).
```mysql
CREATE TABLE orders (
  order_id INT PRIMARY KEY,
  user_id INT,
  amount DECIMAL(10,2),
  order_date DATE,
  FOREIGN KEY (user_id) REFERENCES users(user_id)
);
```

**Note:** If a table is referenced by a foreign key, you usually must drop the child table first (e.g. drop `orders` before `users`).


**C. Composite Primary Key**
A **Composite Primary Key** is when multiple columns together form the unique identifier.
```mysql
CREATE TABLE enrollments (
  email VARCHAR(50),
  batch_id INT,
  enrolled_at DATETIME,
  PRIMARY KEY (email, batch_id)
);
```

Here, `email` alone can repeat across batches, but the pair `(email, batch_id)` must be unique.

**Note:** More columns in a composite key can increase index size and may impact performance. Use only when needed.

---

#### Constraints

**A. AUTO_INCREMENT**
```mysql
CREATE TABLE users (
  user_id INT PRIMARY KEY AUTO_INCREMENT,
  name VARCHAR(30),
  email VARCHAR(50)
);
```

Now you can insert without giving `user_id`:
```mysql
INSERT INTO users (name, email)
VALUES ('Raj', 'raj@gmail.com');
```

**Important Rule:** In MySQL, `AUTO_INCREMENT` must be on a key column (typically PRIMARY KEY or UNIQUE).

**B. NOT NULL**

```mysql
CREATE TABLE users (
  user_id INT PRIMARY KEY AUTO_INCREMENT,
  name VARCHAR(30),
  email VARCHAR(50) NOT NULL
);
```

Now `email` is mandatory on insert.

**C. UNIQUE**

```mysql
CREATE TABLE users (
  user_id INT PRIMARY KEY AUTO_INCREMENT,
  name VARCHAR(30),
  email VARCHAR(50) NOT NULL UNIQUE
);
```

Now duplicate emails are blocked (data safety).

**D. CHECK**

**CHECK** enforces a rule like a valid range.
```mysql
CREATE TABLE users (
  user_id INT PRIMARY KEY AUTO_INCREMENT,
  name VARCHAR(30),
  email VARCHAR(50) NOT NULL UNIQUE,
  age INT,
  CONSTRAINT age_check CHECK (age >= 15 AND age <= 30)
);
```

If you insert `age = 12`, the insert fails due to the check constraint.

**E. DEFAULT**
```mysql
CREATE TABLE users (
  user_id INT PRIMARY KEY AUTO_INCREMENT,
  name VARCHAR(30),
  email VARCHAR(50) NOT NULL UNIQUE,
  age INT,
  is_active BOOLEAN DEFAULT TRUE;
```

If you don’t pass is_active, DB stores TRUE automatically.

---
**To check the constraints on the table.**
```mysql
SHOW CREATE TABLE users;
```

---
## NULL vs 0 vs Empty String

#### 1. What is NULL?

NULL means “no value”, “unknown”, or “not applicable”. It does not mean zero, and it is not an empty string. You can think of it like a blank space where a value could be, but currently isn’t.

Example: A form asks, Middle Name

1. Some people don’t have a middle name.
2. For them, middle_name = NULL means the value is not applicable / not present.

  

|id|first_name|middle_name|last_name|
|---|---|---|---|
|1|Rohan|NULL|Sharma|
|2|Ananya|Kaur|Singh|

1. For id = 1, middle_name = NULL, we don’t have a middle name.
2. For id = 2, middle_name = 'Kaur', we know the value.

**Intuition:** NULL = There is no value stored here

#### 2. What is 0 (zero)?

0 (zero) is a number. It is a valid value, not “nothing”. It means zero quantity, zero amount, zero count, etc.

Example: Orders table

|order_id|product_name|quantity|
|---|---|---|
|101|Mouse|2|
|102|Keyboard|0|

1. For order 102, quantity = 0 means the order line exists, we know the quantity, and it is zero. It does not mean “unknown”. It means “nothing is ordered”.

**Intuition:** 0 (zero) = We know the value. It is exactly zero.

#### 3. What is an Empty String ('')?

An empty string ('') is a string with length 0. It is still a valid value of type text/string, but it contains no characters.

It is different from:

- `NULL`, no value at all
- `' '`, a string with one space character

Example: A website lets users set a nickname. Some users keep it blank.

|user_id|full_name|nickname|
|---|---|---|
|1|Priya Verma|''|
|2|Aman Gupta|'AG'|

1. For user 1, nickname = `''` , We know the nickname field exists, but the user chose not to fill it. It is not NULL, it’s a deliberate empty value.

**Intuition:** `''` = We know the value. It’s an empty piece of text.

---
## DDL vs DML

SQL commands are grouped by purpose.

### Data Definition Language (DDL)

DDL changes the **database structure (schema)**.

Common commands:
- `CREATE`
- `ALTER`
- `DROP`
- `TRUNCATE`

Think of DDL as changing the **design** of the database, not the data itself.

### Data Manipulation Language (DML)

DML works with the **data inside tables**.

Common commands:
- `SELECT`
- `INSERT`
- `UPDATE`
- `DELETE`

DML adds, updates, removes, or retrieves data without changing the table structure.

---

## Query Lifecycle

Every SQL query goes through three main stages:

1. **Parse**
2. **Plan**
3. **Execute**

### 1. Parse

Checks that the SQL is valid and that referenced tables and columns exist.

Example:

```sql
SELECT name, email
FROM customers
WHERE city = 'Mumbai';
```

Checks:
- SQL syntax
- `customers` table exists
- `name`, `email`, and `city` columns exist

**Intuition:** Can the database understand this query?

### 2. Plan

The query optimizer chooses the most efficient execution strategy.

It decides things like:
- Whether to use an index
- Join order
- Index scan vs. full table scan

For example, if `city` is indexed, the database may use the index instead of scanning every row.

**Intuition:** What's the fastest way to get the result?

### 3. Execute

Runs the chosen plan:
- Reads the required rows
- Applies filters, joins, sorting, etc.
- Returns the final result

**Intuition:** Actually perform the work.

---

## What is an Index?

An **index** is a data structure (commonly a **B-tree**) that speeds up searches on one or more columns.

Without an index, the database performs a **full table scan**, checking rows one by one.

With an index, it can quickly locate matching rows, similar to using a **book's index** instead of flipping through every page.

**Analogy:**
- No index → Read every page.
- With index → Jump directly to the relevant pages.