[⬅ Back to all notes](../../README.md)

> 📄 PDF version: [DBMS and SQL - Complete Interview Notes.pdf](<DBMS and SQL - Complete Interview Notes.pdf>)

> 📘 It also has a **📘 Additions** section at the end covering the remaining concepts from the MCQ-practice notes.

> ➕ This README also contains extra sections not in the PDF: a **🧩 Visual Guide** (architecture diagrams) and **➕ Gaps Filled** (seniors' interview questions that were missing), at the end of the page.

# DBMS and SQL: Complete Interview Notes

*Taught from zero to advanced, like a semester course. DBMS and SQL appear in almost every interview (Oracle, SAP, Apple, MathWorks, Atlassian, Flipkart, FinBox, Navi), so expect both **theory** (normalization, ACID, indexing, CAP) and **hands-on SQL** (second-highest salary, joins, window functions). The last units contain the **PYQs with model answers** and **extra expected questions**.*

**How to use:** read in order; **type every SQL query** into MySQL/PostgreSQL (or an online editor) against the sample tables in Unit 4. Each unit ends with a "Say it in the interview" line or traps.

### Table of Contents

1. Introduction to DBMS, architecture, data independence
2. ER model and ER-to-relational mapping
3. Relational model, keys, constraints, relational algebra
4. SQL: basics, joins, subqueries
5. SQL: advanced (window functions, CTEs, classic interview queries, views, triggers, procedures)
6. Normalization and functional dependencies
7. Transactions, ACID, schedules, concurrency control, recovery
8. Storage, indexing, B and B+ trees, hashing, query processing
9. NoSQL, CAP theorem, sharding, replication, distributed databases, data warehousing
10. Database design problems (schemas for common interview scenarios)
11. PYQs with model answers
12. More expected questions

## UNIT 1: Introduction to DBMS

### 1.1 Basic terms

- **Data:** raw facts (a name, a number). **Information:** processed data with meaning.
- **Database:** an organized collection of related data. **DBMS (Database Management System):** software that lets you define, store, query, update and secure a database (MySQL, PostgreSQL, Oracle, SQL Server, MongoDB).
- **RDBMS:** a DBMS based on the **relational model** (data in tables with rows and columns, related by keys).

### 1.2 Why not just use files? (File system vs DBMS)

Storing data in plain files causes:

1. **Data redundancy and inconsistency:** the same data duplicated in many files and getting out of sync.
2. **Difficulty accessing data:** every new question needs a new program.
3. **Data isolation:** data scattered in different formats.
4. **Integrity problems:** rules (balance ≥ 0) buried in application code.
5. **Atomicity problems:** a crash in the middle of a money transfer leaves half-done updates.
6. **Concurrent access anomalies:** two users updating the same record simultaneously.
7. **Security problems:** hard to give different users different access.

A DBMS solves these with a central schema, declarative constraints, **transactions**, concurrency control, authorization and a query language (SQL).

|  | File system | DBMS |
|---|---|---|
| Redundancy | High | Controlled |
| Query | Write a program | SQL |
| Concurrency | Not handled | Handled (locks/MVCC) |
| Crash recovery | None | Logging and recovery |
| Security | OS-level only | Fine-grained |
| Data independence | No | Yes |

### 1.3 Three-schema (three-level) architecture

```
Users / applications
+----------------------------------------------+
| EXTERNAL level (views): what each user sees  |   View 1   View 2   View 3 +----------------------------------------------+
        | external/conceptual mapping +----------------------------------------------+
| CONCEPTUAL (logical) level: the whole DB     |   tables, relationships, constraints
+----------------------------------------------+
        | conceptual/internal mapping +----------------------------------------------+
| INTERNAL (physical) level: how it is stored  |   files, pages, indexes, B+ trees
+----------------------------------------------+
```

- **Schema:** the structure/design of the database (rarely changes). **Instance:** the data currently in it (changes constantly).
- **Physical data independence:** you can change storage details (add an index, change file organization) **without changing** the logical schema or applications.
- **Logical data independence:** you can change the logical schema (add a column) **without changing** external views/applications. Harder to achieve.

### 1.4 Components of a DBMS

- **Query processor:** parser → optimizer → execution engine.
- **Storage manager:** buffer manager (caches disk pages in RAM), file manager, index manager.
- **Transaction manager:** concurrency control and recovery (log manager).
- **Catalog / data dictionary:** metadata about tables, columns, indexes.

### 1.5 SQL sub-languages

| Sub-language | Statements | Purpose |
|---|---|---|
| DDL (Data Definition) | CREATE , ALTER , DROP , TRUNCATE , RENAME | Define/modify structure. Auto-commits in most systems. |
| DML (Data Manipulation) | INSERT , UPDATE , DELETE (and SELECT in many texts) | Change the data. Can be rolled back. |

| Sub-language |  | Statements |  | Purpose |  |
|---|---|---|---|---|---|
| DQL (Query) |  | SELECT |  | Read data |  |
| DCL (Data Control) |  | GRANT , REVOKE |  | Permissions |  |
| TCL (Transaction Control) |  | COMMIT , ROLLBACK , SAVEPOINT , SET TRANSACTION |  | Manage transactions |  |
| 1.6 Application architectures 1-tier: the DB and app on the same machine. 2-tier: client talks directly to the DB. 3-tier: client → application server → database (the standard for the web; better security, scalability). Say it in the interview: "A DBMS provides an organized, consistent, secure and concurrent way to store and query data, with ACID transactions and data independence, which a plain file system cannot." |  |  |  |  |  |
| UNIT 2: The Entity–Relationship (ER) Model 2.1 Building blocks |  |  |  |  |  |
| Concept | Meaning |  | Diagram symbol |  | Example |
| Entity | A real-world object distinguishable from others |  | Rectangle |  | Student, Book |
| Entity set | A collection of similar entities |  |  |  | all students |
| Attribute | A property of an entity |  | Ellipse |  | name, age |
| Relationship | An association among entities |  | Diamond |  | Student borrows Book |
| Weak entity | Cannot be identified by its own attributes; depends on an owner entity |  | Double rectangle |  | Dependent of Employee, Room of Building |

**Attribute types:**

- **Simple vs composite:** `age` (simple), `name` = (first, last) (composite).
- **Single-valued vs multi-valued:** `date_of_birth` vs `phone_numbers` (double ellipse).
- **Stored vs derived:** `date_of_birth` stored, `age` derived (dashed ellipse).
- **Key attribute:** uniquely identifies an entity (underlined).
- **NULL:** unknown/not applicable.

### 2.2 Relationships

**Degree:** unary (self), binary, ternary.

**Cardinality (mapping constraint):**

- **1:1** (one person has one passport)
- **1:N** (one department has many employees)
- **M:N** (students enrol in courses, many-to-many)

**Participation constraint:**

- **Total** (double line): every entity in the set must participate (every employee must belong to a department).
- **Partial** (single line): participation is optional.

**Weak entity** has a **partial key (discriminator)**; its full key = owner's key + partial key. It has a total participation in its identifying relationship.

### 2.3 Extended ER: generalization, specialization, aggregation

- **Specialization (top-down):** split an entity into sub-entities (Employee → Manager, Engineer). **Generalization (bottom-up):** merge similar entities into a super-entity. Modelled with an **ISA** triangle. Constraints: *disjoint/overlapping*, *total/partial*.
- **Aggregation:** treat a relationship as an entity so another relationship can involve it.

### 2.4 Converting ER to tables (relational mapping rules)

1. **Strong entity → table**; attributes → columns; key → primary key. **Composite** attribute → its simple components. **Multi-valued** attribute → a **separate table** (with a foreign key to the entity).
2. **Weak entity → table** including the owner's PK as a foreign key; PK = (owner PK + partial key).
3. **1:1 relationship:** put the FK on either side (prefer the side with total participation), or merge the tables.
4. **1:N relationship:** put the **FK on the "many" side**.
5. **M:N relationship → a new junction (associative) table** with the PKs of both entities as FKs (composite PK) plus any relationship attributes.
6. **Specialization:** one table per entity (child holds PK = parent's PK), or a single table with a type column.

### 2.4.1 Worked example: Library Management System (asked at Oracle)

**Requirements:** members borrow books; books have authors, publishers and categories; fines for late returns; history of borrowing.

**Entities and attributes:** `Member(member_id PK, name, email, phone, join_date)`, `Book(isbn PK, title, publisher, year, edition)`, `BookCopy(copy_id PK, isbn FK, shelf, status)`, `Author(author_id PK, name)`, `Category(category_id PK, name)`, `Librarian(staff_id PK, name)`.

**Relationships:** Author **M:N** Book (`Book_Author`), Book **M:N** Category, Book **1:N** BookCopy, Member **M:N** BookCopy through **Loan** (`loan_id, member_id, copy_id, issue_date, due_date, return_date, fine`), `Payment/Fine` linked to Loan, Member **1:N** Reservation.

```
Author --< Book_Author >-- Book --< BookCopy >-- Loan --> Member
                           |                       |
                        Category               Fine/Payment
```

**Tables (DDL sketch):**

```cpp
CREATE TABLE member (member_id INT PRIMARY KEY AUTO_INCREMENT, name VARCHAR(100) NOT NULL,
                     email VARCHAR(100) UNIQUE, join_date DATE DEFAULT
(CURRENT_DATE));
CREATE TABLE book   (isbn CHAR(13) PRIMARY KEY, title VARCHAR(200) NOT NULL, publisher VARCHAR(100), year INT);
CREATE TABLE book_copy (copy_id INT PRIMARY KEY AUTO_INCREMENT, isbn CHAR(13) NOT NULL,
                     status ENUM('AVAILABLE','ISSUED','LOST') DEFAULT 'AVAILABLE',
                     FOREIGN KEY (isbn) REFERENCES book(isbn));
CREATE TABLE loan   (loan_id INT PRIMARY KEY AUTO_INCREMENT, member_id INT NOT NULL, copy_id INT NOT NULL,
                     issue_date DATE NOT NULL, due_date DATE NOT NULL, return_date DATE, fine DECIMAL(8,2) DEFAULT 0,
                     FOREIGN KEY (member_id) REFERENCES member(member_id),
                     FOREIGN KEY (copy_id)   REFERENCES book_copy(copy_id));
CREATE INDEX idx_loan_member ON loan(member_id);
```

When you explain: state assumptions (one copy per physical book; the ISBN identifies a title, not a copy), add the "history" and "late fee" features by extending `Loan`, mention indexes and constraints.

## UNIT 3: Relational Model, Keys, Constraints, Relational Algebra

### 3.1 Terminology

| Formal | Informal |
|---|---|
| Relation | Table |
| Tuple | Row / record |
| Attribute | Column / field |
| Domain | Set of allowed values of a column |
| Degree | Number of attributes (columns) |
| Cardinality | Number of tuples (rows) |
| Schema | Student(roll_no, name, dept_id) |

Properties: no duplicate tuples (a relation is a **set**), order of rows/columns doesn't matter, each attribute value is **atomic** (1NF).

### 3.2 Keys (VERY commonly asked)

Use the table `Student(roll_no, email, name, phone, dept_id)`.

| Key | Definition | Example |
|---|---|---|
| Super key | Any set of attributes that uniquely identifies a row (may contain extra attributes) | {roll_no} , {roll_no, name} , {email, phone} |
| Candidate key | A minimal super key (no proper subset is still a super key) | {roll_no} , {email} |
| Primary key | The candidate key chosen to identify rows: unique and NOT NULL; only one per table | roll_no |
| Alternate key | Candidate keys not chosen as the primary key | email |
| Unique key | Enforces uniqueness; allows NULL (one or more, depending on the DBMS); many per table | email |
| Composite key | A key made of two or more attributes | (student_id, course_id) in Enrolment |
| Foreign key | An attribute that references the primary (or unique) key of another table, enforcing referential integrity | dept_id → Department(dept_id) |
| Surrogate key | An artificial key (auto-increment id, UUID) with no business meaning | id |
| Natural key | A real-world attribute used as the key | email , isbn |

**Candidate key vs primary key (asked at Apple):** a table may have **several candidate keys**; the **primary key is the one candidate key you pick** as the main identifier. Every primary key is a candidate key, but not every candidate key is the primary key. The PK cannot be NULL; the remaining candidates are alternate keys (usually `UNIQUE NOT NULL`).

**Primary key vs unique key:** PK: one per table, no NULLs, usually creates a clustered index (in InnoDB/SQL Server). Unique: multiple per table, NULLs allowed.

**Number of super keys:** if a relation has `n` attributes and a single candidate key of 1 attribute, the number of super keys is `2^(n-1)`.

### 3.3 Integrity constraints

| Constraint | Meaning |
|---|---|
| Domain | Values must belong to the column's type/range ( CHECK (age >= 18) ) |
| Entity integrity | The primary key can't be NULL (nor duplicate) |
| Referential integrity | A foreign key must match an existing primary key value in the parent table, or be NULL |
| Key | No two rows have the same key value |
| NOT NULL , UNIQUE , CHECK , DEFAULT | Column-level rules |

**Foreign key actions** on `DELETE` / `UPDATE` of the parent row:

- `RESTRICT` / `NO ACTION`: refuse the change if children exist (default).
- `CASCADE`: apply the delete/update to child rows too.
- `SET NULL`: set the FK in children to NULL. `SET DEFAULT`.

```
FOREIGN KEY (dept_id) REFERENCES department(dept_id) ON DELETE SET NULL ON UPDATE CASCADE
```

### 3.4 Relational algebra (the theory behind SQL)

| Operator | Symbol | SQL equivalent |
|---|---|---|
| Selection | σ (sigma) | WHERE |
| Projection | π (pi) | SELECT col1, col2 (with DISTINCT ) |
| Union / Intersection / Difference | ∪, ∩, − | UNION , INTERSECT , EXCEPT/MINUS (union-compatible relations) |
| Cartesian product | × | CROSS JOIN |
| Rename | ρ | AS |
| Natural/Theta join | ⋈ | JOIN ... ON |
| Division | ÷ | "for all" queries (students who took all courses) |

Example: πname(σdept_id=10(Employee)) = `SELECT name FROM Employee WHERE dept_id = 10;`.

### 3.5 NULL and three-valued logic

NULL means *unknown/missing*, not zero or empty string. Comparisons with NULL yield **UNKNOWN**, not TRUE/FALSE: `NULL = NULL` is UNKNOWN. Use `IS NULL` / `IS NOT NULL`. `COUNT(*)` counts rows; `COUNT(col)` ignores NULLs; `SUM/AVG` ignore NULLs. `WHERE` keeps only rows where the condition is TRUE. `NOT IN` with a NULL in the list returns no rows (a classic trap).

## UNIT 4: SQL Basics, Joins, Subqueries

### 4.0 Sample data used throughout (type this in!)

```cpp
CREATE TABLE department (dept_id INT PRIMARY KEY, dept_name VARCHAR(30));
CREATE TABLE employee (
  emp_id INT PRIMARY KEY, name VARCHAR(30), salary INT,
  dept_id INT, manager_id INT,
  FOREIGN KEY (dept_id) REFERENCES department(dept_id));

INSERT INTO department VALUES (10,'Engineering'),(20,'Sales'),(30,'HR'), (40,'Legal');
INSERT INTO employee VALUES
 (1,'Asha',  90000, 10, NULL),
 (2,'Bala',  70000, 10, 1),
 (3,'Chitra',70000, 10, 1),
 (4,'Dev',   50000, 20, 1),
 (5,'Esha',  60000, 20, 4),
 (6,'Farid', 40000, 30, 1),
```

| emp_id | name | salary | dept_id | manager_id |
|---|---|---|---|---|
| 1 | Asha | 90000 | 10 | NULL |
| 2 | Bala | 70000 | 10 | 1 |
| 3 | Chitra | 70000 | 10 | 1 |
| 4 | Dev | 50000 | 20 | 1 |
| 5 | Esha | 60000 | 20 | 4 |
| 6 | Farid | 40000 | 30 | 1 |
| 7 | Gita | NULL | NULL | 4 |

### 4.1 DDL and DML

```cpp
CREATE TABLE student (
    roll_no INT PRIMARY KEY,
    name    VARCHAR(50) NOT NULL,
    email   VARCHAR(100) UNIQUE,
    age     INT CHECK (age >= 17),
    dept_id INT DEFAULT 10,
    CONSTRAINT fk_dept FOREIGN KEY (dept_id) REFERENCES department(dept_id));

ALTER TABLE student ADD COLUMN cgpa DECIMAL(3,2);
ALTER TABLE student DROP COLUMN age;
ALTER TABLE student MODIFY name VARCHAR(80);      -- MySQL (PostgreSQL: ALTER COLUMN ... TYPE)

INSERT INTO department VALUES (50, 'Finance');
```

#### DELETE vs TRUNCATE vs DROP (asked often)

|  | DELETE | TRUNCATE | DROP |
|---|---|---|---|
| Type | DML | DDL | DDL |
| Removes | Chosen rows ( WHERE ) or all | All rows, keeps the structure | Table structure + data + indexes |
| WHERE allowed | Yes | No | No |
| Rollback | Yes (logged row by row) | Usually no (MySQL/Oracle auto-commit; PostgreSQL/SQL Server can roll back) | No |
| Triggers fire | Yes | No | No |
| Speed | Slower | Fast (deallocates pages) | Fast |
| Resets auto-increment | No | Yes | n/a |

`BY`).

#### WHERE vs HAVING (asked at Oracle)

- **WHERE** filters **individual rows before** grouping; can't contain aggregates.
- **HAVING** filters **groups after** aggregation; can contain aggregate functions.

```sql
SELECT dept_id, AVG(salary) AS avg_sal
FROM employee
WHERE salary IS NOT NULL            -- row filter first
GROUP BY dept_id
HAVING AVG(salary) > 55000;         -- group filter
```

### 4.3 Filtering, sorting, limiting

```cpp
SELECT * FROM employee WHERE salary BETWEEN 50000 AND 70000;     -- inclusive
SELECT * FROM employee WHERE dept_id IN (10, 20);
SELECT * FROM employee WHERE name LIKE 'A%';   -- % any string, _ any one char
SELECT * FROM employee WHERE salary IS NULL;
SELECT COALESCE(salary, 0) FROM employee;       -- replace NULL
SELECT * FROM employee ORDER BY salary DESC, name ASC;
SELECT * FROM employee ORDER BY salary DESC LIMIT 3;            -- top 3 (MySQL/PostgreSQL)
SELECT * FROM employee ORDER BY salary DESC LIMIT 3 OFFSET 3;   -- pagination: page 2
-- SQL Server: SELECT TOP 3 ...    Oracle 12c+: FETCH FIRST 3 ROWS ONLY
```

`ORDER BY` sorts NULLs first or last depending on the DBMS. **Without `ORDER BY` there is no guaranteed row order.**

### 4.4 Aggregates and GROUP BY

`COUNT`, `SUM`, `AVG`, `MIN`, `MAX` (and `GROUP_CONCAT` / `STRING_AGG`). Every non-aggregated column in `SELECT` must appear in `GROUP BY`.

```cpp
SELECT dept_id, COUNT(*) AS headcount, MAX(salary) AS top_pay, SUM(salary) AS payroll
FROM employee GROUP BY dept_id;

SELECT COUNT(*), COUNT(salary), COUNT(DISTINCT dept_id) FROM employee;   --
```

### 4.5 Joins (draw the Venn diagrams in the interview)

```
INNER JOIN        LEFT JOIN        RIGHT JOIN       FULL OUTER JOIN
   (A∩B)        (all A + match)  (all B + match)   (all A + all B)
```

| Join | Returns |
|---|---|
| INNER JOIN | Only rows with a match in both tables |
| LEFT (OUTER) JOIN | All rows of the left + matches from the right (NULL if none) |
| RIGHT (OUTER) JOIN | All rows of the right + matches from the left |
| FULL (OUTER) JOIN | All rows from both (MySQL: emulate with LEFT UNION RIGHT ) |
| CROSS JOIN | Cartesian product (m × n rows) |
| SELF JOIN | A table joined with itself (aliases required) |
| NATURAL JOIN | Joins on all same-named columns (risky; avoid) |

```cpp
-- INNER: employees with a department (Gita excluded)
SELECT e.name, d.dept_name FROM employee e JOIN department d ON e.dept_id = d.dept_id;

-- LEFT: all employees, department may be NULL (Gita included)
SELECT e.name, d.dept_name FROM employee e LEFT JOIN department d ON
e.dept_id = d.dept_id;

-- Departments with NO employees (anti-join): Legal
SELECT d.dept_name FROM department d LEFT JOIN employee e ON d.dept_id = e.dept_id WHERE e.emp_id IS NULL;

-- SELF JOIN: each employee with the manager's name
SELECT e.name AS employee, m.name AS manager
FROM employee e LEFT JOIN employee m ON e.manager_id = m.emp_id;
```

**Trap:** for a `LEFT JOIN`, a filter on the **right** table in `WHERE` turns it into an inner join; put such conditions in the `ON` clause.

### 4.6 Set operations

- `UNION` (removes duplicates, sorts/dedups: slower) vs `UNION ALL` (keeps duplicates: faster). `INTERSECT`, `EXCEPT` (`MINUS` in Oracle). Both queries need the same number and compatible types of columns.

### 4.7 Subqueries

A query nested inside another.

```cpp
-- scalar subquery: above the company average
SELECT name FROM employee WHERE salary > (SELECT AVG(salary) FROM employee);

-- IN: employees in departments located ... (list)
SELECT name FROM employee WHERE dept_id IN (SELECT dept_id FROM department
WHERE dept_name IN ('Sales','HR'));

-- EXISTS: departments that have at least one employee
SELECT d.dept_name FROM department d WHERE EXISTS (SELECT 1 FROM employee e
WHERE e.dept_id = d.dept_id);

-- CORRELATED subquery: references the outer row; runs once per outer row
-- employees earning more than the average of THEIR OWN department
SELECT e.name, e.salary FROM employee e
WHERE e.salary > (SELECT AVG(salary) FROM employee WHERE dept_id = e.dept_id);
```

**`IN` vs `EXISTS`:** `EXISTS` stops at the first match and handles NULLs safely; it is often faster for large outer / small correlated inner sets. `IN` is simple for small lists. **`NOT IN` returns nothing if the subquery produces a NULL**: prefer `NOT EXISTS`.

**JOIN vs subquery:** a join combines columns from both tables; a subquery is better when you only need a filter or a single value; optimizers often rewrite one into the other.

*(Document continues: Unit 5 Advanced SQL onward.)*

## UNIT 5: Advanced SQL

(All examples use the `employee` and `department` tables from Unit 4.0.)

### 5.1 Window functions (asked at Atlassian, Oracle, Flipkart)

A **window function** computes a value **for each row using a set of related rows (the window) without collapsing rows** (unlike `GROUP BY`, which returns one row per group).

```
function() OVER ( [PARTITION BY col, ...]  [ORDER BY col, ...]  [frame] )
```

- `PARTITION BY`: splits rows into groups (like GROUP BY but rows stay).
- `ORDER BY`: orders rows inside each partition.

**Ranking functions — know the difference with ties:**

```cpp
SELECT name, dept_id, salary,
  ROW_NUMBER() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS rn,
  RANK()       OVER (PARTITION BY dept_id ORDER BY salary DESC) AS rnk,
  DENSE_RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS dense_rnk
FROM employee WHERE dept_id IS NOT NULL;
```

| name | dept | salary | rn | rnk | dense_rnk |
|---|---|---|---|---|---|
| Asha | 10 | 90000 | 1 | 1 | 1 |
| Bala | 10 | 70000 | 2 | 2 | 2 |
| Chitra | 10 | 70000 | 3 | 2 | 2 |
| Esha | 20 | 60000 | 1 | 1 | 1 |

- **`ROW_NUMBER`** : unique sequence, ties broken arbitrarily (1,2,3).
- **`RANK`** : ties share a rank and **leave gaps** (1,2,2,4).
- **`DENSE_RANK`** : ties share a rank, **no gaps** (1,2,2,3).
- `NTILE(n)`: splits rows into n buckets.

**Value functions:** `LAG(col, n)` (value n rows **before**), `LEAD(col, n)` (n rows **after**), `FIRST_VALUE`, `LAST_VALUE`.

```cpp
-- difference from the previous employee's salary in the same department SELECT name, salary, salary - LAG(salary) OVER (PARTITION BY dept_id ORDER BY
salary) AS diff FROM employee;
```

**Aggregate as window (running totals / moving averages):**

```cpp
SELECT name, salary,
       SUM(salary) OVER (ORDER BY emp_id) AS running_total,
       AVG(salary) OVER (PARTITION BY dept_id) AS dept_avg,        -- no GROUP BY needed, rows are kept
       AVG(salary) OVER (ORDER BY emp_id ROWS BETWEEN 1 PRECEDING AND 1 FOLLOWING) AS moving_avg
FROM employee;
```

Window functions run **after** `WHERE/GROUP BY/HAVING` in logical order, so you can't filter on them directly in `WHERE`: wrap in a subquery/CTE.

### 5.2 Common Table Expressions (CTE)

A named temporary result set (`WITH`) that makes queries readable and reusable.

```cpp
WITH dept_avg AS (
    SELECT dept_id, AVG(salary) AS avg_sal FROM employee GROUP BY dept_id) SELECT e.name, e.salary, d.avg_sal
FROM employee e JOIN dept_avg d ON e.dept_id = d.dept_id
WHERE e.salary > d.avg_sal;
```

**Recursive CTE** (hierarchies: org chart, categories, bill of materials):

```cpp
WITH RECURSIVE org AS (
    SELECT emp_id, name, manager_id, 1 AS lvl FROM employee WHERE manager_id IS NULL      -- anchor
    UNION ALL
    SELECT e.emp_id, e.name, e.manager_id, o.lvl + 1
    FROM employee e JOIN org o ON e.manager_id = o.emp_id)
-- recursive step
SELECT * FROM org;
```

### 5.3 The classic interview queries (with answers on our sample data)

#### (1) Second highest salary (VERY common)

Salaries: 90000, 70000, 70000, 50000, 60000, 40000, NULL → answer **70000**.

```cpp
-- A) Subquery (works everywhere; returns NULL if none)
SELECT MAX(salary) FROM employee WHERE salary < (SELECT MAX(salary) FROM
employee);

-- B) LIMIT/OFFSET (MySQL/PostgreSQL). DISTINCT handles duplicates; filter NULLs for PostgreSQL.
SELECT DISTINCT salary FROM employee WHERE salary IS NOT NULL ORDER BY salary
DESC LIMIT 1 OFFSET 1;

-- C) DENSE_RANK (best for Nth highest, handles ties)
SELECT salary FROM (SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) r FROM employee WHERE salary IS NOT NULL) t
WHERE r = 2 LIMIT 1;

-- D) Correlated subquery: Nth highest = a salary with exactly N-1 DISTINCT higher salaries
```

**Employee(s) with the second highest salary (names):** `SELECT name FROM employee`

```sql
WHERE salary = (SELECT MAX(salary) FROM employee WHERE salary < (SELECT
```

`MAX(salary) FROM employee));` → Bala, Chitra. **Second highest salary per department:** `DENSE_RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) = 2`.

#### (2) Employee with the highest salary in each department (asked at Oracle)

Expected: Asha (10), Esha (20), Farid (30).

```cpp
-- A) Join with a grouped derived table
SELECT e.name, e.salary, e.dept_id
FROM employee e
JOIN (SELECT dept_id, MAX(salary) AS max_sal FROM employee GROUP BY dept_id) m
  ON e.dept_id = m.dept_id AND e.salary = m.max_sal;

-- B) Correlated subquery
SELECT name, salary, dept_id FROM employee e
WHERE salary = (SELECT MAX(salary) FROM employee WHERE dept_id = e.dept_id);

-- C) Window function (also gives top-N per group)
SELECT name, salary, dept_id FROM (
   SELECT name, salary, dept_id, RANK() OVER (PARTITION BY dept_id ORDER BY
```

**With the department name:** join `department` as well. **Top 2 salaries per department:** `DENSE_RANK() ... WHERE r <= 2`. Ties return all tied employees with `RANK` / `DENSE_RANK`, only one with `ROW_NUMBER`.

#### (3) Employee with the maximum salary, and 2nd maximum (Oracle/Anshi)

```cpp
SELECT name FROM employee WHERE salary = (SELECT MAX(salary) FROM employee);
SELECT name FROM employee ORDER BY salary DESC LIMIT 1;        -- one arbitrary row if tied
```

#### (4) Employees earning more than the average of their department / more than their manager

(See Unit 4.5 and 4.7.)

#### (5) Count employees per department INCLUDING departments with none

```cpp
SELECT d.dept_name, COUNT(e.emp_id) AS cnt        -- COUNT(column) ignores NULLs; COUNT(*) would give 1 for Legal!
FROM department d LEFT JOIN employee e ON d.dept_id = e.dept_id
GROUP BY d.dept_id, d.dept_name;
```

#### (6) Find duplicate rows; delete duplicates keeping one

```cpp
SELECT name, COUNT(*) FROM employee GROUP BY name HAVING COUNT(*) > 1;      - - find duplicates

-- Delete duplicates, keep the lowest id (MySQL)
DELETE e1 FROM employee e1 JOIN employee e2 ON e1.name = e2.name AND
e1.emp_id > e2.emp_id;

-- Portable with a CTE + ROW_NUMBER (PostgreSQL / SQL Server)
WITH d AS (SELECT emp_id, ROW_NUMBER() OVER (PARTITION BY name ORDER BY
```

#### (7) Managers (people who have reports) / employees without a manager

```cpp
SELECT name FROM employee WHERE emp_id IN (SELECT DISTINCT manager_id FROM
employee WHERE manager_id IS NOT NULL);
SELECT name FROM employee WHERE manager_id IS NULL;
```

#### (8) Conditional aggregation and CASE

```cpp
SELECT dept_id,
  SUM(CASE WHEN salary >= 60000 THEN 1 ELSE 0 END) AS high_paid,
  SUM(CASE WHEN salary <  60000 THEN 1 ELSE 0 END) AS low_paid
FROM employee GROUP BY dept_id;

UPDATE employee SET salary = CASE WHEN salary < 50000 THEN salary * 1.2 ELSE
```

#### (9) Departments whose average salary is above 55000 (HAVING)

```cpp
SELECT dept_id, AVG(salary) FROM employee GROUP BY dept_id HAVING AVG(salary)
> 55000;
```

#### (10) Employees who are not in any department / have no match (anti-join)

```sql
SELECT e.* FROM employee e WHERE NOT EXISTS (SELECT 1 FROM department d WHERE d.dept_id = e.dept_id);   -- includes Gita (NULL dept)
```

### 5.4 Views

A **view** is a stored query presented as a virtual table (no data stored, except materialized views).

```cpp
CREATE VIEW engineering_staff AS SELECT emp_id, name, salary FROM employee
WHERE dept_id = 10;
SELECT * FROM engineering_staff;
DROP VIEW engineering_staff;
```

**Why use views:** simplify complex queries, **security** (expose only some columns/rows), **logical data independence**, consistent business logic. **Updatable views:** simple views (single table, no aggregates/DISTINCT/GROUP BY) can accept INSERT/UPDATE/DELETE (use `WITH CHECK OPTION`). **Materialized view:** the result is **physically stored** and refreshed periodically (faster reads, stale data; Oracle/PostgreSQL).

### 5.5 Stored procedures, functions, triggers, cursors

- **Stored procedure:** precompiled SQL + logic stored in the DB, called with `CALL`. May return multiple result sets, modify data. **Function:** returns a value and can be used inside queries.
- **Trigger:** code that runs **automatically** on `INSERT/UPDATE/DELETE` (`BEFORE` / `AFTER`, row-level/statement-level). Used for auditing, validation, derived data. Downsides: hidden logic, performance, hard to debug.

```cpp
CREATE TRIGGER trg_salary_audit AFTER UPDATE ON employee
FOR EACH ROW
INSERT INTO salary_audit(emp_id, old_salary, new_salary, changed_at) VALUES
(OLD.emp_id, OLD.salary, NEW.salary, NOW());
```

- **Cursor:** lets procedural code iterate over a result set row by row (slow; prefer set-based SQL).

### 5.6 Useful functions and tips

- Strings: `CONCAT`, `SUBSTRING`, `UPPER`, `LENGTH`, `TRIM`, `REPLACE`. Dates: `NOW()`, `CURRENT_DATE`, `DATEDIFF`, `DATE_ADD`, `EXTRACT`. Null: `COALESCE(a, b)`, `IFNULL`, `NULLIF`. Cast: `CAST(x AS INT)`.
- **SQL injection:** concatenating user input into SQL lets attackers change the query (`' OR '1'='1`). **Prevent with parameterized/prepared statements**, input validation, least-privilege accounts.
- Use `EXPLAIN` to see how the optimizer runs a query (Unit 8).
- Avoid `SELECT *` in production, avoid functions on indexed columns in `WHERE` (`WHERE YEAR(date) = 2024` can't use the index; use a range).

## UNIT 6: Normalization and Functional Dependencies

### 6.1 Why normalize? Anomalies

**Normalization** organizes tables to **reduce redundancy** and avoid **update anomalies** by decomposing them according to dependencies.

Bad table `StudentCourse(student_id, student_name, course_id, course_name, instructor)`:

| student_id | student_name | course_id | course_name | instructor |
|---|---|---|---|---|
| 1 | Asha | C1 | DBMS | Dr. Rao |
| 2 | Bala | C1 | DBMS | Dr. Rao |
| 1 | Asha | C2 | OS | Dr. Sen |

- **Insertion anomaly:** can't add a new course until a student enrols (student columns would be NULL).
- **Deletion anomaly:** deleting the only student of C2 loses the fact that course C2 exists.
- **Update anomaly:** changing Dr. Rao's name needs updating many rows, and missing one causes inconsistency.

### 6.2 Functional dependency (FD)

**X → Y** ("X determines Y"): whenever two rows agree on X, they agree on Y. Example: `roll_no → name`; `(student_id, course_id) → grade`; `course_id → course_name`.

- **Trivial FD:** Y ⊆ X (e.g., `AB → A`). **Non-trivial:** Y not subset of X.
- **Full vs partial dependency:** Y depends on all of a composite key vs only part of it.
- **Transitive dependency:** X → Y and Y → Z (and Y ↛ X) gives X → Z through Y.

**Armstrong's axioms (sound and complete):**

1. **Reflexivity:** if Y ⊆ X then X → Y.
2. **Augmentation:** if X → Y then XZ → YZ.
3. **Transitivity:** if X → Y and Y → Z then X → Z. Derived: **Union** (X→Y, X→Z ⇒ X→YZ), **Decomposition** (X→YZ ⇒ X→Y, X→Z), **Pseudo-transitivity** (X→Y, WY→Z ⇒ WX→Z).

### 6.3 Attribute closure and finding candidate keys

**Closure X⁺** = all attributes functionally determined by X. Algorithm: start with X⁺ = X; repeatedly add Y for any FD A → Y where A ⊆ X⁺, until no change.

**Example:** R(A, B, C, D, E), FDs: `A → B`, `BC → D`, `D → E`.

- (AC)⁺: AC → add B (A→B) → ABC → add D (BC→D) → ABCD → add E (D→E) → **ABCDE** = all attributes. So **AC is a superkey**; since A⁺ = AB and C⁺ = C are not everything, **AC is a candidate key**.

**Method to find all candidate keys:**

1. Attributes that **never appear on the right** of any FD **must be in every key** (here A and C).
2. Compute the closure of that set; if it covers everything, it's the (only) key. Otherwise add other attributes one by one.
3. **Prime attribute:** part of some candidate key. **Non-prime:** part of none.

### 6.4 Normal forms

#### 1NF: First Normal Form

All attribute values are **atomic** (no repeating groups, no multi-valued or composite values in a column), and each row is unique (has a key).

```
NOT 1NF:  (1, Asha, "9876,9123")        1NF:  (1, Asha, 9876)
                                              (1, Asha, 9123)   -- or a separate Phone table
```

#### 2NF: Second Normal Form

**1NF + no partial dependency**: no non-prime attribute depends on **part** of a candidate key. Only matters for **composite** keys (a relation with a single-attribute key in 1NF is automatically 2NF).

**Example:** `Enrolment(student_id, course_id, student_name, grade)` with key (student_id, course_id). `student_id → student_name` is a **partial dependency**. **Fix:** `Student(student_id, student_name)` and `Enrolment(student_id, course_id, grade)`.

#### 3NF: Third Normal Form

**2NF + no transitive dependency** of a non-prime attribute on the key. Formal: for every non-trivial FD X → Y, **either X is a superkey, or Y is a prime attribute**.

**Example:** `Student(roll_no, name, dept_id, dept_name)`: `roll_no → dept_id → dept_name` is transitive. **Fix:** `Student(roll_no, name, dept_id)` and `Department(dept_id, dept_name)`. Memory line: *"Every non-key attribute must depend on **the key, the whole key, and nothing but the key**, so help me Codd."*

#### BCNF: Boyce–Codd Normal Form

For every non-trivial FD X → Y, **X must be a superkey** (stricter than 3NF: no escape for prime attributes). **Every BCNF relation is in 3NF, not vice versa.**

**3NF but not BCNF:** `R(Student, Course, Teacher)` with FDs `(Student, Course) → Teacher` and `Teacher → Course` (each teacher teaches one course). Candidate keys: (Student, Course) and (Student, Teacher). `Teacher → Course` violates BCNF (Teacher is not a superkey) but is allowed in 3NF (Course is prime). **BCNF decomposition:** `R1(Teacher, Course)`, `R2(Student, Teacher)`. It's lossless but **loses the dependency** `(Student, Course) → Teacher` (can't be enforced without a join).

#### 4NF and 5NF (brief)

- **4NF:** BCNF + no non-trivial **multi-valued dependency** (X ↠ Y): e.g., a person's phones and languages stored in one table as independent lists cause a cross product; split into two tables.
- **5NF:** no non-trivial **join dependency** (can't be losslessly decomposed further except through keys).

| Normal form | Eliminates |
|---|---|
| 1NF | Non-atomic values / repeating groups |
| 2NF | Partial dependencies |
| 3NF | Transitive dependencies |
| BCNF | Any FD whose determinant isn't a superkey |
| 4NF | Multi-valued dependencies |
| 5NF | Join dependencies |

### 6.5 Decomposition: what makes it "good"

1. **Lossless join:** joining the pieces gives back **exactly** the original rows (no spurious tuples). Test for R → R1, R2: `(R1 ∩ R2) → R1` or `(R1 ∩ R2) → R2` must hold.
2. **Dependency preservation:** every original FD can be checked within a single decomposed table.
- **3NF decomposition can always be both lossless and dependency-preserving. BCNF is always lossless but may not preserve dependencies.**

### 6.6 Worked example: normalizing an order table (Oleria asked this style)

Unnormalized: `Order(order_id, order_date, customer_id, customer_name, customer_city, product_id, product_name, price, qty)`, with several products per order.

**FDs:** `order_id → order_date, customer_id`; `customer_id → customer_name, customer_city`; `product_id → product_name, price`; `(order_id, product_id) → qty`.

- **1NF:** one row per (order, product); key = (order_id, product_id).
- **2NF:** remove partial dependencies (attributes depending on only order_id or only product_id): `Orders(order_id, order_date, customer_id, customer_name, customer_city)`, `Product(product_id, product_name, price)`, `OrderItem(order_id, product_id, qty)`.
- **3NF:** remove the transitive `order_id → customer_id → customer_name, customer_city`: `Customer(customer_id, customer_name, customer_city)`, `Orders(order_id, order_date, customer_id)`, `Product(...)`, `OrderItem(...)`.

Result: no redundancy; changing a customer's city updates one row. (Price at time of order is a legitimate exception: copy it into `OrderItem.unit_price`, because history shouldn't change when the product price changes.)

### 6.7 Denormalization, and "how far should we normalize?" (asked at Apple)

**Denormalization** deliberately adds redundancy (duplicate columns, pre-joined/summary tables) to **speed up reads** by avoiding joins.

- **Is normalization always necessary? No.** It is a design guideline; typical OLTP schemas target **3NF/BCNF**. Going further (4NF/5NF) is rarely needed.
- **Write-heavy (OLTP: banking, orders): normalize** → each fact is stored once, updates are cheap and consistent, fewer anomalies.
- **Read-heavy (reporting, analytics, dashboards, OLAP): denormalize selectively** → fewer joins, faster queries (star/snowflake schemas, materialized views, summary tables, caching). The cost: extra storage, and **updates must change multiple copies** (risk of inconsistency, mitigated by triggers/ETL/application logic).
- **"As we go deeper in normal forms we need more joins at read time."** Exactly the trade-off: normalization = better writes and integrity; denormalization = better reads.
- NoSQL document stores (MongoDB) often **embed** related data (denormalized by design) for fast single-document reads.

**Say it in the interview:** *"I normalize to 3NF or BCNF for transactional systems to avoid anomalies, and I denormalize selectively, based on measured query patterns, where read performance matters more than write cost."*

*(Document continues: Unit 7 Transactions onward.)*

## UNIT 7: Transactions, ACID, Schedules, Concurrency Control and Recovery

### 7.1 What is a transaction?

A **transaction** is a **logical unit of work**: a sequence of operations that must be treated as one indivisible whole. Classic example: transfer ₹1000 from account A to B.

```cpp
START TRANSACTION;                                   -- BEGIN
UPDATE account SET balance = balance - 1000 WHERE id = 'A';
UPDATE account SET balance = balance + 1000 WHERE id = 'B';
COMMIT;                                              -- make permanent
-- if anything fails:  ROLLBACK;                    -- undo everything since BEGIN
```

If the system crashes between the two updates, money would vanish unless the DBMS guarantees all-or-nothing.

### 7.2 ACID properties (asked everywhere)

| Property | Meaning | Bank-transfer example | Implemented by |
|---|---|---|---|
| Atomicity | All operations happen or none do | Debit and credit both occur, or neither | Undo logging, rollback, write-ahead log |
| Consistency | A transaction takes the DB from one valid state to another (all constraints and invariants hold) | Total money A+B unchanged; balance ≥ 0 | Constraints, triggers, application logic (+ the other three properties) |
| Isolation | Concurrent transactions don't see each other's partial results; the outcome equals some serial order | T2 can't read the "money in flight" | Locks, MVCC, isolation levels |
| Durability | Once committed, changes survive crashes/power loss | After COMMIT, a crash doesn't lose the transfer | Redo logging (WAL), fsync , replication |

### 7.3 Transaction states

```
                 +--------> PARTIALLY COMMITTED --(log flushed)--> COMMITTED --> TERMINATED
                 |  (last statement executed)
BEGIN --> ACTIVE |
                 +--------> FAILED --(rollback)--> ABORTED --> TERMINATED (restart or kill)
```

- **Active** (executing) → **Partially committed** (final statement done, changes maybe still only in memory) → **Committed** (log forced to disk) .
- Failure (error, constraint violation, deadlock victim, crash) → **Failed** → **Aborted** (rolled back).

### 7.4 How COMMIT and ROLLBACK work internally

**Write-Ahead Logging (WAL):** before any change reaches the data file, a **log record** describing it is written to the **log on stable storage**.

- Log record: `<T1, update, page/row, OLD value, NEW value>`; also `<T1 start>`, `<T1 commit>`, `<T1 abort>`.
- **Changes happen first in the buffer pool (RAM)**; dirty pages are flushed to disk later (**no-force**), and may even be flushed before commit (**steal**), which is why the log holds both **undo (old value)** and **redo (new value)** information.
- **COMMIT:** write the commit record and **flush the log to disk (fsync)**. The transaction is now durable even if the data pages are not yet on disk (recovery can **redo** them). Locks are released.
- **ROLLBACK:** read the transaction's log records **backwards**, restore each **old value** (undo), write compensation log records, then release locks. (InnoDB keeps old versions in the **undo log**; PostgreSQL leaves old tuple versions to be vacuumed.)
- **SAVEPOINT:** partial rollback: `SAVEPOINT s1; ... ROLLBACK TO s1;`.
- **Autocommit:** by default each statement is its own transaction; `START TRANSACTION` disables it until COMMIT/ROLLBACK. **DDL statements usually auto-commit** (MySQL, Oracle).

### 7.5 Types of transactions

- **Flat transaction:** the ordinary single-level begin–commit/abort.
- **Nested transaction:** sub-transactions inside a parent; a child can abort without aborting the parent (savepoints approximate this).
- **Distributed transaction:** spans multiple databases/services; needs **two-phase commit (2PC)** or sagas.
- **Long-running transaction / saga:** a sequence of local transactions with **compensating actions** instead of holding locks (microservices).
- **Read-only vs read-write**, **implicit** (autocommit) vs **explicit** (user-controlled), **batch** vs **online (OLTP)**.

### 7.6 Concurrency problems

| Problem | What happens |
|---|---|
| Dirty read | T2 reads data written by T1 that is not yet committed (T1 later rolls back) |
| Non-repeatable read | T1 reads a row twice and gets different values because T2 updated and committed in between |
| Phantom read | T1 runs the same range query twice and gets different sets of rows because T2 inserted/deleted matching rows |
| Lost update | Two transactions read the same value and both write, so one overwrites the other |
| Write skew | Two transactions read overlapping data, make disjoint updates based on it, and together violate an invariant (two on-call doctors both go off-call) |

```
Lost update:  T1: read X=100    T2: read X=100
              T1: X = 100+10    T2: X = 100+20
              T1: write 110     T2: write 120   -> T1's +10 is lost
```

### 7.7 Isolation levels (SQL standard)

| Level | Dirty read | Non-repeatable read | Phantom |
|---|---|---|---|
| Read Uncommitted | possible | possible | possible |
| Read Committed | prevented | possible | possible |
| Repeatable Read | prevented | prevented | possible (MySQL InnoDB largely prevents it with next-key locks) |
| Serializable | prevented | prevented | prevented |

- Higher isolation = more correctness but **less concurrency/performance**.
- **Defaults:** MySQL InnoDB = **Repeatable Read**; PostgreSQL, Oracle, SQL Server = **Read Committed**.

```cpp
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
```

- Pessimistic row lock for read-modify-write: `SELECT balance FROM account WHERE`

```cpp
id='A' FOR UPDATE;
```

### 7.8 Schedules and serializability ("views and conflict" asked at Apple)

A **schedule** is an interleaving of operations from several transactions.

- **Serial schedule:** transactions run one after another (always correct, no concurrency).
- **Serializable schedule:** non-serial, but **equivalent to some serial schedule**.

#### Conflict serializability

Two operations **conflict** if they belong to **different transactions**, touch the **same data item**, and **at least one is a WRITE**: **R-W, W-R, W-W**. (R-R doesn't conflict.) A schedule is **conflict serializable** if it can be turned into a serial schedule by **swapping adjacent non-conflicting operations**.

**Test: precedence (serialization) graph.** Nodes = transactions. Add an edge Ti → Tj if an operation of Ti **conflicts with and precedes** an operation of Tj. **The schedule is conflict serializable iff the graph has no cycle.** A topological order of the graph gives an equivalent serial order.

```
S1: R1(A) W1(A) R2(A) W2(A) R1(B) W1(B) R2(B) W2(B)
    All conflicts on A and B go T1 -> T2     => no cycle  => conflict serializable (equivalent to T1, T2)

S2: R1(A) W2(A) W1(A)
    R1(A) before W2(A): T1 -> T2 ;  W2(A) before W1(A): T2 -> T1   => CYCLE
```

#### View serializability

Two schedules are **view equivalent** if (1) each transaction reads the **same initial values**, (2) each read gets its value from the **same writer** (same "reads-from"), and (3) the **final write** on each item is by the same transaction. A schedule is **view serializable** if it's view equivalent to a serial schedule.

- **Every conflict-serializable schedule is view serializable, but not conversely** (the difference arises with **blind writes**, writes without a preceding read).
- Example: `R1(A) W2(A) W1(A) W3(A)`: not conflict serializable (cycle T1↔T2) yet view equivalent to the serial order T1, T2, T3, because T3's write is last and nothing important is read in between.
- Testing view serializability is **NP-complete**, so real systems enforce **conflict serializability** (via locking protocols).

#### Recoverability

- **Recoverable:** if Tj reads data written by Ti, then **Ti commits before Tj commits**.
- **Cascading rollback:** aborting Ti forces aborting every transaction that read its dirty data. **Cascadeless (ACA):** transactions read only **committed** data. **Strict:** no read **or write** of data written by an uncommitted transaction (what strict 2PL gives). Strict ⊂ ACA ⊂ Recoverable.

### 7.9 Concurrency control protocols

#### Lock-based

**Shared (S) lock:** for reading; many allowed. **Exclusive (X) lock:** for writing; only one.

| held \ requested | S | X |
|---|---|---|
| S | ✓ | ✗ |
| X | ✗ | ✗ |

**Two-Phase Locking (2PL):** each transaction has a **growing phase** (acquire locks, can't release any) then a **shrinking phase** (release, can't acquire). **2PL guarantees conflict serializability**, but does *not* prevent deadlock or cascading rollbacks.

- **Strict 2PL:** hold all **X locks until commit/abort** → strict schedules, no cascading rollbacks (the most common). **Rigorous 2PL:** hold *all* locks until the end.
- **Lock granularity:** database > table > page > **row**. **Intention locks (IS, IX)** on the table signal that rows are locked, so a table lock request can be checked quickly.

#### Deadlocks in databases

T1 holds a lock on row 1 and wants row 2; T2 holds row 2 and wants row 1.

- **Detection:** build a **wait-for graph** (edge Ti → Tj if Ti waits for Tj); a **cycle = deadlock**; abort a **victim** (cheapest to roll back) and let the others proceed.
- **Prevention** (using timestamps): **Wait-Die** (older may wait for younger; younger requesting from older "dies"/aborts) and **Wound-Wait** (older "wounds"/aborts the younger holder; younger waits).
- **Timeout:** abort if a lock wait exceeds a limit.
- **Application tips:** access rows in a **consistent order**, keep transactions **short**, retry on deadlock errors.

#### Timestamp ordering

Each transaction gets a timestamp; operations are allowed only if they respect timestamp order, otherwise the transaction is aborted and restarted. No locks, so no deadlocks, but possible starvation and aborts.

#### MVCC (Multi-Version Concurrency Control) (PostgreSQL, InnoDB, Oracle)

Instead of overwriting, each write creates a **new version** of the row. Every transaction reads a **consistent snapshot** (versions visible as of its start/statement start). **Readers don't block writers and writers don't block readers**, giving high concurrency. Writers still conflict with writers (row locks). Old versions are cleaned later (undo purge / `VACUUM`). **Snapshot isolation** prevents dirty/non-repeatable reads and (mostly) phantoms but allows **write skew**.

#### Optimistic vs pessimistic

- **Pessimistic:** lock first (`SELECT ... FOR UPDATE`); good under high contention.
- **Optimistic:** don't lock; **validate at commit** (version column / timestamp); retry on conflict; good under low contention.

```sql
UPDATE product SET stock = stock - 1, version = version + 1 WHERE id = 7 AND version = 12;   -- 0 rows affected => someone else changed it; retry
```

### 7.10 Recovery

Failure types: **transaction failure** (error/abort), **system crash** (memory lost), **media failure** (disk lost; needs backups + log archives/replication).

**Crash recovery (ARIES-style):**

1. **Analysis:** read the log from the last **checkpoint** to find which transactions were active and which pages were dirty.
2. **Redo:** repeat history, re-applying logged changes (committed work not yet on disk comes back).
3. **Undo:** roll back transactions that were **not committed** at the crash.
- **Checkpoint:** periodically flush dirty pages and write a checkpoint record, so recovery only scans the log after it.
- **Shadow paging** (alternative): keep a copy of the page table and switch atomically at commit (no log, but fragmentation).

**Say it in the interview:** *"Atomicity and durability come from write-ahead logging with undo and redo; isolation comes from locking (strict 2PL) or MVCC; consistency is enforced by constraints plus the other three."*

## UNIT 8: Storage, Indexing, B and B+ Trees, Hashing, Query Processing

### 8.1 Storage hierarchy and why RAM is faster (asked at Oracle)

| Level | Typical latency | Notes |
|---|---|---|
| CPU registers / L1–L3 cache | ~1–30 ns | tiny, on-chip |
| RAM (DRAM) | ~100 ns | volatile, byte-addressable |
| SSD | ~50–150 µs | no moving parts; block-based |
| HDD | ~5–10 ms | mechanical |

**Why RAM is faster than secondary storage:** RAM is **purely electronic**, **randomly addressable** (any byte in about the same time), and sits on a fast bus near the CPU. A hard disk is **mechanical**: reading needs **seek time** (moving the arm) + **rotational latency** + transfer, a million times slower than RAM; SSDs avoid moving parts but still read/write in **pages/blocks**, with higher latency than DRAM and a slower interface.

**Sequential vs random access:** disks are good at **sequential reads** (one seek, then stream) and terrible at **random reads** (a seek per access). RAM is fast at both. That's why DBs are designed to **minimize the number of block I/Os** and to turn random access into sequential access when possible.

**Blocks (pages) and block size:** the DBMS reads/writes in fixed-size **blocks** (commonly 4– 16 KB; InnoDB page = 16 KB, PostgreSQL = 8 KB) because the cost of a disk access is dominated by the seek, so you transfer a whole block for nearly the same price. **Larger blocks:** fewer I/Os for sequential scans, **higher B+ tree fan-out** (shallower trees), but more wasted I/O/cache for random small reads and more contention. **Smaller blocks:** less waste per row fetch, but more I/Os and deeper trees. The **buffer pool** caches hot blocks in RAM (with LRU-like replacement) so most reads never touch the disk.

**Row store vs column store:** row-oriented (MySQL, PostgreSQL) stores all columns of a row together: fast for OLTP (read/write one row). Column-oriented (Parquet, ClickHouse, Redshift) stores each column together: fast for analytics (scan a few columns, compress well, vectorized execution).

### 8.2 File organization

- **Heap file:** rows in no particular order; inserts are fast; lookups need a full scan.
- **Sorted (sequential) file:** ordered by a key; binary search and range scans are good; inserts are costly.
- **Hash file:** the key is hashed to a bucket; fast equality lookup.
- **Clustered file:** related rows physically stored together.

### 8.3 Indexing: what and why

An **index** is an **auxiliary data structure** (like a book's index) that maps **search-key values to row locations**, so the DBMS can find rows without scanning the whole table.

- Without an index, `WHERE email = 'x'` is a **full table scan: O(n)** block reads. With a B+ tree index it is **O(log n)** (typically 3–4 page reads even for millions of rows).
- **Cost:** extra **storage**, and every `INSERT/UPDATE/DELETE` must also update the indexes (slower writes). **Index the columns you filter, join and sort on; don't over-index.**

#### Types of indexes

| Type | Description |
|---|---|
| Primary / clustered index | The table's rows are physically stored in the index's key order (the leaf level is the data). Only one per table. InnoDB: the primary key is the clustered index. |
| Secondary / non-clustered index | A separate structure whose leaves hold (key → pointer to the row); in InnoDB the pointer is the primary key value, so a lookup does an index search then a second lookup in the clustered index. Many per table. |
| Dense index | An index entry for every search-key value/record. Sparse index: an entry only for some (one per block); works only on a sorted/clustered file. |
| Multilevel index | An index on the index (the idea behind B+ trees) to keep the top level small. |
| Composite (multi-column) index | On several columns, e.g. (dept_id, salary) ; obeys the leftmost-prefix rule. |
| Unique index | Enforces uniqueness (PK and UNIQUE constraints create one). |
| Covering index | Contains all columns a query needs so the table isn't touched (index-only scan). |
| Hash index | O(1) equality lookup, no range queries, no ordering (MEMORY engine, adaptive hash in InnoDB, PostgreSQL USING hash ). |
| Bitmap index | One bitmap per distinct value; great for low-cardinality columns in warehouses (gender, status). |
| Full-text / spatial | Inverted index for text search; R-tree for geo data. |

```cpp
CREATE INDEX idx_emp_dept_sal ON employee (dept_id, salary);
CREATE UNIQUE INDEX idx_email ON student (email);
DROP INDEX idx_emp_dept_sal ON employee;
EXPLAIN SELECT * FROM employee WHERE dept_id = 10 AND salary > 60000;   -- check 'key' and 'type'
```

**Leftmost-prefix rule:** for an index on `(a, b, c)`, queries filtering on `a`, `a,b` or `a,b,c` can use it; a filter on **only `b` or `c`** cannot (efficiently). Put **equality** columns first, then the range column.

**When an index is NOT used (or doesn't help):**

- A **function/expression on the column**: `WHERE YEAR(hire_date) = 2024`, `WHERE salary + 10 > 100` (rewrite as a range on the bare column).
- **Leading wildcard**: `LIKE '%son'` (but `LIKE 'son%'` can use it).
- **Type mismatch/implicit cast**: comparing a string column to a number.
- **Low selectivity:** a column with few distinct values (the optimizer prefers a scan).
- `OR` across different columns, `!=` / `NOT IN` on large portions, tiny tables, stale statistics.

### 8.4 Why B+ trees? (B vs B+, AVL vs B/B+: asked at Apple and Asritha's interview)

**Disk-based indexes must minimize block reads.** A binary search tree (BST/AVL/Red-Black) has **fan-out 2**, so for 1 million keys the height is ≈ 20 and each node visit is potentially a separate **disk I/O** (20 reads). A **B/B+ tree** packs **hundreds of keys per node** (one node = one disk block), so the same data is **3–4 levels deep**.

#### B-tree (order m)

- Every node holds up to **m−1 keys** and **m children**; all leaves are at the **same depth** (perfectly balanced); nodes (except the root) are at least **half full**.
- **Keys and data pointers live in both internal and leaf nodes.**
- Search: at each node find the child interval and descend (binary search inside the node); O(logₘ n) block reads.

#### B+ tree (what databases actually use)

- **Internal nodes store only keys (as routing guides)**, no data pointers → **more keys per node → higher fan-out → shallower tree**.
- **All data (records or record pointers) live in the leaf nodes**, and **leaves are linked in a sorted linked list** → **range queries and full ordered scans are fast** (find the start leaf, then walk the leaf chain).
- Every search goes to a leaf, so lookup cost is **predictable** (same depth each time).

```
           [ 30 | 60 ]                     <- internal: only routing keys
          /     |      \
[10 20 25]  [30 40 50]  [60 70 80]         <- leaves: keys + row pointers
    →→→→→→→→→→→→→→→→→→→→→→→→→→          <- leaves linked left to right
```

**Fan-out estimate:** 16 KB page, key 8 B + pointer 8 B → about 1000 entries per node. Height 3 → ~10⁹ keys; height 2 → ~10⁶. So any key is found in ~3 block reads, and the top levels stay cached in RAM.

**Insertion (with node splits):** insert into the proper leaf; if the leaf **overflows** (m keys), **split** it into two halves and **push the middle key up** to the parent (in a B+ tree the key is *copied* up and stays in a leaf; in a B-tree it *moves* up). Splits may cascade up and, if the root splits, the tree grows one level taller (always from the root, which keeps all leaves at equal depth). **Deletion:** remove from the leaf; if it **underflows** (< half full), **borrow** from a sibling or **merge** and fix the parent.

|  | B-tree | B+ tree |
|---|---|---|
| Data pointers in | internal and leaf nodes | leaf nodes only |
| Internal node fan-out | lower | higher |
| Leaf nodes linked | no | yes (fast range scans) |
| Search cost | may finish at an internal node (variable) | always reaches a leaf (uniform) |
| Duplication of keys | none | internal keys repeated in leaves |
| Used in | some file systems, early DBs | MySQL, PostgreSQL, Oracle, SQL Server, most file systems (ext4, NTFS) |
|  | AVL tree | B/B+ tree |
| Children per node | 2 | hundreds |
| Height for 1M keys | ~20 | ~3 |
|  | AVL tree | B/B+ tree |
| Designed for | in-memory | disk blocks |
| Balancing | rotations | splits/merges |

### 8.5 Hashing

#### Hash tables and collision handling (asked at Oracle)

A **hash function** maps a key to a bucket index: `index = h(key) mod table_size`. Two keys may map to the same bucket (**collision**).

- **Separate chaining:** each bucket holds a **linked list** of entries. Average O(1) with a good hash and load factor α = n/m; **worst case O(n)** if everything lands in one bucket.
- **Open addressing:** store in the table itself and probe for another slot: **linear probing** (i+1, i+2: clustering), **quadratic probing**, **double hashing** (step from a second hash). Needs α < 1, and deletion needs tombstones.
- **Cuckoo hashing:** two (or more) hash functions/tables; an item is in one of 2 possible slots; lookup is **worst-case O(1)**; insertion may kick items out and relocate them (rehash if it loops).
- **Perfect hashing:** no collisions for a **static** key set (two-level scheme), O(1) worst-case lookup.

```
// Pseudocode: hash table with chaining
put(key, val):  i = hash(key) % m;  for node in bucket[i]: if node.key == key
{ node.val = val; return }
                bucket[i].prepend(Node(key, val)); n++; if (n / m > 0.75) resize(2*m) and rehash
get(key):       i = hash(key) % m;  for node in bucket[i]: if node.key == key return node.val;  return NOT_FOUND
```

**"Design a best-effort hashing that overcomes the worst case of linked-list chaining":** (1) use a **good, well-mixed (universal/randomized) hash function** to avoid adversarial inputs; (2) **resize** (double) when the load factor passes a threshold so chains stay short; (3) **replace long chains with a balanced BST** (red-black tree) once a bucket exceeds a limit (Java 8 `HashMap` treeifies at 8 entries) so worst-case lookup becomes **O(log n)**; (4) or use **cuckoo hashing** for guaranteed O(1) lookups.

#### Hashing in databases

- **Static hashing:** fixed number of buckets (blocks) + **overflow chains**; degrades as data grows.
- **Extendible hashing:** a **directory** of 2^d pointers indexed by the first *d* bits of the hash; when a bucket overflows only **that bucket splits** (and the directory doubles if needed). No full rehash.
- **Linear hashing:** grows the table **one bucket at a time** in a fixed split order, with no directory.
- **Hash index vs B+ tree:** hash = O(1) **equality only**; B+ tree = O(log n) with **range, ordering, prefix and `ORDER BY`** support (so it's the default).
- **Consistent hashing** (distributed systems): keys and nodes are placed on a ring; each key belongs to the next node clockwise; adding or removing a node moves only ~1/N of keys; **virtual nodes** even out the load (Unit 9).

### 8.6 Query processing and optimization

```
SQL --> Parser (syntax, semantic check) --> Logical plan (relational algebra)
    --> Optimizer (rewrite rules + cost-based plan choice using statistics) - -> Physical plan
    --> Execution engine (iterators/operators) --> result
```

- **Heuristic rules:** push **selections** down (filter early), push **projections** down, apply the most restrictive filters first, avoid Cartesian products.
- **Cost-based optimizer:** estimates the cost of alternative plans (I/O, CPU) using **table statistics (row counts, histograms, cardinality)** and picks the cheapest; chooses access paths (index vs scan) and **join order**. Stale statistics → bad plans (`ANALYZE`).
- **Join algorithms:**

| Algorithm | Idea | Cost / when |
|---|---|---|
| Nested-loop join | for each row of R, scan S | O( |
| Index nested-loop | for each row of R, probe an index on S | O( |
| Block nested-loop | read R in blocks, scan S once per block | fewer I/Os than naive |
| Hash join | build a hash table on the smaller input, probe with the other | ~O( |

| Algorithm |  | Idea |  | Cost / when |
|---|---|---|---|---|
| Sort-merge join |  | sort both on the join key, then merge |  | O(n log n) (or O(n) if already sorted); good for range/ordered output |
| EXPLAIN / EXPLAIN ANALYZE : read the plan. In MySQL look at type ( ALL = full scan, index , range , ref , eq_ref , const : better to the right), key (index used), rows (estimate), Extra ( Using filesort , Using temporary , Using index = covering). Tuning checklist: add the right (composite/covering) index, select only needed columns, avoid functions on indexed columns, avoid SELECT * , paginate with keyset ( WHERE id > ? LIMIT n ) rather than a huge OFFSET , batch writes, update statistics, denormalize/cache for hot reads. |  |  |  |  |
| (Document continues: Unit 9 NoSQL and distributed databases onward.) UNIT 9: NoSQL, CAP Theorem, Sharding, Replication, Distributed Databases, Data Warehousing 9.1 SQL vs NoSQL (asked at Apple, SAP, MathWorks, Head Digital) | SQL (relational) |  | NoSQL |  |
| Data model | Tables with rows/columns, fixed schema |  | Key-value, document, column-family, graph; flexible/dynamic schema |  |
| Query | Standard SQL, powerful joins |  | Store-specific APIs/query languages; joins limited or absent |  |
| Consistency | ACID transactions |  | Often BASE (eventual consistency), tunable |  |
| Scaling | Mostly vertical (bigger machine); horizontal is harder (sharding/replicas) |  | Designed for horizontal scaling (add nodes) |  |
| Relationships | Normalized, enforced by foreign keys |  | Denormalized/embedded data; relationships managed by the app |  |

|  | SQL (relational) | NoSQL |
|---|---|---|
| Best for | Structured data, complex queries, strong consistency (banking, ERP, orders) | Huge scale, high write throughput, flexible/semi-structured data (feeds, IoT, catalogs, sessions, caching) |
| Examples | MySQL, PostgreSQL, Oracle, SQL Server | MongoDB, Redis, Cassandra, DynamoDB, Neo4j |

**When to choose which:** SQL when data is **structured and relational**, you need **multi-row transactions and joins**, and correctness is critical. NoSQL when the **schema evolves quickly**, you need **massive scale/availability**, access patterns are simple (by key/document), or the data shape doesn't fit tables (graphs, time series). Many systems use **both** (polyglot persistence).

**Four NoSQL families:**

- **Key-value** (Redis, DynamoDB, Memcached): `get(key)` / `put(key, value)`; fastest; caches, sessions, counters.
- **Document** (MongoDB, CouchDB): JSON/BSON documents in collections; flexible; catalogs, user profiles, content.
- **Wide-column / column-family** (Cassandra, HBase): rows with dynamic columns, partitioned by key; time series, heavy writes.
- **Graph** (Neo4j): nodes and edges; social networks, recommendations, fraud detection.

#### MongoDB essentials (asked at Typeface and SAP)

- Data is stored as **BSON documents** inside **collections** (≈ tables); no fixed schema; `_id` is the primary key.
- **Embedding vs referencing:** *embed* related data in one document for fast reads (one-to-few, data read together); *reference* (store the other document's `_id`) for large or many-to-many relations (use `$lookup` for joins).
- **Indexes:** B-tree indexes (single, compound, multikey for arrays, text, geospatial, TTL). `explain()` shows the plan. Without an index, queries do a **collection scan**.
- **Aggregation pipeline:** `$match → $group → $sort → $project → $lookup`, like SQL's WHERE/GROUP BY/JOIN.
- **Scaling: replica sets** (a primary + secondaries; automatic failover through elections; read preference for reads from secondaries) and **sharding** (shard key, `mongos` router, config servers; chunks migrate for balance).
- **Consistency:** single-document operations are atomic; **multi-document ACID transactions** exist since 4.0; tunable **write concern** (`w: majority`) and **read concern**.
- **Latency optimization & SLAs (how to answer "how did you reduce latency by 22%?"):** profile slow queries (`explain`, slow query log), add/compound indexes matching query shape, project only needed fields, avoid unbounded `$lookup` s, paginate with range queries, use covered queries, cache hot reads (Redis), connection pooling, tune document design (embed hot data), then **load test** (k6/JMeter/Locust) at target QPS and measure **p95/p99 latency** against the SLA. Always have the **before/after measurements** behind any percentage on your resume.

#### Redis essentials (asked at FinBox)

- **In-memory key-value store** with rich types: strings, hashes, lists, sets, sorted sets, streams; sub-millisecond latency; single-threaded command execution (atomic commands, `INCR`).
- **Persistence: RDB** snapshots and **AOF** (append-only log); can be run as a pure cache. **Eviction policies** (LRU/LFU/TTL) when memory is full. **Replication, Sentinel/Cluster** for HA and sharding (16384 hash slots).
- **Session handling with Redis:** after login the server creates a random **session id**, stores `session:<id>` → user data (string/hash) with a **TTL** (`SET session:abc {...} EX 1800`), and sends the id in an **HTTP-only cookie**. Each request looks it up (O(1)); activity extends the TTL (**sliding expiration**); logout deletes the key. Any app server can serve the user (**stateless servers, shared session store**), and sessions can be revoked instantly, unlike self-contained JWTs.
- **Cache patterns: cache-aside** (check cache → on miss read DB → populate cache with TTL), **write-through**, **write-behind**; invalidate on writes; guard against **cache stampede** and stale data.

### 9.2 CAP theorem (asked at SAP, MathWorks, Apple)

In a **distributed data store** you can guarantee at most **two** of three properties **at the same time during a network partition**:

- **C**onsistency: every read receives the **most recent write** (all nodes see the same data; linearizability).
- **A**vailability: every request to a non-failing node gets a **(non-error) response**, though not necessarily the latest data.
- **P**artition tolerance: the system keeps working despite **dropped/delayed messages between nodes**.

**Network partitions are unavoidable in real distributed systems, so the real choice is between CP and AP when a partition happens:**

- **CP:** refuse some requests (sacrifice availability) to keep data consistent. *Examples: MongoDB (default), HBase, ZooKeeper, etcd, Redis Cluster-ish, traditional bank systems.*
- **AP:** keep answering (maybe with stale data) and reconcile later (**eventual consistency**). *Examples: Cassandra, DynamoDB, Couchbase, DNS, shopping carts.*
- A single-node RDBMS is "CA" only because it has no partitions to tolerate.

**"Which two would you keep, and why?"** Pick based on the product: payments/inventory/bank balance → **CP** (correctness over availability); social feeds, likes, product catalog browsing, carts → **AP** (availability and latency over perfect freshness). **PACELC** extends it: *if Partition, choose A or C; **E**lse (normal operation) choose **L**atency or **C**onsistency.*

**BASE (vs ACID): B**asically **A**vailable, **S**oft state, **E**ventually consistent.

**Consistency models:** strong/linearizable, sequential, causal, **read-your-writes**, monotonic reads, **eventual**. **Quorums:** with N replicas, write to W and read from R; if **R + W > N** reads overlap the latest write (Cassandra/Dynamo tunable). E.g., N=3, W=2, R=2.

### 9.3 Partitioning vs sharding (asked at SAP, Oracle)

**Partitioning:** splitting a large table into smaller pieces for manageability and speed.

- **Horizontal partitioning:** split by **rows** (e.g., orders by year). **Vertical partitioning:** split by **columns** (hot columns vs rarely used blobs).
- Methods: **range**, **list**, **hash**, composite. Typically **inside one database/server** (e.g. MySQL/PostgreSQL `PARTITION BY RANGE (year)`), benefiting from **partition pruning** (the optimizer reads only relevant partitions), easy archival (drop an old partition).

**Sharding: horizontal partitioning across multiple machines/databases** (each shard is an independent DB holding a subset of rows). A **shard key** decides the shard. Used to **scale writes and storage beyond one machine**.

|  | Partitioning | Sharding |
|---|---|---|
| Location | One DB instance/server (usually) | Many servers/nodes |
| Goal | Manageability, query performance | Scalability (storage, throughput) |
| Transparency | Handled by the DB engine | Needs routing logic (app, proxy, or built-in like MongoDB mongos ) |
| Cross-partition queries | Easy | Hard (cross-shard joins/transactions) |
| Failure domain | Same machine | Isolated shards |

**Sharding strategies: range-based** (user ids 1–1M on shard 1; risk: **hot spots**, e.g. newest range), **hash-based** (`hash(key) mod N`; even load, but **resharding moves most keys** when N changes), **directory/lookup-based** (a map service; flexible, extra hop), **geo-based**. **Choosing a shard key:** high cardinality, even distribution, matches the main query pattern (so queries hit one shard). **Problems:** hot shards, **cross-shard joins** and **distributed transactions**, rebalancing/resharding, operational complexity, global unique ids.

#### Consistent hashing with virtual nodes (asked at SAP and Oracle)

**Problem with `hash(key) mod N`:** changing N remaps almost **every** key (massive data movement/cache misses). **Idea:** hash both **nodes and keys onto a ring** (0 to 2^32−1). A key is stored on the **first node clockwise** from its position.

```
        Node A
     .---*---.
  k3 /         \ k1  (k1 -> next node clockwise, etc.)
Node D *         * Node B
     \         /
      '---*---'
        Node C
```

- **Add a node:** it takes over only the keys between it and its predecessor (≈ **K/N** keys move). **Remove a node:** its keys go to its successor. Everything else stays.
- **Virtual nodes (vnodes):** each physical node is placed at **many points** on the ring (e.g., 100–256 tokens). This **evens out load**, avoids big arcs owned by one node, lets stronger machines take more vnodes (weighting), and spreads a failed node's load across **many** nodes rather than one neighbor.
- **Replication on the ring:** store each key on the next **R** distinct nodes clockwise (Dynamo, Cassandra).
- Used in DynamoDB, Cassandra, Riak, CDNs, distributed caches, load balancers.

### 9.4 Replication

Keeping **copies of data on multiple nodes** for **availability, fault tolerance and read scaling**.

- **Leader–follower (primary–replica, master–slave):** all writes go to the leader, which streams its log to followers; reads may go to followers. **Multi-leader:** several writable nodes (needs conflict resolution). **Leaderless** (Dynamo-style quorums).
- **Synchronous** (the leader waits for followers: strong durability, higher latency, availability risk), **asynchronous** (fast, but **replication lag** and possible data loss on failover), **semi-synchronous** (wait for at least one).
- **Replication lag problems:** read-your-writes violations, stale reads, monotonic read anomalies; mitigated by reading from the leader after a write, sticky sessions or version tokens.
- **Failover:** detect leader failure (heartbeats), **elect** a new leader (consensus), repoint clients; beware **split brain** (two leaders).
- **Managing consistency in replication (SAP question):** choose the quorum/sync mode, use **consensus (Raft/Paxos)** for leader election and log replication, **versioning (vector clocks)** and conflict resolution (last-write-wins, CRDTs, app-level merge), and idempotent writes.

### 9.5 Consensus (asked at Oracle and SAP)

**Consensus** = getting **multiple nodes to agree on a single value or sequence of operations** even if some nodes crash or messages are delayed. Needed for **leader election, replicated logs/state machines, distributed locks, configuration, atomic commit** (etcd, ZooKeeper, Consul, Spanner). **Raft (the popular, understandable protocol):**

1. **Roles:** leader, followers, candidates. Time is divided into **terms**.
2. **Leader election:** a follower that gets no heartbeat becomes a candidate, increments the term, and requests votes; **a majority** (quorum) elects it.
3. **Log replication:** clients send commands to the leader, which appends them to its log and replicates to followers; an entry is **committed once a majority has stored it**, then applied to the state machine.
4. **Safety:** a committed entry is never lost; the cluster tolerates **f failures with 2f+1 nodes** (3 nodes tolerate 1; 5 nodes tolerate 2). **Paxos** solves the same problem (harder to implement). Byzantine faults (malicious nodes) need BFT protocols.

### 9.6 Distributed transactions and inconsistency handling

- **Two-Phase Commit (2PC):** a coordinator asks all participants to **prepare** (vote yes/no; persist the decision to commit if yes), then sends **commit** (if all yes) or **abort**. Guarantees atomicity across nodes, but **blocking** (participants wait if the coordinator crashes) and slow.
- **Saga pattern:** a chain of local transactions with **compensating transactions** to undo (refund payment, release stock) if a later step fails; **eventual consistency**, no global locks (microservices).
- **Idempotency keys:** make retries safe (a payment request with a unique key is processed once).
- **When multiple entities/clients access the same data (SAP question: "how do you handle data inconsistency, multiple entities accessing the DB?"):** use **transactions + the right isolation level**, **row-level locks or optimistic version checks**, constraints, **idempotent** operations and unique keys, ordering via queues, and, in distributed settings, the **CAP trade-off** (strong consistency via consensus/quorums vs eventual consistency with conflict resolution).

### 9.7 Load balancers (asked at Oracle)

A **load balancer** distributes incoming requests across multiple servers to improve **throughput, availability and fault tolerance** and enable horizontal scaling; it also does **health checks** (removing dead servers), **SSL termination**, and hides the servers' addresses.

- **Algorithms: round robin**, **weighted round robin**, **least connections**, **least response time**, **IP hash** (same client → same server), **consistent hashing** (cache-friendly: minimal remapping when servers change).
- **Layer 4** (TCP/UDP; fast; routes on IP/port) vs **Layer 7** (HTTP; routes by URL/headers/cookies; can do path-based routing and **sticky sessions**).
- **Where in a DB context:** read replicas behind a proxy (ProxySQL, pgpool); shard routers; the balancer itself must not be a single point of failure (use active-passive/active-active pairs, DNS/anycast).

### 9.8 OLTP vs OLAP, data warehouse, ETL, columnar formats (asked at Atlassian, SAP)

|  | OLTP (Online Transaction Processing) | OLAP (Online Analytical Processing) |
|---|---|---|
| Purpose | Day-to-day operations (orders, payments) | Analysis, reporting, BI |
| Queries | Many short reads/writes of a few rows | Few complex scans/aggregations over huge data |
| Schema | Normalized (3NF) | Denormalized: star/snowflake |
| Storage | Row-oriented | Column-oriented |
| Data | Current | Historical, integrated from many sources |
| Examples | MySQL, PostgreSQL | Redshift, BigQuery, Snowflake, ClickHouse |

**Data warehouse:** a central, subject-oriented, integrated, time-variant, non-volatile store for analytics. **Data lake:** raw data in any format (files in object storage). **Lakehouse:** warehouse features on lake storage. **Star schema:** a central **fact table** (measures: sales amount, quantity, with foreign keys) surrounded by **dimension tables** (date, product, customer, store). **Snowflake schema:** dimensions further normalized. **ETL** (Extract → Transform → Load) vs **ELT** (load raw data first, transform inside the warehouse). **Row vs column format (e.g., CSV/Avro vs Parquet/ORC):** a columnar file stores each column contiguously, so analytics that read **a few columns** skip the rest (less I/O), **compress extremely well** (similar values together; dictionary/run-length encoding) and support predicate pushdown; row format is better for retrieving whole records (OLTP, streaming).

**Designing a data pipeline from user events (Atlassian data-engineer question):** *app emits events → message queue/stream (**Kafka**) → stream processing (Flink/Spark Streaming) for real-time aggregates and a batch path writing **Parquet** to object storage → warehouse/OLAP store (ClickHouse, Druid, BigQuery) → API/dashboard layer with caching.* Points to discuss: **async** ingestion (producers don't wait; use queues for buffering and backpressure) vs sync requests for dashboards; exactly-once/idempotent processing and deduplication, schema evolution, partitioning by time/tenant, late events and watermarks, retention, monitoring, and **which database for which job** (OLTP for operational state, a columnar OLAP store for analytics, Redis for caching).

## UNIT 10: Database Design Problems (Interview Scenarios)

**Approach:** (1) clarify requirements and scale, (2) list **entities and relationships**, (3) choose **keys** (surrogate PK + unique business keys), (4) define **tables with constraints** and **indexes for the main queries**, (5) discuss **normalization vs denormalization**, **transactions/concurrency**, **scaling** (replicas, sharding, caching), and (6) show **sample queries**.

### 10.1 Interview scheduling system with SQL queries (SAP)

**Prompt:** 3 interviewers per round; map students to interviewers; if a student clears a round send them to the next (rounds 1–3 then HR). Write a query for students who cleared exactly 2 rounds; and one based on `LIMIT` (an interviewer can take only X students per day).

```cpp
CREATE TABLE student     (student_id INT PRIMARY KEY, name VARCHAR(60), email
VARCHAR(100) UNIQUE);
CREATE TABLE interviewer (interviewer_id INT PRIMARY KEY, name VARCHAR(60), round_no INT NOT NULL);   -- round 1..4 (4 = HR)
CREATE TABLE interview (
    interview_id   INT PRIMARY KEY AUTO_INCREMENT,
    student_id     INT NOT NULL, interviewer_id INT NOT NULL, round_no INT NOT NULL,
    scheduled_date DATE NOT NULL,
    result         ENUM('PENDING','PASS','FAIL') DEFAULT 'PENDING',
    UNIQUE (student_id, round_no),                       -- one attempt per round
    FOREIGN KEY (student_id) REFERENCES student(student_id),
    FOREIGN KEY (interviewer_id) REFERENCES interviewer(interviewer_id));
CREATE INDEX idx_iv_day ON interview (interviewer_id, scheduled_date);
```

**Q1. Students who cleared exactly 2 rounds:**

```cpp
SELECT student_id FROM interview WHERE result = 'PASS' GROUP BY student_id
HAVING COUNT(*) = 2;
-- (including names)
SELECT s.name FROM student s JOIN interview i ON s.student_id = i.student_id
WHERE i.result = 'PASS' GROUP BY s.student_id, s.name HAVING COUNT(*) = 2;
```

**Q2. Students who cleared round 2 but are not yet scheduled for round 3 (ready for the next round):**

```cpp
SELECT i.student_id FROM interview i WHERE i.round_no = 2 AND i.result = 'PASS'
  AND NOT EXISTS (SELECT 1 FROM interview n WHERE n.student_id = i.student_id
AND n.round_no = 3);
```

**Q3. Assign students for round 1 evenly across the 3 interviewers (round robin):**

```cpp
SELECT s.student_id, 1 + (ROW_NUMBER() OVER (ORDER BY s.student_id) - 1) % 3 AS interviewer_slot   -- or NTILE(3) OVER (ORDER BY student_id)
FROM student s;
```

**Q4. `LIMIT`: each interviewer sees at most X = 5 students per day (take the first 5 pending for a day):**

```cpp
SELECT * FROM interview WHERE interviewer_id = 7 AND scheduled_date = '2026- 03-10' AND result = 'PENDING'
ORDER BY interview_id LIMIT 5;
-- for ALL interviewers at once: top-5 per interviewer per day
SELECT * FROM (
  SELECT i.*, ROW_NUMBER() OVER (PARTITION BY interviewer_id, scheduled_date ORDER BY interview_id) rn
  FROM interview i WHERE result = 'PENDING') t WHERE rn <= 5;
```

**Q5. Pass rate per round:** `SELECT round_no, AVG(result='PASS') FROM interview`

```cpp
WHERE result <> 'PENDING' GROUP BY round_no;
```

### 10.2 Platform for artists: upload artwork, comment, like, rating, recommendations (Oracle)

**Entities:** `users`, `artwork` (owner, title, media_url, created_at), `comment` (user, artwork, text, created_at), `art_like` (user, artwork; composite PK), `follow` (follower, followee), `tag`, `artwork_tag` (M:N), `user_interest` (user, tag, weight), `artist_rating` (user, rating computed).

```sql
CREATE TABLE art_like (user_id INT, artwork_id INT, created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (user_id, artwork_id));                 -- prevents duplicate likes; also supports 'likes by user'
CREATE INDEX idx_like_art ON art_like (artwork_id);      -- count likes per artwork
```

- **Counters:** keep a denormalized `like_count` on `artwork` updated asynchronously (or in Redis) to avoid `COUNT(*)` on hot rows.
- **Rating of an artist from comments:** a background job analyses comments (sentiment/stars), computes a score (e.g., weighted average with a Bayesian prior) and stores it in `artist_rating`.
- **Recommendations: content-based** (match tags the user liked: `user_interest` × `artwork_tag`), **collaborative filtering** (users who liked similar works), popularity/recency boosts; precompute offline, cache per user in Redis.

```cpp
-- artworks sharing tags with what the user liked, excluding already liked SELECT a.artwork_id, COUNT(*) AS score
FROM artwork_tag at1 JOIN artwork_tag a ON a.tag_id = at1.tag_id AND a.artwork_id <> at1.artwork_id
JOIN art_like l ON l.artwork_id = at1.artwork_id AND l.user_id = 42
WHERE a.artwork_id NOT IN (SELECT artwork_id FROM art_like WHERE user_id = 42)
GROUP BY a.artwork_id ORDER BY score DESC LIMIT 20;
```

- **Scale:** media in object storage + CDN; relational DB for metadata; **read replicas**; shard by `user_id` / `artwork_id`; feed via fan-out; search with Elasticsearch.

### 10.3 "Database consultant" website (Oracle)

**Goal:** collect a client's requirements and recommend the best database tool. **Schema:** `client`, `questionnaire_question` (type, weight), `client_answer`, `db_tool` (name, type: relational/document/graph/columnar/KV), `tool_capability` (tool, dimension e.g. consistency, scalability, query flexibility, cost, with a score), `recommendation` (client, tool, score, reasoning). **Logic:** weighted scoring: `score(tool) = Σ weight(requirement) × capability(tool, dimension)`; return the top-k with explanations ("you need strong consistency + joins → PostgreSQL"). **UI:** multi-step form (workload, data shape, scale, consistency needs, budget), results page with comparison table. **Tech stack:** React frontend, REST/GraphQL API (Node/Spring), PostgreSQL for the above schema, Redis for caching results. **Expansion:** distributed architecture, versioned rule engine, admin console to update tool capabilities, analytics on popular recommendations.

### 10.4 Backend design from APIs (FinBox style)

Points interviewers probe and good answers:

- **Primary key choice:** a **surrogate** auto-increment/UUID/ULID key (stable, small, never changes) rather than natural keys like email (can change, bigger). In InnoDB the PK is the **clustered index**, so keep it **short and monotonic** (random UUIDs fragment the tree; prefer UUIDv7/ULID).
- **Secondary keys/indexes** on columns used in filters/joins (`user_id`, `status`, `created_at`); explain **primary index** (clustered, one per table) vs **secondary** (extra lookup).
- **Domain integrity constraints:** `NOT NULL`, `CHECK (amount > 0)`, `ENUM` /lookup tables for statuses, `UNIQUE` (email, idempotency key), `FOREIGN KEY`.
- **Preprocessing of incoming data:** validate and normalize at the edge, then queue (Kafka/SQS) for async heavy work; **idempotency keys** to avoid duplicate processing.
- **Sessions and auth tokens:** server-side sessions in **Redis** (revocable, TTL) vs **JWT** (stateless, signed `header.payload.signature`, short expiry + refresh tokens, hard to revoke, store in an HTTP-only cookie).

```cpp
CREATE TABLE payment (
   payment_id BIGINT PRIMARY KEY AUTO_INCREMENT, user_id BIGINT NOT NULL,
   amount DECIMAL(12,2) NOT NULL CHECK (amount > 0), status ENUM('INIT','SUCCESS','FAILED') NOT NULL,
   idempotency_key CHAR(36) NOT NULL, created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
   UNIQUE (idempotency_key), FOREIGN KEY (user_id) REFERENCES
users(user_id));
CREATE INDEX idx_pay_user_time ON payment (user_id, created_at);
```

### 10.5 Schema design checklist

Name entities and relationships; PK + FKs; unique constraints; **index for the top queries**; normalize to 3NF then denormalize deliberately; choose types carefully (`DECIMAL` for money, never `FLOAT`; `TIMESTAMP` in UTC); soft delete vs hard delete; audit columns (`created_at`, `updated_at`); partition/shard plan for growth; transactions for multi-row invariants; backups and migrations.

*(Document continues: Unit 11 PYQs with model answers, Unit 12 more expected questions.)*

## UNIT 11: Previous-Year Questions (PYQs) With Model Answers

*The DBMS/SQL questions your seniors were actually asked. Each answer is written to be spoken in 45–90 seconds; the unit named in brackets has the full explanation.*

### A. Theory: Fundamentals, Keys, Normalization

**Q1. What are ACID properties? (Apple, MathWorks, Asritha's interview) Atomicity:** all operations of a transaction happen or none do (bank transfer: debit and credit together), implemented with undo logs/rollback. **Consistency:** a transaction moves the DB from one valid state to another, with all constraints and invariants preserved. **Isolation:** concurrent transactions don't see each other's intermediate states; the result equals some serial order (locks/MVCC, isolation levels). **Durability:** once committed, the changes survive crashes (write-ahead log flushed to disk, redo on recovery). (Unit 7.2)

**Q2. What are "view" and "conflict" (serializability)? (Apple)** A schedule is **serializable** if it is equivalent to some serial schedule. **Conflict serializability:** operations conflict if they are from different transactions on the same item with at least one write (R-W, W-R, W-W); a schedule is conflict serializable if swapping non-conflicting adjacent operations yields a serial schedule; test with a **precedence graph** (serializable iff **no cycle**). **View serializability:** the schedule is view-equivalent to a serial one (same initial reads, same reads-from relationships, same final writes). Conflict serializable ⊂ view serializable; they differ with **blind writes** (`R1(A) W2(A) W1(A) W3(A)`); testing view serializability is NP-complete, so DBs enforce conflict serializability (2PL). (Unit 7.8)

**Q3. DDL vs DML (and DCL, TCL)? DDL** defines structure (`CREATE, ALTER, DROP, TRUNCATE`), usually auto-commits. **DML** manipulates data (`INSERT, UPDATE, DELETE`), can be rolled back. **DQL** = `SELECT`. **DCL** = `GRANT/REVOKE`. **TCL** = `COMMIT, ROLLBACK, SAVEPOINT`. (Unit 1.5)

**Q4. What is normalization? Advantages? Is it necessary every time? (Apple)** Normalization decomposes tables using functional dependencies (1NF→BCNF) to **remove redundancy and insertion/update/deletion anomalies**. Advantages: less storage, consistent data (each fact once), easier updates, clearer schema. **Not always necessary:** for read-heavy/analytics workloads we **denormalize** (fewer joins) and accept redundancy; OLTP typically targets 3NF/BCNF. (Unit 6)

**Q5. Primary key vs foreign key; candidate key vs primary key. (Apple)** A **primary key** uniquely identifies each row (unique, not null, one per table). A **foreign key** is a column that references the primary/unique key of another table to enforce **referential integrity** (values must exist in the parent or be NULL; `ON DELETE CASCADE/SET NULL/RESTRICT`). A **candidate key** is any **minimal** set of attributes that can uniquely identify a row; a table may have several; the **primary key is the one candidate key chosen** as the main identifier (the rest are alternate keys). (Unit 3.2)

**Q6. 1NF, 2NF, 3NF: up to which normal form should we go? Read-heavy vs write-heavy? (Apple) 1NF:** atomic values, no repeating groups. **2NF:** 1NF + no partial dependency of non-prime attributes on part of a composite key. **3NF:** 2NF + no transitive dependency (every non-key attribute depends on "the key, the whole key and nothing but the key"); BCNF: every determinant is a superkey. **How far?** It depends on requirements: normalize to **3NF/BCNF** for transactional systems. As we normalize deeper, reads need **more joins**. **Write-heavy** systems: normalize more (each fact in one place, cheap consistent updates). **Read-heavy** systems: normalize, then **denormalize selectively** (summary/pre-joined tables, materialized views, caches) to cut join cost, accepting extra storage and the burden of keeping copies in sync. (Unit 6.7)

**Q7. Convert a given students table to 2NF and 3NF. (Oleria)** Given

```
Student(student_id, name, dept_id, dept_name, course_id, course_name,
```

`instructor, grade)` with key (student_id, course_id) and FDs: `student_id → name, dept_id`; `dept_id → dept_name`; `course_id → course_name, instructor`; `(student_id, course_id) → grade`.

- **1NF:** atomic, already fine.
- **2NF** (remove partial dependencies on part of the key): `Student(student_id, name, dept_id, dept_name)`, `Course(course_id, course_name, instructor)`, `Enrolment(student_id, course_id, grade)`.
- **3NF** (remove transitive `student_id → dept_id → dept_name`): `Student(student_id, name, dept_id)`, `Department(dept_id, dept_name)`, `Course(...)`, `Enrolment(...)`. State the FDs first, find candidate keys, then decompose losslessly. (Unit 6.6)

### B. SQL

**Q8. Highest salary in each department; schema `Employee(Ename, salary, dno)`. (Oracle)**

```cpp
SELECT e.Ename, e.salary, e.dno
FROM Employee e
JOIN (SELECT dno, MAX(salary) AS m FROM Employee GROUP BY dno) x ON e.dno = x.dno AND e.salary = x.m;
-- or: WHERE salary = (SELECT MAX(salary) FROM Employee WHERE dno = e.dno) -- or: RANK() OVER (PARTITION BY dno ORDER BY salary DESC) = 1
```

Ties return all top earners. Say the three approaches and prefer the window function for "top-N per group".

**Q9. Employee with max salary; second max; employee with department name who earns the highest in their department. (Oracle/Anshi)**

```cpp
SELECT name FROM employee WHERE salary = (SELECT MAX(salary) FROM employee);
SELECT name FROM employee WHERE salary = (SELECT MAX(salary) FROM employee
WHERE salary < (SELECT MAX(salary) FROM employee));
SELECT e.name, d.dept_name, e.salary
FROM employee e JOIN department d ON e.dept_id = d.dept_id
WHERE e.salary = (SELECT MAX(salary) FROM employee WHERE dept_id = e.dept_id);
```

(Second-highest alternatives: `LIMIT 1 OFFSET 1`, `DENSE_RANK() = 2`; Unit 5.3.)

**Q10. WHERE vs HAVING; queries with both. (Oracle)** `WHERE` filters **rows before** grouping (no aggregates); `HAVING` filters **groups after** aggregation. `SELECT dept_id,`

```
AVG(salary) FROM employee WHERE salary IS NOT NULL GROUP BY dept_id HAVING
```

`AVG(salary) > 55000;` Execution order: FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT.

**Q11. Students who cleared exactly 2 rounds, and a `LIMIT` -based query (X students per day). (SAP)** `SELECT student_id FROM interview WHERE result='PASS' GROUP BY student_id HAVING COUNT(*)=2;` and `SELECT * FROM interview WHERE interviewer_id=? AND scheduled_date=? ORDER BY interview_id LIMIT X;` (or `ROW_NUMBER() OVER (PARTITION BY interviewer_id, scheduled_date) <= X`). (Unit 10.1)

**Q12. Simple SQL, a nested query, window functions. (Atlassian)** Simple: `SELECT dept, COUNT(*) FROM t GROUP BY dept;`. Nested: employees above their department average via a correlated subquery. Window: `RANK/DENSE_RANK/ROW_NUMBER() OVER (PARTITION BY ... ORDER BY ...)`, `LAG/LEAD`, running totals `SUM() OVER (ORDER BY ...)`. Difference: windows keep every row; `GROUP BY` collapses. (Unit 5.1)

### C. Indexing, Trees, Hashing, Storage

**Q13. Why indexing, and which data structures are used? B vs B+ trees; AVL vs B/B+; "name all trees you know". (Apple, Oracle)** Indexes avoid full table scans (O(n)) by giving O(log n) lookup. **B+ trees** are the default: balanced multiway trees whose nodes are disk blocks, giving heights of ~3–4 for millions of rows; internal nodes hold only keys (higher fan-out), all data is in linked leaves (fast range scans). **B-tree:** keys and data in all nodes, no leaf links. **AVL/Red-Black:** binary balanced trees (fan-out 2), good in memory (`std::map`), poor for disk because of height ~20. Hash indexes give O(1) equality only; bitmap indexes suit low-cardinality columns. Trees to list: binary tree, BST, AVL, red-black, B, B+, heap, trie, segment tree, tries/radix for strings, R-tree for spatial data, LSM tree for write-heavy stores. (Unit 8.3–8.4) **Q14. Indexing types; how indexing works; pseudo-code for hashing; types of hashing; design a best-effort hashing to overcome the linked-list worst case. (Oracle)** Types: clustered/primary vs non-clustered/secondary, dense vs sparse, multilevel, composite, covering, unique, hash, bitmap, full-text. How it works: the B+ tree maps search key → row location; the optimizer picks it when selective. Hashing pseudo-code and the chain-worst-case answer (good hash function + resizing + **treeified buckets (balanced BST) after a threshold** or cuckoo hashing); hashing types: static, extendible, linear, open addressing, chaining, cuckoo, perfect. (Unit 8.5)

**Q15. Why is RAM faster than secondary storage? Block size? (Oracle)** RAM is electronic and randomly addressable (~100 ns); HDDs need mechanical **seek + rotation** (~ms), SSDs use blocks with higher latency than DRAM. Disks do **sequential** reads far better than **random** reads. DBs read in **blocks/pages** (4–16 KB) to amortize the seek; larger blocks reduce I/Os for scans and raise B+ tree fan-out but waste I/O for small random reads. A **buffer pool** caches hot pages in RAM. (Unit 8.1)

### D. Concurrency, Transactions, Distributed

**Q16. Transactions, types of transaction, rollback and commit, concurrency in DBMS. (MathWorks, Oracle)** A transaction is an atomic unit of work. `COMMIT` flushes the log (write-ahead) making changes durable and releasing locks; `ROLLBACK` undoes changes using the undo log in reverse; `SAVEPOINT` allows a partial rollback. Types: flat, nested, distributed (2PC/saga), long-running; read-only vs read-write; implicit (autocommit) vs explicit. **Concurrency:** problems (dirty/non-repeatable/phantom reads, lost update), isolation levels, **strict 2PL** locking, **MVCC** (readers don't block writers), deadlock detection (wait-for graph) and retries, optimistic version columns. (Unit 7)

**Q17. RDBMS vs NoSQL; SQL vs NoSQL — when to choose which? What is warehousing? (MathWorks, Apple, SAP, Head Digital)** RDBMS: fixed schema, joins, ACID, vertical scaling; NoSQL: flexible schema, horizontal scaling, BASE, simple access patterns (key-value, document, column, graph). Choose SQL for structured relational data and strong consistency; NoSQL for massive scale, evolving schema, high write rates. **Warehousing:** a central analytical store (columnar, star schema, ETL/ELT) for historical reporting, as opposed to the operational OLTP database; if you used Firebase (a NoSQL document store), a warehouse is where you'd export it for analytics. (Unit 9.1, 9.8)

**Q18. What is sharding? (MySQL and MongoDB) Sharding vs partitioning; consistent hashing with virtual nodes. (SAP, Oracle)** Sharding splits data **horizontally across servers** by a shard key (range/hash/directory) to scale storage and throughput; partitioning splits a table within a database for manageability/pruning. In MySQL you shard via the application/proxy (Vitess) as it isn't built in; MongoDB shards natively with a shard key, `mongos` and chunk balancing. **Consistent hashing:** nodes and keys on a ring; a key goes to the next node clockwise; adding/removing a node moves only ~K/N keys; **virtual nodes** balance load and spread failures. (Unit 9.3)

**Q19. CAP theorem: which two would you keep and why? (SAP, MathWorks)** During a network partition you must choose **consistency or availability** (partition tolerance is mandatory in distributed systems). **CP** (payments, inventory, bank balances): reject requests rather than return stale or conflicting data. **AP** (feeds, carts, likes): stay available and converge later (eventual consistency, conflict resolution). For a sharded key-value store with replication I'd typically offer **tunable consistency** (quorum R+W>N) per operation. (Unit 9.2)

**Q20. Consensus: what and why? Replication with consistency management. (Oracle, SAP)** Consensus lets nodes agree on a value/log despite failures (leader election, replicated state machines, locks); **Raft**: terms, majority-vote elections, log replication committed when stored on a majority, tolerates f failures with 2f+1 nodes. Replication consistency: synchronous/semi-sync vs async, quorum reads/writes, leader failover through consensus, versioning and conflict resolution. (Unit 9.4–9.5)

**Q21. Load balancer: what and why? (Oracle)** Spreads requests across servers for throughput, availability and fault tolerance; health checks, SSL termination, sticky sessions; algorithms: round robin, weighted, least connections, IP hash, consistent hashing; L4 vs L7. (Unit 9.7)

### E. Design and Project Questions

**Q22. Draw an ER diagram of a library management system; add history and late-return payment. (Oracle)** Entities: Member, Book, BookCopy, Author, Category, Loan (history), Payment/Fine, Librarian. Relationships: Author M:N Book; Book 1:N BookCopy; Member M:N BookCopy through Loan (with issue/due/return dates → history); Loan 1:1 or 1:N Fine/Payment. Explain cardinalities, keys, and weak entities. (Unit 2.4.1)

**Q23. Design a database consultancy website (schema, UI, tech stack). (Oracle)** (Unit 10.3) Think aloud, explain the schema first, UI pages, backend services, tools, then scaling; expect behavioural questions in between and answer them briefly.

**Q24. Design a platform where users upload artwork, comment and like; rate artists from comments; recommend art by interest. (Oracle)** (Unit 10.2) Tables, counters, recommendation approaches, scaling with CDN/object storage/Redis/replicas/sharding.

**Q25. Backend design for a set of APIs: preprocessing, schema, primary/secondary keys, indexing, domain constraints, sessions, Redis sessions, auth tokens. (FinBox)** (Unit 10.4) Primary key: surrogate, short, monotonic; secondary indexes for filters; constraints (`NOT NULL`, `CHECK`, `UNIQUE`, FK); sessions in Redis with TTL and an HTTP-only cookie; JWT for stateless auth with short expiry + refresh token; idempotency keys for payments.

**Q26. MongoDB features you used; how did you optimize latency; how did you stress-test it for SLAs; "how did you get 22% time reduction"? (Typeface)** Name concrete features (compound indexes, aggregation pipeline, replica sets, TTL indexes, `explain`, projections). Optimization story: *baseline* p95 latency measured under load → slow-query profiling → index/query/schema fix → *after* measurement. Stress testing: k6/JMeter/Locust at expected and peak QPS, watch p95/p99, error rate, CPU/IO, connection pool, against the SLA targets. The percentage must come from before/after measurements: (old − new)/old; be ready to show the benchmark setup and the exact metric (mean vs p95). (Unit 9.1)

**Q27. Data inconsistency when multiple entities access the database; what does CAP say? (SAP)** Use transactions with an appropriate isolation level, row locks or optimistic version checks, constraints, idempotent operations and unique keys; in distributed settings accept the CAP trade-off: quorum/consensus for strong consistency (lower availability) or eventual consistency with conflict resolution (higher availability). (Unit 7, 9.6)

**Q28. A sharded key-value store: consistent hashing with virtual nodes, replication, consistency, CAP, which two properties to keep (SAP project round).** Sketch: ring with vnodes; each key replicated to the next R nodes; clients use quorum R/W (R+W>N for strong reads) or W=1/R=1 for speed; hinted handoff and read repair for AP; leader-based replication with Raft for CP. State your choice and justify it with the use case (e.g., user-profile store = AP; ledger = CP). (Unit 9.2–9.5)

## UNIT 12: More Expected Questions With Answers

**E1. Clustered vs non-clustered index?** Clustered: the table's rows are stored in the index order (one per table; InnoDB primary key); range scans on the key are fast. Non-clustered: a separate structure with pointers (or primary key values) to rows; many per table; lookups need an extra hop.

**E2. What is a covering index and index-only scan?** An index containing every column the query needs, so the engine never reads the table rows (`Using index` in MySQL EXPLAIN).

**E3. Why might the optimizer ignore an index?** Low selectivity (the scan is cheaper), function/expression on the column, leading wildcard `LIKE '%x'`, type mismatch, stale statistics, tiny table, `OR` conditions on different columns, not the leftmost prefix of a composite index.

**E4. `COUNT(*)` vs `COUNT(column)` vs `COUNT(DISTINCT column)` ?** `COUNT(*)` counts all rows; `COUNT(col)` counts non-NULL values; `COUNT(DISTINCT col)` counts distinct non-NULL values.

**E5. `UNION` vs `UNION ALL`; `IN` vs `EXISTS`; `JOIN` vs subquery?** `UNION` removes duplicates (extra sort/hash), `UNION ALL` keeps them (faster). `EXISTS` short-circuits on first match and is NULL-safe; `NOT IN` breaks with NULLs. Optimizers often rewrite subqueries into joins; use joins when you need columns from both tables.

**E6. `CHAR` vs `VARCHAR`; `DECIMAL` vs `FLOAT` ?** `CHAR(n)` is fixed length (padded), `VARCHAR(n)` variable. Use `DECIMAL` for money (exact), never `FLOAT/DOUBLE` (binary rounding errors).

**E7. What is a self join? Give an example.** Joining a table to itself with aliases, e.g. employees with their managers (`employee e JOIN employee m ON e.manager_id = m.emp_id`).

**E8. How do you find and delete duplicate rows?** Find: `GROUP BY cols HAVING COUNT(*) > 1`. Delete keeping one: `ROW_NUMBER() OVER (PARTITION BY cols ORDER BY id)` and delete rows with `rn > 1`, or a self-join deleting the larger id.

**E9. Stored procedure vs function; trigger; view vs materialized view?** Procedure: callable routine for actions (can modify data, multiple results); function: returns a value usable in queries. Trigger: automatic code on data change events. View: stored query, no data; materialized view: stored precomputed result, refreshed periodically.

**E10. What is SQL injection and how do you prevent it?** Malicious input altering a query when concatenated into SQL (`' OR '1'='1`). Prevent with parameterized queries/prepared statements, ORM bindings, input validation, least-privileged DB accounts, stored procedures without dynamic SQL.

**E11. Deadlock in a database: how detected and resolved?** Wait-for graph cycle → the DB picks a victim and rolls it back; or timeouts. Avoid by consistent access order, short transactions, lower isolation where acceptable, and retrying.

**E12. What is MVCC?** Multi-Version Concurrency Control: each write creates a new row version; readers see a consistent snapshot, so reads don't block writes and vice versa; old versions are purged later (PostgreSQL `VACUUM`, InnoDB undo purge).

**E13. Lost update: how do you prevent it?** Use `SELECT ... FOR UPDATE` (pessimistic lock), atomic updates (`SET balance = balance - 100`), optimistic locking with a version column, or Serializable/Repeatable Read with retries.

**E14. What is the difference between 2PL and strict 2PL?** 2PL: acquire then release (conflict-serializable); strict 2PL holds all exclusive locks until commit/abort, which also prevents cascading rollbacks and gives strict schedules.

**E15. What is a weak entity?** An entity without a sufficient key of its own that depends on an owner entity (Dependent of Employee); identified by owner key + partial key; has total participation.

**E16. BCNF vs 3NF?** BCNF: every determinant is a superkey; 3NF allows a determinant that isn't a superkey if the dependent attribute is prime. BCNF is stricter and always lossless but may lose dependency preservation; 3NF always has a lossless, dependency-preserving decomposition.

**E17. How do you check if a decomposition is lossless?** For R decomposed into R1 and R2: `(R1 ∩ R2) → R1` or `(R1 ∩ R2) → R2` must hold.

**E18. Find the candidate key of R(A,B,C,D) with FDs A→B, B→C, C→D.** `A` never appears on the right, so it must be in every key; A⁺ = ABCD, so **A** is the only candidate key.

**E19. What are OLTP vs OLAP, and star schema?** OLTP: many short transactions, normalized, row store. OLAP: heavy analytic queries, denormalized star schema (fact table + dimensions), column store.

**E20. What is the N+1 query problem?** An ORM loads a list (1 query) then issues one query per item for related data (N). Fix with a join/ `IN` batch (eager loading), `select_related/prefetch`, or DataLoader batching.

**E21. What is connection pooling and why?** Reusing a fixed set of open DB connections instead of creating one per request (connection setup is expensive; DBs have limits); tools: HikariCP, PgBouncer.

**E22. Two-phase commit: how does it work, and what's its problem?** Prepare (all participants vote and persist) → commit/abort. Problem: blocking if the coordinator fails and high latency; alternatives: sagas, consensus-based commit.

**E23. Read replicas: benefits and pitfalls?** Scale reads and improve availability; pitfalls: replication lag (stale reads), read-your-writes anomalies, failover complexity; write traffic still hits the primary.

**E24. Why do we use B+ trees instead of hash tables for primary indexes?** B+ trees support range queries, ordering, prefix searches and sorted scans, with predictable O(log n) disk reads; hash indexes only serve equality.

**E25. What is the difference between horizontal and vertical scaling?** Vertical: bigger machine (simple, limited, single point of failure). Horizontal: more machines (needs sharding/replication, more complexity, virtually unlimited).

**E26. Why does summing a sorted array run faster than an unsorted one in some programs? (Oleria COA/OS follow-up)** A plain sum takes the same time; when the loop has a **data-dependent branch** (`if (x >= 128) sum += x`), a sorted array makes the branch **predictable** (a long run of false then true), so the CPU's branch predictor rarely mispredicts and the pipeline doesn't flush; unsorted data causes frequent mispredictions. Sorted data also improves **cache/prefetch locality** for related operations.

**E27. How would you explain your project's database design in an interview?** Walk through: requirements → entities/ER → tables/keys/constraints → indexes for the main queries → transaction boundaries and isolation → scaling (cache, replicas, sharding) → trade-offs and what you'd improve. Have one concrete performance or consistency problem you solved.

*End of the DBMS and SQL notes, PYQs and expected questions.*

---

## 🧩 Visual Guide: Architectures and Diagrams

### V.1 How a DBMS executes a query

```
 SQL text
   |
 [Parser] -> syntax tree -> [Binder/Validator: tables, columns, permissions]
   |
 [Query Optimizer] -- uses statistics (row counts, histograms, index info)
   |   chooses join order, join algorithm (nested-loop / hash / sort-merge),
   |   index scan vs full table scan  -> cheapest PHYSICAL PLAN
   v
 [Execution Engine]  (iterator model: each operator calls next() on its child)
   |
 [Buffer Pool Manager]  <-- pages cached in RAM (LRU-like replacement, dirty pages)
   |
 [Storage Manager]  data files (pages/blocks of rows), index files (B+ trees)
   |
 [Transaction Manager: Lock manager (2PL) / MVCC]   [Recovery Manager: WAL log, checkpoints]
```
Use `EXPLAIN` to see the chosen plan.

### V.2 B+ tree index (Apple, Oracle: "B vs B+ trees, why indexing")

```
                        [ 30 | 60 ]                    <- internal nodes: keys + child pointers only
                 /           |            \
        [ 10 | 20 ]      [ 40 | 50 ]      [ 70 | 80 ]
        /   |    \        /   |   \        /   |   \
 leaves: [5,8]->[10,15]->[20,25]->[30,35]->[40,45]->...->[80,95]   <- ALL keys + row pointers,
                                                                     linked for range scans
```
| | B-tree | B+ tree |
|---|---|---|
| Data/row pointers | in every node | only in leaves |
| Internal node fan-out | lower | higher (only keys) → shorter tree |
| Range queries | in-order traversal across levels | scan the linked leaf list |
| Search cost | may stop early at an internal node | always reaches a leaf (predictable) |
| Used by | some file systems | almost all RDBMS indexes (InnoDB, PostgreSQL) |

*Why B+ trees and not AVL/red-black trees on disk?* Each node is one disk page holding hundreds of keys → height 3–4 for millions of rows → 3–4 disk reads per lookup. Binary trees have height ~log₂ n (≈ 20–30 reads).
**All the trees you know (Apple asked):** binary tree, BST, AVL (strictly balanced, faster lookups, more rotations), red-black (looser balance, fewer rotations: `std::map`, Java `TreeMap`), B-tree / B+ tree (disk, wide nodes), trie (prefixes), segment tree / Fenwick tree (range queries), heap (priority queue), suffix tree, k-d tree / R-tree (spatial), LSM tree (write-optimized storage: Cassandra, RocksDB).

### V.3 Index types at a glance (Oracle, Finbox, Head Digital)

```
CLUSTERED (primary) index           NON-CLUSTERED (secondary) index
table rows physically ordered        separate structure: key -> row pointer / primary key
by the key (only ONE per table)      (many per table); lookup = index search + "bookmark" fetch
```
- **Dense** (entry for every record) vs **sparse** (entry per block; needs sorted data). **Multi-level** indexes (index on the index → B+ tree). **Hash index** (equality only, O(1)), **composite** index (leftmost-prefix rule), **covering** index (query answered from the index alone), **bitmap** index (low-cardinality columns, analytics), **full-text** (inverted index).
- Cost of indexes: extra storage and slower INSERT/UPDATE/DELETE (index maintenance). Index columns used in WHERE/JOIN/ORDER BY with high selectivity.

### V.4 Transaction states and concurrency (Mathworks: "how do rollback and commit work?")

```
          +--------+   last statement    +---------------------+   log forced to disk   +-----------+
 begin -->| ACTIVE |-------------------->| PARTIALLY COMMITTED |----------------------->| COMMITTED |
          +--------+                     +---------------------+                        +-----------+
               | error / abort                   | failure
               v                                 v
          +--------+       undo using log     +---------+
          | FAILED |------------------------->| ABORTED |  -> restart or kill
          +--------+                          +---------+
```
**How commit/rollback work (Write-Ahead Logging):** before a data page change reaches disk, a log record `<T, item, old value, new value>` is written to the log. **COMMIT** = write a commit record and force the log to disk (the data pages can be flushed later). **ROLLBACK** = walk the log backwards applying old values. After a crash, **REDO** committed transactions and **UNDO** uncommitted ones (ARIES). This gives **Atomicity** and **Durability**.

**Types of transactions (Mathworks):** flat (single unit), nested/sub-transactions, distributed (span several databases: **two-phase commit**: coordinator sends PREPARE, all vote YES/NO, then COMMIT/ABORT), long-running/saga (compensating actions), read-only vs read-write; autocommit vs explicit `BEGIN … COMMIT`.

### V.5 Concurrency problems and isolation levels

| Isolation level | Dirty read | Non-repeatable read | Phantom read |
|---|---|---|---|
| Read Uncommitted | possible | possible | possible |
| Read Committed (Oracle/PostgreSQL default) | prevented | possible | possible |
| Repeatable Read (MySQL InnoDB default) | prevented | prevented | possible (InnoDB mostly prevents) |
| Serializable | prevented | prevented | prevented |

Mechanisms: **two-phase locking** (growing phase acquires, shrinking phase releases; strict 2PL holds write locks to commit), **MVCC** (readers see a snapshot, writers create new versions: readers never block writers), timestamp ordering, optimistic concurrency (validate at commit).
**Conflict vs view serializability:** a schedule is *conflict serializable* if swapping non-conflicting operations turns it into a serial schedule (check: precedence graph has no cycle); *view serializable* is broader (same reads-from and final writes) and includes blind writes; every conflict-serializable schedule is view-serializable, not vice versa.

### V.6 ER diagram example: Library Management System (Oracle, Qualcomm GenAI)

```
 +-----------+        writes (M:N)         +-----------+
 |  AUTHOR   |-----------------------------|   BOOK    |  ISBN (PK), title, publisher,
 | author_id |                             | ISBN      |  year; multi-valued genres -> BOOK_GENRE
 +-----------+                             +-----------+
                                                 | 1
                                                 | has (1:N)
                                                 v N
 +-----------+   borrows (1:N)   +-------------------+     +----------------+
 |  MEMBER   |------------------>|   LOAN            |---->|  BOOK_COPY     |  copy_id (PK), ISBN (FK),
 | member_id |  1             N  | loan_id (PK)      | N 1 | status, shelf  |  barcode
 +-----------+                   | member_id, copy_id|     +----------------+
       | 1                       | issue_date,       |
       |                         | due_date, return_ |
       | N                       | date              |
 +-----------+                   +-------------------+
 |  FINE /   |<-- generated when return_date > due_date (late-return payment, paid_on, amount)
 |  PAYMENT  |
 +-----------+
 Tables: AUTHOR, BOOK, BOOK_AUTHOR(ISBN, author_id), GENRE, BOOK_GENRE(ISBN, genre_id),
         BOOK_COPY, MEMBER, LOAN, PAYMENT(loan_id, amount, paid_on), RESERVATION
 History = all LOAN rows for a member (never delete; mark returned)
```

### V.7 Normalization walk-through (Oleria: "convert a students table to 2NF, 3NF")

```
STUDENT_COURSE(student_id, course_id, student_name, dept_id, dept_name, course_name, grade)
key = (student_id, course_id)

FDs: student_id -> student_name, dept_id        (partial dependency on part of the key)
     course_id  -> course_name                  (partial)
     dept_id    -> dept_name                    (transitive via student_id)
     (student_id, course_id) -> grade

2NF (remove partial dependencies):
   STUDENT(student_id, student_name, dept_id, dept_name)
   COURSE(course_id, course_name)
   ENROLLMENT(student_id, course_id, grade)

3NF (remove transitive dependencies):
   STUDENT(student_id, student_name, dept_id)
   DEPARTMENT(dept_id, dept_name)
   COURSE(course_id, course_name)
   ENROLLMENT(student_id, course_id, grade)
```
**How far to normalize? (Apple)** Up to 3NF/BCNF for transactional (write-heavy) systems: no update anomalies, less redundancy. For **read-heavy** systems/analytics, deeper normalization means more joins at read time, so selectively **denormalize** (precomputed columns, materialized views, star schemas) and accept controlled redundancy.

### V.8 Sharding vs partitioning vs replication (Oracle, SAP)

```
 PARTITIONING: split one table inside ONE database server
     orders_2024 | orders_2025 | orders_2026   (range / list / hash partitions)

 SHARDING: horizontal partitioning ACROSS servers (each shard = separate DB)
     user_id hash -> shard A (users 0..)  shard B  shard C   <- consistent hashing to add shards

 REPLICATION: copies of the SAME data on several servers
     primary (writes) --> replica 1, replica 2 (reads, failover)
```
Sharding scales writes and storage; costs: cross-shard joins/transactions, re-sharding, hotspots (pick a good shard key). Replication scales reads and gives availability; costs: replication lag (eventual consistency) or slower synchronous writes.

### V.9 OLTP vs OLAP, row vs column storage (Atlassian Data Engineer)

| | OLTP (row store) | OLAP / warehouse (column store) |
|---|---|---|
| Workload | many small reads/writes of whole rows | scans + aggregates over few columns of many rows |
| Storage | rows contiguous (MySQL, PostgreSQL) | each column contiguous (Parquet, ORC, BigQuery, Snowflake, Redshift) |
| Benefits | fast point lookups/updates | read only needed columns, high compression (similar values), vectorized execution |
| Schema | normalized | star/snowflake schema (fact + dimension tables), denormalized |

**Data warehouse** = central store of integrated historical data for analytics, loaded by **ETL/ELT** pipelines. **Parquet**: columnar file format with row groups → column chunks → pages, per-column compression/encoding and min/max statistics for predicate push-down.

### V.10 SQL vs NoSQL decision guide (Apple, Mathworks, SAP)

```
Need multi-row ACID transactions, complex joins, fixed schema?        -> SQL (PostgreSQL, MySQL)
Massive write throughput, flexible schema, horizontal scale first?   -> NoSQL:
   key-value (Redis, DynamoDB)  - sessions, caches, carts
   document (MongoDB)           - JSON-like entities, catalogs, profiles
   wide-column (Cassandra)      - time series, huge write volume
   graph (Neo4j)                - relationships, recommendations, fraud rings
   search (Elasticsearch)       - full-text search, logs
```
**Redis sessions (Finbox):** session id in a cookie → Redis key `session:<id>` → hash of user data with a TTL (`EXPIRE`) refreshed on activity; in-memory (fast), shared by all app servers (stateless servers), persistence via RDB snapshots/AOF.

## ➕ Gaps Filled: Seniors' Questions

- **Students who cleared exactly 2 rounds (SAP):**
```sql
SELECT student_id
FROM interview_result
WHERE status = 'CLEARED'
GROUP BY student_id
HAVING COUNT(DISTINCT round_no) = 2;
```
- **Only X interviews per day (LIMIT/OFFSET):** day d's batch = `SELECT * FROM students ORDER BY registered_at LIMIT X OFFSET (d-1)*X;`
- **Highest salary in each department, with department name (Oracle):**
```sql
SELECT e.ename, e.salary, d.dname
FROM emp e JOIN dept d ON e.dno = d.dno
WHERE e.salary = (SELECT MAX(salary) FROM emp WHERE dno = e.dno);
-- or with a window function:
SELECT ename, salary, dname FROM (
  SELECT e.*, d.dname, DENSE_RANK() OVER (PARTITION BY e.dno ORDER BY e.salary DESC) AS rk
  FROM emp e JOIN dept d ON e.dno = d.dno) t
WHERE rk = 1;
```
- **Second highest salary:** `SELECT MAX(salary) FROM emp WHERE salary < (SELECT MAX(salary) FROM emp);` or `DENSE_RANK() = 2`.
- **Why is RAM faster than secondary storage? (Oracle)** RAM is electronic with ~100 ns random access and byte addressability over a wide memory bus; HDDs need mechanical seeks (~5–10 ms) and rotation, SSDs need flash reads through a controller (~50–100 µs) and are block-addressed. Sequential reads on disk are far faster than random reads (no repeated seeks), which is why databases use large **blocks/pages** (4–16 KB), B+ trees (few page reads), and sequential log writes. **Block size trade-off:** larger blocks → fewer I/Os for scans, but more wasted space and more data read for point lookups.
- **Primary key vs candidate key vs foreign key:** candidate keys = all minimal sets of attributes that uniquely identify a row; one is chosen as the **primary key** (not null, unique); the others are alternate keys (UNIQUE constraints); a **super key** is any superset; a **foreign key** references another table's key (referential integrity).
- **Domain integrity constraints (Finbox):** data type, NOT NULL, CHECK (e.g. `amount > 0`), DEFAULT, UNIQUE, ENUM/lookup tables; choose them to reject invalid data at the database level.

---

## 📘 Additions: Remaining Concepts

*Added so that every concept from the MCQ-practice notes is covered here too.*

### D.1 DBMS basics and ER model extras

- **File system vs DBMS:** DBMS removes redundancy/inconsistency, gives concurrent access, recovery, security, integrity constraints and a query language. **Disadvantages of a DBMS:** cost, complexity, performance overhead for simple apps, single point of failure if not replicated.
- **Three-schema architecture:** external (views) / conceptual (logical schema) / internal (physical storage); **logical data independence** (change the conceptual schema without changing views) is harder than **physical data independence**.
- **DBMS architecture tiers:** 1-tier (DB and app on the same machine), 2-tier (client app talks directly to the DB server), 3-tier (client → application server → DB; the web norm: security, scalability).
- **DBA** responsibilities: schema definition, storage structures, access control, backup/recovery, tuning, monitoring.
- **Attributes:** simple vs composite, single-valued vs **multivalued** (double ellipse → becomes a separate table), stored vs **derived** (age from DOB; dashed ellipse), key attribute (underlined), NULL-able. **Weak entity:** no key of its own; identified by its owner + partial key (double rectangle, identifying relationship double diamond).
- **Cardinality:** 1:1, 1:N, N:1, M:N; **participation:** total (double line) vs partial. Mapping to tables: 1:N → foreign key on the N side; M:N → a separate relationship table with both keys; 1:1 → FK on either side (prefer the total-participation side). **Specialization/generalization** (ISA), **aggregation** (relationship treated as an entity).
- **Stored vs calculated data; soft delete** (an `is_deleted`/`deleted_at` flag instead of removing the row: keeps history, needs filtering everywhere).

### D.2 Relational model, algebra and calculus

- **Relation** = table; **tuple** = row; **attribute** = column; **degree** = number of attributes; **cardinality** = number of tuples; **domain** = allowed values. Integrity: entity integrity (PK not NULL), **referential integrity (a foreign key is either NULL or exists in the referenced table)**, domain constraints. Referential actions: `ON DELETE CASCADE / SET NULL / RESTRICT`.
- **Relational algebra (procedural):**

| Operation | Symbol | Meaning |
|---|---|---|
| Selection | σ_condition(R) | rows satisfying a condition (commutative: σa(σb(R)) = σb(σa(R))) |
| Projection | π_attrs(R) | columns; removes duplicates |
| Union / Intersection / Difference | R ∪ S, R ∩ S, R − S | need **union compatibility** (same degree, compatible domains) |
| Cartesian product | R × S | every pair; degree adds, cardinality multiplies |
| Rename | ρ | rename relation/attributes |
| Joins | ⋈ | theta join, equi-join, **natural join** (equal common attributes, one copy kept), outer joins (left/right/full) |
| Division | R ÷ S | tuples of R related to **all** tuples of S ("students who took all courses") |

  Basic operators: σ, π, ∪, −, ×, ρ (others are derived: ∩ = R − (R − S), join = σ over ×).
- **Relational calculus (non-procedural):** **Tuple Relational Calculus** `{t | P(t)}` (variables range over tuples) and **Domain Relational Calculus** `{⟨x, y⟩ | P(x, y)}` (variables range over attribute values). Safe calculus expressions are equal in power to relational algebra (relational completeness); SQL is based on TRC.

### D.3 SQL extras

- **Clause execution order:** FROM → JOIN → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT. Hence **aggregates aren't allowed in WHERE** (use HAVING), and SELECT aliases can't be used in WHERE.
- **Pattern matching:** `LIKE '_a%'` = strings whose 2nd character is 'a'; `%` any sequence, `_` exactly one character.
- **NULL rules:** `NULL = NULL` is unknown (use `IS NULL`); aggregates ignore NULLs except `COUNT(*)`; `COUNT(col)` skips NULLs; `NOT IN` with a NULL in the subquery returns no rows (use `NOT EXISTS`).
- **DELETE vs TRUNCATE vs DROP:** DML row-by-row, WHERE allowed, can roll back, fires triggers / DDL removes all rows fast, resets identity, minimal logging / DDL removes the table definition too. **DDL** (CREATE, ALTER, DROP, TRUNCATE), **DML** (SELECT, INSERT, UPDATE, DELETE), **DCL** (GRANT, REVOKE), **TCL** (COMMIT, ROLLBACK, SAVEPOINT).
- **Window functions:** `ROW_NUMBER()` (1,2,3,4), `RANK()` (1,2,2,4: gaps), `DENSE_RANK()` (1,2,2,3: no gaps), `NTILE(n)`, `LAG/LEAD` (previous/next row), `SUM(...) OVER (PARTITION BY ... ORDER BY ...)` (running totals); unlike GROUP BY they keep every row.
- **Other objects:** views (virtual tables; updatable if simple), materialized views (stored, refreshed), **stored procedures vs functions** (a **function returns a value** and can be used inside SQL; **a procedure needn't** return one, can have OUT params and run transactions), **triggers** (auto-run on INSERT/UPDATE/DELETE: auditing, derived columns), cursors, `UNION` (removes duplicates) vs `UNION ALL`, `EXISTS` vs `IN`, correlated subqueries.

### D.4 Normalization theory extras

- **Armstrong's axioms:** reflexivity (Y ⊆ X ⇒ X → Y), augmentation (X → Y ⇒ XZ → YZ), transitivity; derived: union, decomposition, pseudo-transitivity.
- **Attribute closure X⁺:** start with X, repeatedly add RHS of any FD whose LHS ⊆ current set. **Checking whether an FD X→Y follows from F:** compute X⁺ under F; if Y ⊆ X⁺ it follows. **X is a super key iff X⁺ = all attributes.**
- **Key finding shortcut:** attributes that **never appear on any RHS** belong to every candidate key; attributes only on the RHS are in no key; try the "never on RHS" set first, then add attributes from both sides.
  *Example:* R(A,B,C,D), F = {A→B, B→C, C→A}. D is never on any RHS, so it is in every key. (AD)⁺ = ABCD → AD is a key; similarly BD and CD. Candidate keys: AD, BD, CD.
- **Minimal (canonical) cover:** (1) split RHS into single attributes, (2) remove extraneous LHS attributes, (3) remove redundant FDs.
- **Decomposition properties:** **lossless-join** (natural join gives back exactly the original; for two relations: **R1 ∩ R2 → R1 or R1 ∩ R2 → R2** must hold; otherwise **lossy** = spurious tuples) and **dependency preservation** (each FD checkable within one relation). **3NF decomposition is always achievable** with both properties; BCNF is always lossless but may lose dependencies.
- **Normal forms quick check (for MCQs):** for each FD X → A: BCNF needs X to be a super key; 3NF also allows A to be a prime attribute; 2NF forbids a non-prime attribute depending on part of a key; **the highest NF is the weakest condition that holds for all FDs.** **Every 2-attribute relation is in BCNF.**
- **4NF:** no non-trivial **multivalued dependencies** X →→ Y unless X is a super key (e.g. employee's skills and languages independent → split). **5NF (PJNF):** no join dependencies not implied by keys.

### D.5 Transactions, concurrency and recovery extras

- **Lock compatibility:** shared (S) compatible with S only; exclusive (X) compatible with nothing. Lock upgrade S → X; intention locks for hierarchies.
- **2PL variants:** basic 2PL ensures conflict serializability but **NOT deadlock freedom** and can cause cascading rollbacks; **strict 2PL** (hold X locks until commit: no cascading aborts); **rigorous 2PL** (hold all locks until commit); **conservative (static) 2PL** (acquire all locks before starting: **deadlock-free**, but less concurrency).
- **Timestamp-based protocol:** each transaction gets TS(T); each item keeps read_TS and write_TS. A read is rejected if a younger transaction already wrote the item; a write is rejected if a younger transaction already read or wrote it; rejected transactions restart with a new timestamp. Deadlock-free (no waiting) but may starve. **Thomas write rule:** if T wants to write X but a younger transaction already wrote X, simply **ignore** T's outdated write instead of aborting (allows some view-serializable schedules).
- **Deadlock handling in DBMS:** wait-for graph detection + abort a victim; prevention with **wait-die** (older waits, younger dies) and **wound-wait** (older wounds/aborts younger, younger waits); timeouts.
- **Schedules:** serial, serializable, **recoverable** (T commits only after the transactions it read from commit), **cascadeless** (read only committed data), strict.
- **Recovery:** log-based: **deferred update** (write to the DB only after commit → only REDO needed, no UNDO) vs **immediate update** (DB updated before commit → both UNDO and REDO); **checkpoints** limit how much log to scan; **shadow paging** (copy-on-write page table; no log, but fragmentation); ARIES (WAL + repeating history).
- **Database locks vs latches:** locks protect logical data for a transaction's duration (deadlock detection, user-visible); latches are short-lived lightweight mutexes protecting in-memory structures (buffer pages, B+ tree nodes).

### D.6 Indexing and storage extras

- **File organizations:** heap (unordered, fast inserts), sequential/sorted, hashed (static vs dynamic hashing: extendible, linear), clustered files.
- **B+ tree maintenance:** insertion splits a full node and pushes a key up (the tree grows at the root); deletion may **merge/redistribute** with a sibling when a node falls below half full. Order p: internal nodes have ⌈p/2⌉..p children. **Pros:** balanced (equal-depth leaves), O(log n) search/insert/delete, efficient range scans.
- **RAID and storage** are in the OS notes; buffer manager replacement uses LRU/clock with pinning.

### D.7 NoSQL and advanced extras

- **NoSQL properties:** flexible / schema-less data models, horizontal scaling, **BASE** (basically available, soft state, eventually consistent) vs ACID.
- **CAP choices:** **CP** systems (HBase, MongoDB with majority writes, etcd/ZooKeeper) refuse requests during partitions to stay consistent; **AP** systems (Cassandra, DynamoDB default, CouchDB) stay available and reconcile later. PACELC adds: else (no partition) trade Latency vs Consistency.
- **Replication modes:** primary–replica (single leader), **multi-master** (writes anywhere; conflict resolution needed: last-writer-wins, vector clocks, CRDTs), leaderless/quorum (R + W > N).
- **Sharding strategies:** range-based, hash-based, **directory-based** (a lookup service maps keys to shards: flexible re-sharding, but the directory is a dependency), geo-based.
- **Distributed databases:** **homogeneous** (same DBMS everywhere) vs **heterogeneous** (different DBMSs, needs middleware); fragmentation (horizontal/vertical), transparency.
- **Data warehouse vs data mart vs data lake:** warehouse = integrated, subject-oriented, historical store for the whole organization; **data mart** = a subject-specific subset (sales, finance); data lake = raw data in any format (schema-on-read). OLAP operations: roll-up, drill-down, slice, dice, pivot.
- **Security:** **authentication vs authorization**, GRANT/REVOKE, roles, views for column/row-level restriction, encryption at rest and in transit, SQL injection prevention (parameterized queries), auditing.
