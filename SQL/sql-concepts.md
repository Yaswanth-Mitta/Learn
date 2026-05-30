# SQL Concepts — Complete Guide

> Crispy, clear, example-driven. Everything you need to know.

---

## Table of Contents

1. [What is SQL?](#1-what-is-sql)
2. [Data Types](#2-data-types)
3. [DDL — Define Structure](#3-ddl--define-structure)
4. [DML — Manipulate Data](#4-dml--manipulate-data)
5. [DQL — Query Data](#5-dql--query-data)
6. [DCL — Control Access](#6-dcl--control-access)
7. [TCL — Transaction Control](#7-tcl--transaction-control)
8. [Constraints](#8-constraints)
9. [Joins](#9-joins)
10. [Subqueries](#10-subqueries)
11. [Aggregate Functions](#11-aggregate-functions)
12. [GROUP BY & HAVING](#12-group-by--having)
13. [ORDER BY & LIMIT](#13-order-by--limit)
14. [WHERE vs HAVING](#14-where-vs-having)
15. [NULL Handling](#15-null-handling)
16. [CASE WHEN](#16-case-when)
17. [String Functions](#17-string-functions)
18. [Date Functions](#18-date-functions)
19. [Window Functions](#19-window-functions)
20. [CTEs (Common Table Expressions)](#20-ctes-common-table-expressions)
21. [Indexes](#21-indexes)
22. [Views](#22-views)
23. [Stored Procedures & Functions](#23-stored-procedures--functions)
24. [Triggers](#24-triggers)
25. [Transactions & ACID](#25-transactions--acid)
26. [Normalization](#26-normalization)
27. [EXISTS vs IN](#27-exists-vs-in)
28. [UNION vs UNION ALL](#28-union-vs-union-all)
29. [Performance & Optimization](#29-performance--optimization)

---

## 1. What is SQL?

**SQL (Structured Query Language)** is the language used to talk to relational databases.

A **relational database** stores data in **tables** (rows + columns), and tables can be related to each other using keys.

Popular RDBMS: MySQL, PostgreSQL, SQL Server, Oracle, SQLite.

```
Table: employees
+----+----------+------------+--------+
| id | name     | department | salary |
+----+----------+------------+--------+
|  1 | Alice    | Engineering|  90000 |
|  2 | Bob      | Marketing  |  70000 |
|  3 | Charlie  | Engineering|  85000 |
+----+----------+------------+--------+
```

---

## 2. Data Types

| Type | Description | Example |
|------|-------------|---------|
| `INT` / `INTEGER` | Whole numbers | `42` |
| `BIGINT` | Large whole numbers | `9999999999` |
| `DECIMAL(p,s)` | Exact decimal | `99.99` |
| `FLOAT` / `DOUBLE` | Approximate decimal | `3.14` |
| `VARCHAR(n)` | Variable-length string | `'Alice'` |
| `CHAR(n)` | Fixed-length string | `'M'` |
| `TEXT` | Large text | long strings |
| `BOOLEAN` | True/False | `TRUE` |
| `DATE` | Date only | `2024-01-15` |
| `DATETIME` | Date + Time | `2024-01-15 10:30:00` |
| `TIMESTAMP` | Date + Time (UTC aware) | auto-updated |
| `JSON` | JSON data | `{"key":"val"}` |

**Rule of thumb:**
- Use `VARCHAR` for names, emails.
- Use `DECIMAL` for money (never `FLOAT` — it rounds!).
- Use `TIMESTAMP` for audit fields (created_at, updated_at).

---

## 3. DDL — Define Structure

DDL = **Data Definition Language** — creates/modifies the schema.

### CREATE TABLE
```sql
CREATE TABLE employees (
    id          INT PRIMARY KEY AUTO_INCREMENT,
    name        VARCHAR(100) NOT NULL,
    department  VARCHAR(50),
    salary      DECIMAL(10, 2),
    hired_at    DATE,
    created_at  TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### ALTER TABLE
```sql
-- Add a column
ALTER TABLE employees ADD COLUMN email VARCHAR(200);

-- Rename a column
ALTER TABLE employees RENAME COLUMN email TO work_email;

-- Change data type
ALTER TABLE employees MODIFY COLUMN salary DECIMAL(12, 2);

-- Drop a column
ALTER TABLE employees DROP COLUMN work_email;
```

### DROP vs TRUNCATE vs DELETE

| Command | Removes Structure? | Removes Data? | Rollback? | Speed |
|---------|-------------------|---------------|-----------|-------|
| `DROP TABLE` | YES | YES | No | Fast |
| `TRUNCATE TABLE` | NO | YES (all rows) | No (usually) | Fast |
| `DELETE` | NO | YES (can filter) | YES | Slow |

```sql
DROP TABLE employees;           -- table is gone forever
TRUNCATE TABLE employees;       -- table exists, all rows gone
DELETE FROM employees;          -- all rows gone, but logged
DELETE FROM employees WHERE id = 1;  -- specific row
```

---

## 4. DML — Manipulate Data

DML = **Data Manipulation Language** — inserts, updates, deletes rows.

### INSERT
```sql
-- Single row
INSERT INTO employees (name, department, salary)
VALUES ('Alice', 'Engineering', 90000);

-- Multiple rows
INSERT INTO employees (name, department, salary) VALUES
    ('Bob', 'Marketing', 70000),
    ('Charlie', 'Engineering', 85000);
```

### UPDATE
```sql
-- Always use WHERE or you update EVERY row!
UPDATE employees
SET salary = 95000
WHERE id = 1;

-- Update multiple columns
UPDATE employees
SET salary = 95000, department = 'Senior Engineering'
WHERE name = 'Alice';
```

### DELETE
```sql
DELETE FROM employees WHERE id = 3;

-- Delete with condition on another table (subquery)
DELETE FROM employees
WHERE department_id NOT IN (SELECT id FROM departments);
```

---

## 5. DQL — Query Data

DQL = **Data Query Language** — the `SELECT` statement.

### Basic SELECT
```sql
SELECT * FROM employees;                    -- all columns
SELECT name, salary FROM employees;         -- specific columns
SELECT name AS employee_name FROM employees; -- alias
```

### SELECT with DISTINCT
```sql
-- Remove duplicates
SELECT DISTINCT department FROM employees;
```

### SELECT with WHERE
```sql
SELECT * FROM employees WHERE salary > 80000;
SELECT * FROM employees WHERE department = 'Engineering' AND salary > 85000;
SELECT * FROM employees WHERE department IN ('Engineering', 'Marketing');
SELECT * FROM employees WHERE name LIKE 'A%';   -- starts with A
SELECT * FROM employees WHERE salary BETWEEN 70000 AND 90000;
```

---

## 6. DCL — Control Access

DCL = **Data Control Language** — manages permissions.

```sql
-- Give user read access to employees table
GRANT SELECT ON employees TO 'john'@'localhost';

-- Give all permissions
GRANT ALL PRIVILEGES ON mydb.* TO 'admin'@'%';

-- Take away permission
REVOKE SELECT ON employees FROM 'john'@'localhost';
```

---

## 7. TCL — Transaction Control

TCL = **Transaction Control Language** — manages transactions.

```sql
START TRANSACTION;          -- or BEGIN

    UPDATE accounts SET balance = balance - 500 WHERE id = 1;
    UPDATE accounts SET balance = balance + 500 WHERE id = 2;

COMMIT;                     -- save changes

-- If something goes wrong:
ROLLBACK;                   -- undo all changes since START TRANSACTION

-- Partial rollback
SAVEPOINT sp1;
-- ... some operations ...
ROLLBACK TO sp1;            -- undo only to savepoint
```

---

## 8. Constraints

Constraints = rules that enforce data integrity.

```sql
CREATE TABLE orders (
    id          INT PRIMARY KEY,                        -- unique + not null
    user_id     INT NOT NULL,                           -- cannot be NULL
    product_id  INT UNIQUE,                             -- no duplicates
    amount      DECIMAL(10,2) CHECK (amount > 0),       -- must be positive
    status      VARCHAR(20) DEFAULT 'pending',          -- default value
    created_at  TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    FOREIGN KEY (user_id) REFERENCES users(id)          -- referential integrity
        ON DELETE CASCADE                               -- delete orders if user deleted
        ON UPDATE CASCADE                               -- update if user id changes
);
```

| Constraint | Purpose |
|-----------|---------|
| `PRIMARY KEY` | Uniquely identifies each row. One per table. |
| `FOREIGN KEY` | Links two tables. Prevents orphan records. |
| `UNIQUE` | No two rows can have same value. |
| `NOT NULL` | Column must always have a value. |
| `CHECK` | Value must satisfy a condition. |
| `DEFAULT` | Value to use if none provided. |

---

## 9. Joins

Joins combine rows from two or more tables based on a related column.

**Sample tables:**
```
employees                    departments
+----+--------+---------+    +----+-------------+
| id | name   | dept_id |    | id | name        |
+----+--------+---------+    +----+-------------+
|  1 | Alice  |    1    |    |  1 | Engineering |
|  2 | Bob    |    2    |    |  2 | Marketing   |
|  3 | Charlie|   NULL  |    |  3 | HR          |
+----+--------+---------+    +----+-------------+
```

### INNER JOIN — only matching rows
```sql
SELECT e.name, d.name AS department
FROM employees e
INNER JOIN departments d ON e.dept_id = d.id;

-- Result: Alice+Engineering, Bob+Marketing  (Charlie excluded — no dept)
```

### LEFT JOIN — all left rows + matching right
```sql
SELECT e.name, d.name AS department
FROM employees e
LEFT JOIN departments d ON e.dept_id = d.id;

-- Result: Alice+Engineering, Bob+Marketing, Charlie+NULL
```

### RIGHT JOIN — all right rows + matching left
```sql
SELECT e.name, d.name AS department
FROM employees e
RIGHT JOIN departments d ON e.dept_id = d.id;

-- Result: Alice+Engineering, Bob+Marketing, NULL+HR
```

### FULL OUTER JOIN — all rows from both tables
```sql
SELECT e.name, d.name AS department
FROM employees e
FULL OUTER JOIN departments d ON e.dept_id = d.id;

-- Result: Alice+Engineering, Bob+Marketing, Charlie+NULL, NULL+HR
-- (MySQL doesn't support FULL OUTER JOIN — use UNION of LEFT + RIGHT)
```

### CROSS JOIN — every combination (cartesian product)
```sql
SELECT e.name, d.name
FROM employees e
CROSS JOIN departments d;
-- 3 employees × 3 departments = 9 rows
```

### SELF JOIN — join a table with itself
```sql
-- Find employees and their managers (manager_id references same table)
SELECT e.name AS employee, m.name AS manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.id;
```

---

## 10. Subqueries

A query inside another query.

### In WHERE clause
```sql
-- Find employees earning more than average salary
SELECT name, salary
FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);
```

### In FROM clause (Derived Table)
```sql
SELECT dept, avg_salary
FROM (
    SELECT department AS dept, AVG(salary) AS avg_salary
    FROM employees
    GROUP BY department
) AS dept_stats
WHERE avg_salary > 80000;
```

### In SELECT clause (Scalar Subquery)
```sql
SELECT name,
       salary,
       (SELECT AVG(salary) FROM employees) AS company_avg
FROM employees;
```

### Correlated Subquery — references outer query
```sql
-- For each employee, find if they earn more than their dept average
SELECT name, salary, department
FROM employees e1
WHERE salary > (
    SELECT AVG(salary)
    FROM employees e2
    WHERE e2.department = e1.department  -- references outer query
);
```

---

## 11. Aggregate Functions

Aggregate functions compute a single result from multiple rows.

```sql
SELECT
    COUNT(*)            AS total_employees,     -- count all rows
    COUNT(salary)       AS with_salary,         -- count non-NULL values
    SUM(salary)         AS total_payroll,
    AVG(salary)         AS average_salary,
    MIN(salary)         AS lowest_salary,
    MAX(salary)         AS highest_salary
FROM employees;
```

> `COUNT(*)` counts all rows including NULLs.
> `COUNT(column)` counts only non-NULL values.

---

## 12. GROUP BY & HAVING

`GROUP BY` groups rows with same values. Use with aggregate functions.

```sql
-- Salary stats per department
SELECT
    department,
    COUNT(*)        AS headcount,
    AVG(salary)     AS avg_salary,
    MAX(salary)     AS max_salary
FROM employees
GROUP BY department;
```

`HAVING` filters groups (like WHERE but for groups).

```sql
-- Only departments with avg salary > 80000
SELECT department, AVG(salary) AS avg_salary
FROM employees
GROUP BY department
HAVING AVG(salary) > 80000;
```

### Full SELECT execution order:
```
FROM → JOIN → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT
```

---

## 13. ORDER BY & LIMIT

```sql
-- Sort by salary descending
SELECT name, salary FROM employees ORDER BY salary DESC;

-- Sort by multiple columns
SELECT name, department, salary
FROM employees
ORDER BY department ASC, salary DESC;

-- Top 5 earners
SELECT name, salary FROM employees
ORDER BY salary DESC
LIMIT 5;

-- Pagination: page 2, 10 per page
SELECT name, salary FROM employees
ORDER BY salary DESC
LIMIT 10 OFFSET 10;       -- skip first 10 rows
```

---

## 14. WHERE vs HAVING

| Feature | WHERE | HAVING |
|---------|-------|--------|
| Filters | Individual rows | Groups |
| When | Before GROUP BY | After GROUP BY |
| Aggregates | Cannot use | Can use |

```sql
-- WHERE filters rows before grouping
SELECT department, AVG(salary)
FROM employees
WHERE salary > 50000            -- filter rows first
GROUP BY department
HAVING AVG(salary) > 75000;     -- then filter groups
```

---

## 15. NULL Handling

`NULL` means unknown/missing. It's not zero or empty string.

```sql
-- Check for NULL
SELECT * FROM employees WHERE email IS NULL;
SELECT * FROM employees WHERE email IS NOT NULL;

-- COALESCE: returns first non-NULL value
SELECT name, COALESCE(email, 'no-email@company.com') AS email
FROM employees;

-- NULLIF: returns NULL if both values are equal (prevents divide-by-zero)
SELECT total_sales / NULLIF(total_orders, 0) AS avg_order_value
FROM sales;

-- IFNULL (MySQL): replace NULL with default
SELECT IFNULL(phone, 'N/A') FROM users;
```

> `NULL = NULL` is FALSE. Use `IS NULL` not `= NULL`.

---

## 16. CASE WHEN

SQL's if-else logic.

```sql
-- Simple CASE
SELECT name,
    CASE department
        WHEN 'Engineering' THEN 'Tech'
        WHEN 'Marketing'   THEN 'Business'
        ELSE 'Other'
    END AS dept_category
FROM employees;

-- Searched CASE
SELECT name, salary,
    CASE
        WHEN salary >= 100000 THEN 'Senior'
        WHEN salary >= 70000  THEN 'Mid'
        ELSE 'Junior'
    END AS level
FROM employees;

-- CASE in aggregate
SELECT
    COUNT(CASE WHEN department = 'Engineering' THEN 1 END) AS eng_count,
    COUNT(CASE WHEN department = 'Marketing'   THEN 1 END) AS mkt_count
FROM employees;
```

---

## 17. String Functions

```sql
-- Length
SELECT LENGTH('Hello');             -- 5

-- Case
SELECT UPPER('hello');              -- HELLO
SELECT LOWER('WORLD');              -- world

-- Trim whitespace
SELECT TRIM('  hello  ');           -- 'hello'
SELECT LTRIM('  hello');            -- 'hello'
SELECT RTRIM('hello  ');            -- 'hello'

-- Substring
SELECT SUBSTRING('Hello World', 1, 5);  -- Hello
SELECT LEFT('Hello World', 5);          -- Hello
SELECT RIGHT('Hello World', 5);         -- World

-- Concatenate
SELECT CONCAT('Hello', ' ', 'World');   -- Hello World
SELECT CONCAT_WS(', ', 'Alice', 'Bob'); -- Alice, Bob

-- Replace
SELECT REPLACE('Hello World', 'World', 'SQL'); -- Hello SQL

-- Position / Find
SELECT INSTR('Hello World', 'World');   -- 7 (1-based)
SELECT CHARINDEX('World', 'Hello World'); -- SQL Server

-- Pattern matching
SELECT * FROM employees WHERE name LIKE 'A%';    -- starts with A
SELECT * FROM employees WHERE name LIKE '%son';  -- ends with son
SELECT * FROM employees WHERE name LIKE '_ob';   -- _ = any single char (Bob, Rob)
```

---

## 18. Date Functions

```sql
-- Current date/time
SELECT NOW();               -- 2024-05-30 10:30:00
SELECT CURDATE();           -- 2024-05-30
SELECT CURTIME();           -- 10:30:00

-- Extract parts
SELECT YEAR(hired_at)       FROM employees;
SELECT MONTH(hired_at)      FROM employees;
SELECT DAY(hired_at)        FROM employees;
SELECT DAYNAME(hired_at)    FROM employees;  -- Monday
SELECT HOUR(created_at)     FROM employees;

-- Date arithmetic
SELECT DATE_ADD(NOW(), INTERVAL 30 DAY);     -- 30 days from now
SELECT DATE_SUB(NOW(), INTERVAL 1 YEAR);     -- 1 year ago
SELECT DATEDIFF('2024-12-31', '2024-01-01'); -- 365 (difference in days)

-- Format
SELECT DATE_FORMAT(NOW(), '%Y-%m-%d');        -- 2024-05-30
SELECT DATE_FORMAT(NOW(), '%d/%m/%Y');        -- 30/05/2024

-- Filter by date
SELECT * FROM orders
WHERE created_at >= DATE_SUB(NOW(), INTERVAL 7 DAY);  -- last 7 days
```

---

## 19. Window Functions

Window functions perform calculations **across a set of rows related to current row** without collapsing rows (unlike GROUP BY).

**Syntax:**
```sql
function_name() OVER (
    PARTITION BY column    -- divide into groups
    ORDER BY column        -- order within each group
    ROWS/RANGE BETWEEN ... -- frame specification
)
```

### ROW_NUMBER, RANK, DENSE_RANK

```sql
SELECT
    name,
    department,
    salary,
    ROW_NUMBER()  OVER (PARTITION BY department ORDER BY salary DESC) AS row_num,
    RANK()        OVER (PARTITION BY department ORDER BY salary DESC) AS rnk,
    DENSE_RANK()  OVER (PARTITION BY department ORDER BY salary DESC) AS dense_rnk
FROM employees;

-- Difference:
-- ROW_NUMBER: 1, 2, 3, 4 (always unique)
-- RANK:       1, 2, 2, 4 (skips 3 after tie)
-- DENSE_RANK: 1, 2, 2, 3 (no skip after tie)
```

### LAG & LEAD — access previous/next row

```sql
SELECT
    name,
    salary,
    LAG(salary)  OVER (ORDER BY salary) AS prev_salary,   -- previous row
    LEAD(salary) OVER (ORDER BY salary) AS next_salary    -- next row
FROM employees;

-- Find month-over-month revenue change
SELECT
    month,
    revenue,
    revenue - LAG(revenue) OVER (ORDER BY month) AS change
FROM monthly_revenue;
```

### SUM / AVG as window functions (running totals)

```sql
-- Running total of salary
SELECT
    name,
    salary,
    SUM(salary) OVER (ORDER BY id ROWS UNBOUNDED PRECEDING) AS running_total
FROM employees;

-- Moving average (last 3 rows)
SELECT
    date,
    amount,
    AVG(amount) OVER (ORDER BY date ROWS 2 PRECEDING) AS moving_avg_3
FROM sales;
```

### NTILE — divide into buckets

```sql
-- Divide employees into 4 salary quartiles
SELECT name, salary,
    NTILE(4) OVER (ORDER BY salary) AS quartile
FROM employees;
```

---

## 20. CTEs (Common Table Expressions)

CTEs are named temporary result sets. Makes complex queries readable.

```sql
-- Basic CTE
WITH dept_stats AS (
    SELECT department, AVG(salary) AS avg_salary
    FROM employees
    GROUP BY department
)
SELECT e.name, e.salary, d.avg_salary
FROM employees e
JOIN dept_stats d ON e.department = d.department
WHERE e.salary > d.avg_salary;
```

### Multiple CTEs
```sql
WITH
    high_earners AS (
        SELECT * FROM employees WHERE salary > 80000
    ),
    eng_dept AS (
        SELECT * FROM high_earners WHERE department = 'Engineering'
    )
SELECT * FROM eng_dept;
```

### Recursive CTE — for hierarchies/trees
```sql
-- Traverse org chart: find all reports under manager id=1
WITH RECURSIVE org_chart AS (
    -- Base case: start with top-level manager
    SELECT id, name, manager_id, 0 AS level
    FROM employees
    WHERE manager_id IS NULL

    UNION ALL

    -- Recursive case: find direct reports
    SELECT e.id, e.name, e.manager_id, oc.level + 1
    FROM employees e
    JOIN org_chart oc ON e.manager_id = oc.id
)
SELECT * FROM org_chart;
```

---

## 21. Indexes

Indexes speed up SELECT queries by creating a lookup structure (like a book index).

```sql
-- Create index
CREATE INDEX idx_department ON employees(department);

-- Composite index (for queries filtering on both columns)
CREATE INDEX idx_dept_salary ON employees(department, salary);

-- Unique index (also enforces uniqueness)
CREATE UNIQUE INDEX idx_email ON users(email);

-- Drop index
DROP INDEX idx_department ON employees;

-- See existing indexes
SHOW INDEXES FROM employees;
```

### How indexes help
```sql
-- Without index: scans all 1M rows
SELECT * FROM employees WHERE department = 'Engineering';

-- With index on department: jumps directly to matching rows
```

### When NOT to index
- Small tables (full scan is faster)
- Columns updated very frequently
- Columns with very few distinct values (e.g., gender: M/F)
- Too many indexes slow down INSERT/UPDATE/DELETE

### Index Types
| Type | Use Case |
|------|----------|
| B-Tree (default) | Range queries, equality, ORDER BY |
| Hash | Exact equality only (faster for =) |
| Full-Text | LIKE searches on large text |
| Composite | Multi-column WHERE conditions |

---

## 22. Views

A view is a **saved SELECT query** you can query like a table. Does not store data.

```sql
-- Create view
CREATE VIEW engineering_team AS
SELECT id, name, salary
FROM employees
WHERE department = 'Engineering';

-- Use it like a table
SELECT * FROM engineering_team WHERE salary > 80000;

-- Update view
CREATE OR REPLACE VIEW engineering_team AS
SELECT id, name, salary, hired_at
FROM employees
WHERE department = 'Engineering';

-- Drop view
DROP VIEW engineering_team;
```

### Materialized Views (PostgreSQL)
Stores the query result physically. Must be refreshed manually.
```sql
CREATE MATERIALIZED VIEW dept_summary AS
SELECT department, COUNT(*), AVG(salary)
FROM employees GROUP BY department;

REFRESH MATERIALIZED VIEW dept_summary;  -- update the snapshot
```

---

## 23. Stored Procedures & Functions

### Stored Procedure — a reusable block of SQL
```sql
DELIMITER $$

CREATE PROCEDURE get_employees_by_dept(IN dept_name VARCHAR(50))
BEGIN
    SELECT * FROM employees
    WHERE department = dept_name;
END$$

DELIMITER ;

-- Call it
CALL get_employees_by_dept('Engineering');
```

### Function — returns a single value
```sql
DELIMITER $$

CREATE FUNCTION get_annual_salary(monthly DECIMAL(10,2))
RETURNS DECIMAL(10,2)
DETERMINISTIC
BEGIN
    RETURN monthly * 12;
END$$

DELIMITER ;

-- Use it in a query
SELECT name, get_annual_salary(salary) AS annual FROM employees;
```

| Feature | Procedure | Function |
|---------|-----------|----------|
| Returns | Nothing (or OUT params) | Single value |
| Can use in SELECT | No | Yes |
| Can have transactions | Yes | Limited |
| Call with | `CALL` | Inside SQL expression |

---

## 24. Triggers

A trigger **automatically runs SQL** when INSERT, UPDATE, or DELETE happens.

```sql
-- Log every salary change
CREATE TABLE salary_audit (
    id          INT AUTO_INCREMENT PRIMARY KEY,
    employee_id INT,
    old_salary  DECIMAL(10,2),
    new_salary  DECIMAL(10,2),
    changed_at  TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TRIGGER after_salary_update
AFTER UPDATE ON employees
FOR EACH ROW
BEGIN
    IF OLD.salary != NEW.salary THEN
        INSERT INTO salary_audit (employee_id, old_salary, new_salary)
        VALUES (NEW.id, OLD.salary, NEW.salary);
    END IF;
END;
```

Trigger timing:
- `BEFORE INSERT / UPDATE / DELETE` — runs before the change
- `AFTER INSERT / UPDATE / DELETE` — runs after the change

---

## 25. Transactions & ACID

A **transaction** is a group of SQL operations that succeed or fail together.

```sql
START TRANSACTION;

    UPDATE accounts SET balance = balance - 1000 WHERE id = 1;
    UPDATE accounts SET balance = balance + 1000 WHERE id = 2;

    -- If all good:
COMMIT;

    -- If something fails:
ROLLBACK;
```

### ACID Properties

| Property | Meaning | Example |
|----------|---------|---------|
| **Atomicity** | All or nothing | Transfer: debit AND credit, or neither |
| **Consistency** | DB stays in valid state | Balance never goes negative (if constrained) |
| **Isolation** | Transactions don't interfere | Two transfers don't corrupt each other |
| **Durability** | Committed data persists | Even after crash, committed data is safe |

### Isolation Levels (from least to most strict)

| Level | Dirty Read | Non-Repeatable Read | Phantom Read |
|-------|-----------|--------------------|----|
| READ UNCOMMITTED | Possible | Possible | Possible |
| READ COMMITTED | Safe | Possible | Possible |
| REPEATABLE READ | Safe | Safe | Possible |
| SERIALIZABLE | Safe | Safe | Safe |

```sql
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
```

---

## 26. Normalization

Normalization = organizing tables to reduce redundancy and improve integrity.

### Unnormalized (messy)
```
+----+-------+---------------------+----------+--------+
| id | name  | courses             | teacher  | salary |
+----+-------+---------------------+----------+--------+
|  1 | Alice | Math, Physics       | Mr. Smith| 60000  |
|  2 | Bob   | Math, Chemistry     | Mr. Smith| 60000  |
+----+-------+---------------------+----------+--------+
```
Problems: repeated teacher salary, multi-value in courses column.

---

### 1NF — Each cell has ONE value, rows are unique
```
students: id | name | course
1 | Alice | Math
1 | Alice | Physics
2 | Bob   | Math
2 | Bob   | Chemistry
```

### 2NF — No partial dependencies (non-key column depends on whole PK)
- If PK is (student_id, course_id), then `student_name` should not depend on just `student_id`.
- Split into: `students(id, name)` and `enrollments(student_id, course_id)`.

### 3NF — No transitive dependencies (non-key depends on non-key)
- `teacher_salary` depends on `teacher`, not on the student.
- Move teacher info to its own table: `teachers(id, name, salary)`.

### BCNF — Stricter 3NF
Every determinant must be a candidate key.

> **Practical tip**: Aim for 3NF. BCNF for critical systems. Denormalize for read-heavy analytics.

---

## 27. EXISTS vs IN

### IN — checks membership in a list/subquery result
```sql
-- Find employees in departments that exist
SELECT name FROM employees
WHERE department_id IN (SELECT id FROM departments);

-- Good for small result sets
```

### EXISTS — checks if subquery returns any rows at all
```sql
-- Find employees that have at least one order
SELECT name FROM employees e
WHERE EXISTS (
    SELECT 1 FROM orders o WHERE o.employee_id = e.id
);

-- Good for large result sets, stops on first match
```

| Scenario | Use |
|---------|-----|
| Small list / fixed values | `IN` |
| Large subquery / check existence | `EXISTS` |
| NULL in subquery | `EXISTS` (safer, `IN` with NULLs behaves unexpectedly) |

---

## 28. UNION vs UNION ALL

Combine results from two SELECT statements.

```sql
-- UNION: removes duplicates (slower)
SELECT name FROM employees_us
UNION
SELECT name FROM employees_uk;

-- UNION ALL: keeps duplicates (faster)
SELECT name FROM employees_us
UNION ALL
SELECT name FROM employees_uk;
```

Rules:
- Same number of columns
- Compatible data types
- Column names from first SELECT are used

---

## 29. Performance & Optimization

### Use EXPLAIN to understand query execution
```sql
EXPLAIN SELECT * FROM employees WHERE department = 'Engineering';
-- Shows: table scan vs index scan, estimated rows, etc.

EXPLAIN ANALYZE SELECT ...;  -- actually runs query + shows real stats
```

### Tips

```sql
-- 1. Use indexes on columns in WHERE, JOIN, ORDER BY
CREATE INDEX idx_dept ON employees(department);

-- 2. Avoid SELECT * — only fetch what you need
SELECT id, name FROM employees;   -- not SELECT *

-- 3. Avoid functions on indexed columns in WHERE
-- BAD: can't use index
WHERE YEAR(created_at) = 2024

-- GOOD: can use index
WHERE created_at >= '2024-01-01' AND created_at < '2025-01-01'

-- 4. Use LIMIT when you don't need all rows
SELECT * FROM logs ORDER BY created_at DESC LIMIT 100;

-- 5. Prefer JOIN over correlated subquery for large data
-- 6. Use composite indexes for multi-column queries
CREATE INDEX idx_dept_salary ON employees(department, salary);
-- Query: WHERE department = 'Eng' AND salary > 80000  ← uses index
-- Query: WHERE salary > 80000  ← may NOT use composite index (leftmost rule)

-- 7. Avoid DISTINCT and ORDER BY unless necessary
-- 8. Use COUNT(1) or COUNT(*) — both are fine in modern SQL
```

### Query Optimization Checklist
- [ ] Are indexes on all JOIN and WHERE columns?
- [ ] Is `SELECT *` used unnecessarily?
- [ ] Are there correlated subqueries that can be rewritten as JOINs?
- [ ] Is EXPLAIN showing a full table scan where an index scan is expected?
- [ ] Can GROUP BY results be cached in a materialized view?

---

*End of SQL Concepts Guide*
