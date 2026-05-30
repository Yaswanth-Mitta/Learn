# SQL Interview Questions — SDE Complete Guide

> Full answers. Real queries. No hand-waving. Everything you need for SDE interviews.

---

## Table of Contents

### Conceptual Questions
1. [What is a Primary Key vs Foreign Key?](#q1-primary-key-vs-foreign-key)
2. [What is the difference between DELETE, TRUNCATE and DROP?](#q2-delete-truncate-drop)
3. [What is normalization? Explain 1NF, 2NF, 3NF.](#q3-normalization)
4. [What are ACID properties?](#q4-acid-properties)
5. [What is an Index? When to use/avoid it?](#q5-indexes)
6. [What is the difference between clustered and non-clustered index?](#q6-clustered-vs-non-clustered-index)
7. [What is a View? Difference between View and Materialized View?](#q7-views)
8. [Difference between WHERE and HAVING?](#q8-where-vs-having)
9. [What is a JOIN? Explain all types.](#q9-all-join-types)
10. [INNER JOIN vs LEFT JOIN — when to use which?](#q10-inner-vs-left-join)
11. [What is a subquery? Types?](#q11-subquery-types)
12. [UNION vs UNION ALL?](#q12-union-vs-union-all)
13. [What is a transaction? Explain isolation levels.](#q13-transactions--isolation-levels)
14. [What are window functions?](#q14-window-functions)
15. [What is a CTE? Advantage over subquery?](#q15-cte-vs-subquery)
16. [EXISTS vs IN — which is better?](#q16-exists-vs-in)
17. [What is a deadlock in SQL?](#q17-deadlocks)
18. [What are stored procedures vs functions?](#q18-stored-procedures-vs-functions)
19. [What is denormalization and when to use it?](#q19-denormalization)
20. [What is a trigger?](#q20-triggers)

### Write-the-Query Questions
21. [Find the 2nd highest salary](#q21-2nd-highest-salary)
22. [Find Nth highest salary (generic)](#q22-nth-highest-salary)
23. [Find employees earning more than their manager](#q23-employees-earning-more-than-manager)
24. [Find duplicate rows](#q24-find-duplicate-rows)
25. [Delete duplicate rows, keep one](#q25-delete-duplicate-rows)
26. [Department-wise highest salary](#q26-department-wise-highest-salary)
27. [Running total / cumulative sum](#q27-running-total)
28. [Month-over-month growth](#q28-month-over-month-growth)
29. [Find customers who bought all products](#q29-customers-who-bought-all-products)
30. [Top N per group (Top 3 salaries per department)](#q30-top-n-per-group)
31. [Pivot rows into columns](#q31-pivot-rows-to-columns)
32. [Find employees with no orders (LEFT JOIN anti-pattern)](#q32-employees-with-no-orders)
33. [Consecutive days login streak](#q33-consecutive-days-login-streak)
34. [Median salary](#q34-median-salary)
35. [Find gaps in sequential IDs](#q35-find-gaps-in-ids)

---

## Q1. Primary Key vs Foreign Key

**Primary Key:**
- Uniquely identifies each row in a table.
- Cannot be NULL.
- Only ONE per table.
- Automatically creates a unique index.

**Foreign Key:**
- A column in one table that references the Primary Key of another table.
- Enforces **referential integrity** — you can't insert a FK value that doesn't exist in the parent table.
- Can be NULL (means "no relationship").
- A table can have MANY foreign keys.

```sql
CREATE TABLE departments (
    id   INT PRIMARY KEY,
    name VARCHAR(100)
);

CREATE TABLE employees (
    id          INT PRIMARY KEY,
    name        VARCHAR(100),
    dept_id     INT,                                    -- foreign key column
    FOREIGN KEY (dept_id) REFERENCES departments(id)   -- references parent
        ON DELETE SET NULL    -- if dept deleted, set dept_id to NULL
        ON UPDATE CASCADE     -- if dept id changes, update here too
);

-- This will FAIL — dept_id=99 doesn't exist in departments
INSERT INTO employees (id, name, dept_id) VALUES (1, 'Alice', 99);  -- ERROR
```

**Interview tip:** Mention `ON DELETE CASCADE` vs `ON DELETE SET NULL` vs `ON DELETE RESTRICT`.

---

## Q2. DELETE, TRUNCATE, DROP

| | DELETE | TRUNCATE | DROP |
|-|--------|----------|------|
| Removes rows | Yes (with filter possible) | Yes (all rows) | Yes (all rows) |
| Removes structure | No | No | YES |
| WHERE clause | Yes | No | No |
| Rollback | Yes (DML, logged) | No (DDL, usually) | No |
| Triggers fire | Yes | No | No |
| Speed | Slow (row-by-row) | Fast (deallocates pages) | Fast |
| Auto-increment reset | No | YES | YES |

```sql
DELETE FROM employees WHERE id = 5;        -- remove specific row, rollbackable
DELETE FROM employees;                     -- remove all rows, rollbackable

TRUNCATE TABLE employees;                  -- blast all rows fast, reset AUTO_INCREMENT

DROP TABLE employees;                      -- table structure is gone forever
```

**When to use:**
- `DELETE` — when you need to rollback or use WHERE.
- `TRUNCATE` — when you need to wipe a table fast (e.g., staging table).
- `DROP` — when you want the entire table gone.

---

## Q3. Normalization

Normalization = organizing tables to **minimize redundancy** and **prevent anomalies** (insert/update/delete anomalies).

### Problem (Unnormalized):
```
StudentID | StudentName | Course    | Teacher   | TeacherPhone
1         | Alice       | Math      | Mr. Smith | 555-0101
1         | Alice       | Physics   | Mr. Jones | 555-0102
2         | Bob         | Math      | Mr. Smith | 555-0101
```
Problems: `TeacherPhone` is repeated for Mr. Smith in multiple rows. Update one → must update all.

### 1NF — Atomic values, no repeating groups
- Each column has a single value.
- Each row is unique (has a primary key).

```sql
-- Violates 1NF (multiple values in one cell):
courses = "Math, Physics"

-- Fixed: one row per course
StudentID | Course
1         | Math
1         | Physics
```

### 2NF — No partial dependency (applies to composite PKs)
- 1NF + every non-key column depends on the **whole** primary key, not just part of it.

```sql
-- PK is (StudentID, CourseID). TeacherName depends only on CourseID — partial dep!
-- Fix: separate tables
students(StudentID, Name)
courses(CourseID, CourseName, TeacherID)
enrollments(StudentID, CourseID)
teachers(TeacherID, Name, Phone)
```

### 3NF — No transitive dependency
- 2NF + non-key columns don't depend on other non-key columns.

```sql
-- If TeacherPhone depends on TeacherName (not directly on PK), that's transitive.
-- Fix: move to teachers table
teachers(TeacherID, TeacherName, TeacherPhone)
```

**Summary:** 1NF → atomic cells. 2NF → no partial FK dependency. 3NF → no A→B→C chains.

---

## Q4. ACID Properties

ACID guarantees that database transactions are processed reliably.

| Property | Meaning | Real example |
|----------|---------|--------------|
| **Atomicity** | All steps succeed or all are rolled back | Bank transfer: debit + credit — both happen or neither |
| **Consistency** | DB moves from one valid state to another | Account balance constraint never violated |
| **Isolation** | Concurrent transactions don't see each other's partial work | Two users booking last seat don't both succeed |
| **Durability** | Once committed, data survives crashes | Committed order still there after server restart |

```sql
START TRANSACTION;

    UPDATE accounts SET balance = balance - 500 WHERE user_id = 1;
    UPDATE accounts SET balance = balance + 500 WHERE user_id = 2;

    -- Both succeed? → COMMIT. One fails? → ROLLBACK entire transaction.
COMMIT;
```

**Isolation levels** (common follow-up):
- **READ UNCOMMITTED** — can read uncommitted data (dirty reads).
- **READ COMMITTED** — only reads committed data (default in PostgreSQL).
- **REPEATABLE READ** — same row returns same value in a transaction (default in MySQL).
- **SERIALIZABLE** — transactions run as if fully sequential, no anomalies.

---

## Q5. Indexes

An index is a **data structure (B-Tree by default)** that allows the database to find rows faster — like a book index.

```sql
-- Without index: full table scan — reads every row (O(n))
-- With index: jumps to matching rows (O(log n))

CREATE INDEX idx_department ON employees(department);
CREATE UNIQUE INDEX idx_email ON users(email);
CREATE INDEX idx_dept_salary ON employees(department, salary);  -- composite
```

**When to create:**
- Columns in `WHERE`, `JOIN ON`, `ORDER BY`, `GROUP BY`.
- High-cardinality columns (many distinct values like email, user_id).

**When NOT to create:**
- Frequently updated columns (index must be rebuilt on every write).
- Low-cardinality columns (gender M/F — index barely helps).
- Very small tables (full scan is cheaper).

**Index performance impact:**
- `SELECT` → faster with index.
- `INSERT/UPDATE/DELETE` → slower (must maintain index).

---

## Q6. Clustered vs Non-Clustered Index

| | Clustered | Non-Clustered |
|-|-----------|---------------|
| Data storage | Data rows physically sorted by index key | Separate structure with pointer to data |
| Per table | Only ONE | Many |
| Default | PRIMARY KEY is clustered | All other indexes |
| Speed for range queries | Very fast | Slightly slower |

```sql
-- Clustered: Primary Key (table data IS sorted by id)
CREATE TABLE employees (
    id   INT PRIMARY KEY,  -- clustered index
    name VARCHAR(100)
);

-- Non-clustered: additional index
CREATE INDEX idx_name ON employees(name);  -- separate structure, points to rows
```

**Analogy:** Clustered = phone book sorted by last name (data itself is sorted). Non-clustered = index at back of textbook (points to page numbers).

---

## Q7. Views

A **view** is a saved SELECT query that you query like a table. It **does NOT store data** — it runs the query each time.

```sql
-- Create
CREATE VIEW senior_engineers AS
SELECT id, name, salary
FROM employees
WHERE department = 'Engineering' AND salary > 90000;

-- Use
SELECT * FROM senior_engineers;

-- Update
CREATE OR REPLACE VIEW senior_engineers AS ...;

-- Drop
DROP VIEW senior_engineers;
```

**Materialized View (PostgreSQL):**
Stores the query result physically. Faster reads but must be refreshed.

```sql
CREATE MATERIALIZED VIEW dept_summary AS
SELECT department, COUNT(*) AS headcount, AVG(salary) AS avg_salary
FROM employees GROUP BY department;

-- Refresh when data changes
REFRESH MATERIALIZED VIEW dept_summary;
```

| | View | Materialized View |
|-|------|-------------------|
| Stores data | No (runs query each time) | Yes (snapshot) |
| Speed | Depends on query | Fast (pre-computed) |
| Freshness | Always current | Stale until refreshed |
| Use case | Logic reuse, security | Reporting, heavy aggregations |

---

## Q8. WHERE vs HAVING

| | WHERE | HAVING |
|-|-------|--------|
| Filters | Individual rows | Aggregated groups |
| Executes | Before GROUP BY | After GROUP BY |
| Use aggregate functions | NO | YES |

```sql
-- WHERE filters raw rows first
-- HAVING filters groups after aggregation

SELECT department, COUNT(*) AS headcount, AVG(salary) AS avg_sal
FROM employees
WHERE salary > 30000              -- exclude rows with salary <= 30000 FIRST
GROUP BY department
HAVING COUNT(*) > 5               -- then only show departments with >5 people
   AND AVG(salary) > 70000;       -- and average salary > 70k
```

**Classic mistake:** Using HAVING when WHERE would work — HAVING is slower because it filters after aggregation.

```sql
-- WRONG (slow): HAVING for row-level filter
SELECT department, COUNT(*)
FROM employees
GROUP BY department
HAVING department = 'Engineering';  -- should be WHERE

-- RIGHT (fast):
SELECT department, COUNT(*)
FROM employees
WHERE department = 'Engineering'    -- filter rows before grouping
GROUP BY department;
```

---

## Q9. All JOIN Types

```
employees (e)          departments (d)
id | name | dept_id    id | name
1  | Alice | 1         1  | Engineering
2  | Bob   | 2         2  | Marketing
3  | Charlie | NULL    3  | HR (no employee)
```

```sql
-- INNER JOIN: only rows with matches on BOTH sides
SELECT e.name, d.name FROM employees e
INNER JOIN departments d ON e.dept_id = d.id;
-- Result: Alice+Engineering, Bob+Marketing

-- LEFT JOIN: all employees, NULL if no matching dept
SELECT e.name, d.name FROM employees e
LEFT JOIN departments d ON e.dept_id = d.id;
-- Result: Alice+Engineering, Bob+Marketing, Charlie+NULL

-- RIGHT JOIN: all departments, NULL if no matching employee
SELECT e.name, d.name FROM employees e
RIGHT JOIN departments d ON e.dept_id = d.id;
-- Result: Alice+Engineering, Bob+Marketing, NULL+HR

-- FULL OUTER JOIN: all rows from both tables
SELECT e.name, d.name FROM employees e
FULL OUTER JOIN departments d ON e.dept_id = d.id;
-- Result: Alice+Engineering, Bob+Marketing, Charlie+NULL, NULL+HR

-- CROSS JOIN: every combination (3 × 3 = 9 rows)
SELECT e.name, d.name FROM employees e CROSS JOIN departments d;

-- SELF JOIN: table joins itself
SELECT e.name AS emp, m.name AS manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.id;
```

---

## Q10. INNER vs LEFT JOIN — When to Use Which

**INNER JOIN** → You only care about rows that have a match on both sides.
```sql
-- "Show me orders WITH a valid customer"
SELECT o.id, c.name FROM orders o
INNER JOIN customers c ON o.customer_id = c.id;
```

**LEFT JOIN** → You want ALL rows from the left table, even if no match exists.
```sql
-- "Show ALL customers, and their orders if any"
SELECT c.name, o.id FROM customers c
LEFT JOIN orders o ON c.id = o.customer_id;

-- Find customers with NO orders (anti-join pattern)
SELECT c.name FROM customers c
LEFT JOIN orders o ON c.id = o.customer_id
WHERE o.id IS NULL;
```

---

## Q11. Subquery Types

### 1. Scalar subquery — returns exactly one value
```sql
SELECT name, salary,
       (SELECT AVG(salary) FROM employees) AS company_avg
FROM employees;
```

### 2. Row subquery — returns one row with multiple columns
```sql
SELECT * FROM employees
WHERE (department, salary) = (SELECT department, MAX(salary) FROM employees WHERE id = 1);
```

### 3. Table subquery (Derived Table) — used in FROM
```sql
SELECT dept, avg_sal FROM (
    SELECT department AS dept, AVG(salary) AS avg_sal
    FROM employees
    GROUP BY department
) AS stats
WHERE avg_sal > 75000;
```

### 4. Correlated subquery — references outer query row by row
```sql
-- Employees earning above their department's average
SELECT name, salary FROM employees e
WHERE salary > (
    SELECT AVG(salary) FROM employees
    WHERE department = e.department   -- uses e from outer query
);
-- Runs once per row of outer query — can be slow on large tables
```

---

## Q12. UNION vs UNION ALL

```sql
-- UNION: combines + removes duplicates (runs DISTINCT internally — slower)
SELECT email FROM customers
UNION
SELECT email FROM newsletter_subscribers;

-- UNION ALL: combines + keeps duplicates (faster)
SELECT email FROM customers
UNION ALL
SELECT email FROM newsletter_subscribers;
```

Rules:
- Both queries must return same number of columns.
- Corresponding columns must have compatible types.
- Column names come from first query.

**Performance:** Always prefer `UNION ALL` unless you specifically need deduplication. `UNION` sorts and deduplicates which is O(n log n).

---

## Q13. Transactions & Isolation Levels

```sql
START TRANSACTION;
    UPDATE wallet SET balance = balance - 100 WHERE user_id = 1;
    INSERT INTO txn_log (user_id, amount, type) VALUES (1, 100, 'DEBIT');
COMMIT;   -- saves both operations together
-- ROLLBACK;  -- undoes both if something fails
```

### Read Phenomena:

| Problem | Description | Example |
|---------|-------------|---------|
| **Dirty Read** | Read uncommitted data from another transaction | T1 reads T2's update before T2 commits; T2 rolls back |
| **Non-Repeatable Read** | Same row read twice gives different values | T1 reads a row; T2 updates it; T1 reads again — different value |
| **Phantom Read** | New rows appear in same query | T1 runs COUNT(*); T2 inserts; T1 runs COUNT(*) again — different count |

### Isolation Levels:

```sql
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;

-- READ UNCOMMITTED: sees dirty reads (almost never used)
-- READ COMMITTED:   no dirty reads (PostgreSQL default)
-- REPEATABLE READ:  no dirty/non-repeatable reads (MySQL InnoDB default)
-- SERIALIZABLE:     fully isolated, no anomalies (slowest)
```

---

## Q14. Window Functions

Window functions perform calculations over a **window of rows** without collapsing them (unlike GROUP BY).

```sql
SELECT
    name,
    department,
    salary,
    -- Rank within department by salary
    ROW_NUMBER()  OVER (PARTITION BY department ORDER BY salary DESC) AS row_num,
    RANK()        OVER (PARTITION BY department ORDER BY salary DESC) AS rank,
    DENSE_RANK()  OVER (PARTITION BY department ORDER BY salary DESC) AS dense_rank,

    -- Compare to prev/next row
    LAG(salary, 1)  OVER (ORDER BY salary) AS prev_salary,
    LEAD(salary, 1) OVER (ORDER BY salary) AS next_salary,

    -- Running total
    SUM(salary) OVER (ORDER BY id ROWS UNBOUNDED PRECEDING) AS running_total,

    -- Percentage of total
    ROUND(salary * 100.0 / SUM(salary) OVER (), 2) AS pct_of_total
FROM employees;
```

**ROW_NUMBER vs RANK vs DENSE_RANK for salaries [90k, 85k, 85k, 80k]:**

| salary | ROW_NUMBER | RANK | DENSE_RANK |
|--------|-----------|------|------------|
| 90000  | 1         | 1    | 1          |
| 85000  | 2         | 2    | 2          |
| 85000  | 3         | 2    | 2          |
| 80000  | 4         | 4    | 3          |

---

## Q15. CTE vs Subquery

**CTE (Common Table Expression):**
```sql
WITH dept_avg AS (
    SELECT department, AVG(salary) AS avg_sal
    FROM employees
    GROUP BY department
)
SELECT e.name, e.salary, d.avg_sal
FROM employees e
JOIN dept_avg d ON e.department = d.department
WHERE e.salary > d.avg_sal;
```

**Equivalent subquery:**
```sql
SELECT e.name, e.salary, d.avg_sal
FROM employees e
JOIN (
    SELECT department, AVG(salary) AS avg_sal
    FROM employees
    GROUP BY department
) d ON e.department = d.department
WHERE e.salary > d.avg_sal;
```

**Advantages of CTE:**
- More readable (especially with multiple subqueries).
- Can be referenced multiple times (subquery would be repeated).
- Enables **recursive queries** (hierarchy traversal).
- Easier to debug step-by-step.

---

## Q16. EXISTS vs IN

```sql
-- IN: evaluates entire subquery result, then checks membership
SELECT name FROM employees
WHERE dept_id IN (SELECT id FROM departments WHERE name = 'Engineering');

-- EXISTS: stops as soon as first match is found
SELECT name FROM employees e
WHERE EXISTS (
    SELECT 1 FROM departments d
    WHERE d.id = e.dept_id AND d.name = 'Engineering'
);
```

| Scenario | Prefer |
|----------|--------|
| Small list | `IN` |
| Large subquery | `EXISTS` (short-circuits) |
| NULL in subquery | `EXISTS` (safer — `IN (NULL, ...)` gives unexpected results) |
| Correlated check | `EXISTS` |

```sql
-- NULL trap with IN:
SELECT * FROM employees WHERE dept_id NOT IN (1, 2, NULL);
-- Returns NO rows! Because NULL comparison is always UNKNOWN.

-- EXISTS handles it correctly:
SELECT * FROM employees e
WHERE NOT EXISTS (
    SELECT 1 FROM departments d WHERE d.id = e.dept_id AND d.id IN (1, 2)
);
```

---

## Q17. Deadlocks

A **deadlock** occurs when two transactions each hold a lock the other needs, and both are waiting forever.

```
T1: LOCK row A → waits for row B
T2: LOCK row B → waits for row A
→ Both wait forever → DB detects and kills one
```

**Prevention:**
```sql
-- Always acquire locks in the same order
-- T1 and T2 should both lock row A first, then row B

-- Use short transactions
-- Use SELECT ... FOR UPDATE only when needed
-- Use appropriate isolation level
```

```sql
-- SELECT FOR UPDATE: locks selected rows for update
START TRANSACTION;
SELECT * FROM inventory WHERE product_id = 1 FOR UPDATE;  -- locks row
UPDATE inventory SET quantity = quantity - 1 WHERE product_id = 1;
COMMIT;
```

---

## Q18. Stored Procedures vs Functions

```sql
-- PROCEDURE: executes logic, doesn't have to return a value
DELIMITER $$
CREATE PROCEDURE give_raise(IN emp_id INT, IN pct DECIMAL(5,2))
BEGIN
    UPDATE employees
    SET salary = salary * (1 + pct/100)
    WHERE id = emp_id;
END$$
DELIMITER ;

CALL give_raise(1, 10);   -- give employee 1 a 10% raise

-- FUNCTION: must return a value, used inside SQL expressions
DELIMITER $$
CREATE FUNCTION full_name(first VARCHAR(50), last VARCHAR(50))
RETURNS VARCHAR(100)
DETERMINISTIC
BEGIN
    RETURN CONCAT(first, ' ', last);
END$$
DELIMITER ;

SELECT full_name(first_name, last_name) FROM employees;
```

| | Procedure | Function |
|-|-----------|----------|
| Returns | Optional (OUT params) | Must return a value |
| Use in SELECT | No | Yes |
| Can have DML | Yes | Limited (depends on DB) |
| Call syntax | `CALL proc()` | `SELECT func()` |
| Exception handling | Yes | Limited |

---

## Q19. Denormalization

**Denormalization** = intentionally adding redundancy to improve **read performance**.

When to denormalize:
- Heavy read-heavy systems (analytics, reporting dashboards).
- You've profiled and joins are the bottleneck.
- Data rarely changes.

```sql
-- Normalized: need JOIN to get customer name for each order
SELECT o.id, c.name FROM orders o JOIN customers c ON o.customer_id = c.id;

-- Denormalized: store customer_name directly in orders table
-- Faster reads, but if customer renames → must update orders table too
SELECT id, customer_name FROM orders;
```

**Trade-off:** Faster reads ↔ write complexity + storage + data inconsistency risk.

---

## Q20. Triggers

A trigger automatically executes SQL in response to an event (INSERT/UPDATE/DELETE).

```sql
-- Audit log: record every salary change
CREATE TRIGGER trg_salary_audit
AFTER UPDATE ON employees
FOR EACH ROW
BEGIN
    IF OLD.salary != NEW.salary THEN
        INSERT INTO audit_log (table_name, record_id, field, old_val, new_val, changed_at)
        VALUES ('employees', NEW.id, 'salary', OLD.salary, NEW.salary, NOW());
    END IF;
END;
```

**Trigger types:**
- `BEFORE INSERT` — validate/modify data before inserting
- `AFTER INSERT` — actions after insert (notifications, audit)
- `BEFORE UPDATE` / `AFTER UPDATE`
- `BEFORE DELETE` / `AFTER DELETE`

**Caution:** Triggers are invisible logic — hard to debug, can cause unexpected behavior. Use judiciously.

---

---

# Write-the-Query Questions

---

## Q21. 2nd Highest Salary

```sql
-- Method 1: LIMIT with OFFSET
SELECT DISTINCT salary
FROM employees
ORDER BY salary DESC
LIMIT 1 OFFSET 1;

-- Method 2: Subquery
SELECT MAX(salary) AS second_highest
FROM employees
WHERE salary < (SELECT MAX(salary) FROM employees);

-- Method 3: DENSE_RANK (most robust — handles ties)
SELECT salary
FROM (
    SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk
    FROM employees
) ranked
WHERE rnk = 2;
```

**Why DENSE_RANK is best:** If two people share the top salary, Method 1 & 2 might give wrong results. DENSE_RANK correctly gives rank 2 to the next distinct salary.

---

## Q22. Nth Highest Salary (Generic)

```sql
-- Using DENSE_RANK — works for any N
-- Replace 3 with N for 3rd highest
SELECT salary
FROM (
    SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk
    FROM employees
) ranked
WHERE rnk = 3;

-- Using LIMIT OFFSET (simpler but fragile with ties)
SELECT DISTINCT salary
FROM employees
ORDER BY salary DESC
LIMIT 1 OFFSET (N - 1);   -- N=3 → OFFSET 2
```

---

## Q23. Employees Earning More Than Their Manager

```sql
-- Self join: employee table joined with itself
SELECT e.name AS employee, e.salary AS emp_salary,
       m.name AS manager,  m.salary AS mgr_salary
FROM employees e
JOIN employees m ON e.manager_id = m.id
WHERE e.salary > m.salary;
```

---

## Q24. Find Duplicate Rows

```sql
-- Find duplicates on email column
SELECT email, COUNT(*) AS cnt
FROM users
GROUP BY email
HAVING COUNT(*) > 1;

-- Find full duplicate rows
SELECT name, email, COUNT(*) AS cnt
FROM users
GROUP BY name, email
HAVING COUNT(*) > 1;

-- See all duplicate rows (not just the count)
SELECT *
FROM users
WHERE email IN (
    SELECT email FROM users
    GROUP BY email
    HAVING COUNT(*) > 1
);
```

---

## Q25. Delete Duplicate Rows, Keep One

```sql
-- Keep the row with smallest id, delete the rest
-- MySQL approach using ROW_NUMBER
DELETE FROM users
WHERE id NOT IN (
    SELECT min_id FROM (
        SELECT MIN(id) AS min_id
        FROM users
        GROUP BY email
    ) AS keep
);

-- Using CTE (PostgreSQL / SQL Server)
WITH ranked AS (
    SELECT id,
           ROW_NUMBER() OVER (PARTITION BY email ORDER BY id) AS rn
    FROM users
)
DELETE FROM users
WHERE id IN (SELECT id FROM ranked WHERE rn > 1);
```

---

## Q26. Department-wise Highest Salary

```sql
-- Using GROUP BY
SELECT department, MAX(salary) AS max_salary
FROM employees
GROUP BY department;

-- Show employee name + their salary (not just the max value)
SELECT e.name, e.department, e.salary
FROM employees e
JOIN (
    SELECT department, MAX(salary) AS max_sal
    FROM employees
    GROUP BY department
) dept_max ON e.department = dept_max.department
          AND e.salary = dept_max.max_sal;

-- Cleaner with window function
SELECT name, department, salary
FROM (
    SELECT name, department, salary,
           RANK() OVER (PARTITION BY department ORDER BY salary DESC) AS rnk
    FROM employees
) ranked
WHERE rnk = 1;
```

---

## Q27. Running Total / Cumulative Sum

```sql
SELECT
    id,
    name,
    salary,
    SUM(salary) OVER (ORDER BY id ROWS UNBOUNDED PRECEDING) AS running_total
FROM employees;

-- Running total per department (reset for each dept)
SELECT
    name, department, salary,
    SUM(salary) OVER (
        PARTITION BY department
        ORDER BY id
        ROWS UNBOUNDED PRECEDING
    ) AS dept_running_total
FROM employees;
```

---

## Q28. Month-over-Month Growth

```sql
-- Sample: monthly_revenue(month DATE, revenue DECIMAL)

SELECT
    month,
    revenue,
    LAG(revenue) OVER (ORDER BY month)      AS prev_month_revenue,
    revenue - LAG(revenue) OVER (ORDER BY month) AS abs_change,
    ROUND(
        (revenue - LAG(revenue) OVER (ORDER BY month))
        * 100.0
        / LAG(revenue) OVER (ORDER BY month),
        2
    ) AS pct_change
FROM monthly_revenue
ORDER BY month;
```

---

## Q29. Customers Who Bought ALL Products

```sql
-- Find customers who have purchased every product in the products table

SELECT customer_id
FROM orders
GROUP BY customer_id
HAVING COUNT(DISTINCT product_id) = (SELECT COUNT(*) FROM products);
```

**Logic:** Group orders by customer, count distinct products they bought. If it equals the total number of products — they bought everything.

---

## Q30. Top N Per Group (Top 3 Salaries Per Department)

```sql
SELECT name, department, salary
FROM (
    SELECT name, department, salary,
           DENSE_RANK() OVER (PARTITION BY department ORDER BY salary DESC) AS rnk
    FROM employees
) ranked
WHERE rnk <= 3;
```

---

## Q31. Pivot Rows to Columns

Problem: Turn this:
```
dept        | month | sales
Engineering | Jan   | 100
Engineering | Feb   | 150
Marketing   | Jan   | 80
Marketing   | Feb   | 90
```
Into:
```
dept        | Jan | Feb
Engineering | 100 | 150
Marketing   | 80  | 90
```

```sql
SELECT
    dept,
    SUM(CASE WHEN month = 'Jan' THEN sales ELSE 0 END) AS Jan,
    SUM(CASE WHEN month = 'Feb' THEN sales ELSE 0 END) AS Feb
FROM sales_data
GROUP BY dept;
```

---

## Q32. Employees With No Orders (Anti-Join)

```sql
-- Method 1: LEFT JOIN + IS NULL (most common)
SELECT e.id, e.name
FROM employees e
LEFT JOIN orders o ON e.id = o.employee_id
WHERE o.id IS NULL;

-- Method 2: NOT EXISTS
SELECT id, name FROM employees e
WHERE NOT EXISTS (
    SELECT 1 FROM orders o WHERE o.employee_id = e.id
);

-- Method 3: NOT IN (risky if NULLs exist in orders)
SELECT id, name FROM employees
WHERE id NOT IN (SELECT employee_id FROM orders WHERE employee_id IS NOT NULL);
```

**Best choice:** LEFT JOIN + IS NULL or NOT EXISTS. Avoid NOT IN when NULLs may be present.

---

## Q33. Consecutive Days Login Streak

Problem: Find the maximum consecutive login streak for each user.

```sql
-- logins(user_id, login_date)

WITH numbered AS (
    SELECT
        user_id,
        login_date,
        -- Subtract row_number from date: same group if consecutive
        DATE_SUB(login_date, INTERVAL ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY login_date) DAY) AS grp
    FROM (
        SELECT DISTINCT user_id, login_date FROM logins  -- remove same-day duplicates
    ) deduped
),
streaks AS (
    SELECT user_id, grp, COUNT(*) AS streak_len
    FROM numbered
    GROUP BY user_id, grp
)
SELECT user_id, MAX(streak_len) AS max_streak
FROM streaks
GROUP BY user_id;
```

**Key insight:** If you subtract the row number (within user, ordered by date) from the login date, all dates in a consecutive sequence will map to the same "group date". Then just count the group size.

---

## Q34. Median Salary

```sql
-- MySQL (no built-in MEDIAN)
SELECT AVG(salary) AS median
FROM (
    SELECT salary,
           ROW_NUMBER() OVER (ORDER BY salary)     AS rn,
           COUNT(*) OVER ()                         AS total
    FROM employees
) ranked
WHERE rn IN (FLOOR((total + 1) / 2), CEIL((total + 1) / 2));

-- PostgreSQL has PERCENTILE_CONT
SELECT PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY salary) AS median
FROM employees;
```

---

## Q35. Find Gaps in Sequential IDs

Problem: Find missing IDs between min and max in a table.

```sql
-- Find all gaps in IDs
SELECT t1.id + 1 AS gap_start
FROM orders t1
LEFT JOIN orders t2 ON t2.id = t1.id + 1
WHERE t2.id IS NULL
  AND t1.id < (SELECT MAX(id) FROM orders)
ORDER BY gap_start;

-- PostgreSQL using generate_series
SELECT id AS missing_id
FROM generate_series(
    (SELECT MIN(id) FROM orders),
    (SELECT MAX(id) FROM orders)
) AS id
WHERE id NOT IN (SELECT id FROM orders);
```

---

## Quick Reference: Common Interview Patterns

### Pattern 1: "Find X per group" → GROUP BY + aggregate
```sql
SELECT department, MAX(salary) FROM employees GROUP BY department;
```

### Pattern 2: "Top N per group" → Window function + filter
```sql
SELECT * FROM (
    SELECT *, ROW_NUMBER() OVER (PARTITION BY dept ORDER BY salary DESC) AS rn
    FROM employees
) t WHERE rn <= 3;
```

### Pattern 3: "Compare to own group average" → Correlated subquery or window
```sql
SELECT name FROM employees e
WHERE salary > (SELECT AVG(salary) FROM employees WHERE department = e.department);
```

### Pattern 4: "Rows with no match" → LEFT JOIN + IS NULL, or NOT EXISTS
```sql
SELECT a.* FROM table_a a LEFT JOIN table_b b ON a.id = b.a_id WHERE b.id IS NULL;
```

### Pattern 5: "Running total / cumulative" → SUM() OVER (ORDER BY ... ROWS UNBOUNDED PRECEDING)
```sql
SELECT id, SUM(amount) OVER (ORDER BY id ROWS UNBOUNDED PRECEDING) FROM transactions;
```

### Pattern 6: "Month-over-month / row comparison" → LAG / LEAD
```sql
SELECT month, revenue, LAG(revenue) OVER (ORDER BY month) AS prev FROM monthly;
```

### Pattern 7: "Consecutive X" → row_number subtraction trick
```sql
DATE_SUB(date, INTERVAL ROW_NUMBER() OVER (PARTITION BY user ORDER BY date) DAY) AS grp
```

### Pattern 8: "Duplicates" → GROUP BY + HAVING COUNT > 1
```sql
SELECT email, COUNT(*) FROM users GROUP BY email HAVING COUNT(*) > 1;
```

---

## SQL Execution Order (Must Know)

```
1. FROM          -- load the table(s)
2. JOIN          -- combine tables
3. WHERE         -- filter individual rows
4. GROUP BY      -- group rows
5. HAVING        -- filter groups
6. SELECT        -- pick columns, evaluate expressions
7. DISTINCT      -- remove duplicates
8. ORDER BY      -- sort
9. LIMIT/OFFSET  -- paginate
```

> This is why you can't use a SELECT alias in WHERE — WHERE executes before SELECT.

```sql
-- This FAILS: 'emp_sal' doesn't exist yet when WHERE runs
SELECT salary AS emp_sal FROM employees WHERE emp_sal > 50000;  -- ERROR

-- This WORKS: ORDER BY runs after SELECT, so alias is available
SELECT salary AS emp_sal FROM employees ORDER BY emp_sal DESC;  -- OK
```

---

*End of SQL Interview Questions Guide*
