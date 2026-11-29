<!-- model: GPT Plus (ChatGPT web UI; Thinking effort raised x2 via Ctrl+Shift+M before send; model selector label not exposed in snapshot — recorded honestly per batch guide); conversation: https://chatgpt.com/c/6b0c1126-2e84-83ea-b171-876bd37441fd -->

Relational Databases and SQL Fundamentals

Interview focus: SQL execution order, JOIN cardinality, aggregation, window functions, NULL semantics, database normalization, and the connection between SQL and database internals.

Difficulty: Fundamentals → Intermediate
Prerequisites: Basic programming and data structures
SQL dialect: Standard SQL where possible, with PostgreSQL-style syntax for examples. MySQL, SQL Server, and PostgreSQL differences are noted where relevant.

1. The 30-second mental model
1.1 What is a relational database?

A relational database organizes data into tables, where each row represents a record and each column represents an attribute. Relationships between records are established through keys.

However, storing data in tables is not what makes a relational database powerful. A CSV file can also store rows and columns.

The fundamental value of a relational database is that it maintains structured data under explicit correctness guarantees, even when multiple users read and modify it concurrently.

Capability

	

CSV / ordinary file

	

Relational database




Schema

	

Application-defined

	

Database-enforced types




Data integrity

	

Application responsibility

	

Constraints




Unique identifiers

	

Manual checking

	

Primary and unique keys




Relationships

	

Manually maintained

	

Foreign keys




Querying

	

Scan or custom code

	

SQL and query optimizer




Concurrent writes

	

Manual coordination

	

Locks, MVCC, isolation




Atomic operations

	

Manual implementation

	

Transactions




Crash recovery

	

Manual implementation

	

Transaction logs and recovery




Efficient lookup

	

Usually full scan

	

Indexes

A file-based application can implement these capabilities, but a relational database provides them as part of its engine.

1.2 Intuition: a bank ledger

Imagine a bank maintaining customers' account balances.

With a CSV file:

Plain text
account_id,name,balance
101,Alice,1000
102,Bob,500

Alice transfers $200 to Bob. The application must perform two modifications:

Plain text
Alice: 1000 → 800
Bob:    500 → 700

What happens if the application crashes after deducting Alice's money but before crediting Bob?

What happens if two employees simultaneously modify Alice's balance?

What happens if someone creates a duplicate account ID?

A relational database provides mechanisms to address these problems.

SQL
BEGIN;

UPDATE accounts
SET balance = balance - 200
WHERE account_id = 101;

UPDATE accounts
SET balance = balance + 200
WHERE account_id = 102;

COMMIT;

This demonstrates atomicity. A production implementation must additionally validate account existence, sufficient funds, concurrent updates, and duplicate transfer requests.

1.3 Four fundamental mechanisms

Mechanism

	

Purpose

	

Example




Schema

	

Define valid data structure

	

balance DECIMAL(12,2)




Constraints

	

Enforce data invariants

	

CHECK (balance >= 0)




Transactions

	

Group operations into one logical unit

	

Transfer money




Concurrency control

	

Coordinate simultaneous operations

	

Prevent lost updates

1.4 Keys you must understand

Key

	

Meaning




Primary key

	

Uniquely identifies each row; cannot be NULL




Foreign key

	

References a key in another or the same table




Candidate key

	

Minimal set of columns that uniquely identifies a row




Composite key

	

Key consisting of multiple columns




Surrogate key

	

Artificial identifier, such as an auto-increment ID




Natural key

	

Identifier derived from business data

Interview answer (30 seconds):

A relational database is not simply a collection of tables. It is a data management system that uses schemas, constraints, transactions, and concurrency control to maintain data integrity. SQL provides a declarative interface, while the database engine determines how to execute queries efficiently and recover from failures.

2. Core SQL and logical execution order
2.1 The six essential SQL clauses

Consider an orders table:

order_id

	

user_id

	

amount

	

status




101

	

1

	

100

	

PAID




102

	

1

	

200

	

PAID




103

	

2

	

80

	

PAID




104

	

2

	

500

	

CANCELLED




105

	

3

	

150

	

PAID




106

	

3

	

250

	

PAID

Question: Find the two customers with the highest paid order totals, considering only customers who have spent at least $200.

SQL
SELECT
    user_id,
    SUM(amount) AS total_spent
FROM orders
WHERE status = 'PAID'
GROUP BY user_id
HAVING SUM(amount) >= 200
ORDER BY total_spent DESC
LIMIT 2;

Result:

user_id

	

total_spent




3

	

400




1

	

300

2.2 Logical execution order

SQL is written in one order but logically evaluated in another.

Written order

Logical order

1. SELECT

1. FROM / JOIN

Identify source rows

2. FROM

2. WHERE

Filter individual rows

3. WHERE

3. GROUP BY

Form groups

4. GROUP BY

4. HAVING

Filter groups

5. HAVING

5. SELECT

Calculate output columns

6. ORDER BY

6. ORDER BY

Sort result

7. LIMIT

7. LIMIT

Restrict result size
Interactive SQL execution walkthrough
Step 1 of 7
Previous
Next
FROM
Read all six source rows.

order_id

	

user_id

	

amount

	

status


101	1	100	PAID
102	1	200	PAID
103	2	80	PAID
104	2	500	CANCELLED
105	3	150	PAID
106	3	250	PAID
6 rows
2.3 Why execution order matters

Trap 1: Using an aggregate inside WHERE

Incorrect:

SQL
SELECT user_id, SUM(amount)
FROM orders
WHERE SUM(amount) >= 200
GROUP BY user_id;

WHERE operates before grouping, so the aggregate is not available at that stage.

Correct:

SQL
SELECT user_id, SUM(amount)
FROM orders
GROUP BY user_id
HAVING SUM(amount) >= 200;

Trap 2: Using a SELECT alias inside WHERE

Incorrect in standard SQL:

SQL
SELECT amount * 0.9 AS discounted_price
FROM orders
WHERE discounted_price > 100;

The alias does not exist yet when WHERE is logically evaluated.

Correct:

SQL
SELECT amount * 0.9 AS discounted_price
FROM orders
WHERE amount * 0.9 > 100;

Alternatively, calculate the alias in a subquery and filter it in the outer query.

Trap 3: LIMIT without ORDER BY

SQL
SELECT *
FROM orders
LIMIT 3;

This returns three rows, but SQL does not guarantee which three.

For deterministic results:

SQL
SELECT *
FROM orders
ORDER BY amount DESC, order_id ASC
LIMIT 3;

The second sorting column resolves ties.

2.4 WHERE vs HAVING

Feature

	

WHERE

	

HAVING




Filters

	

Individual rows

	

Groups




Logical evaluation

	

Before grouping

	

After grouping




Aggregate expressions

	

Generally not allowed

	

Allowed




Example

	

amount > 100

	

SUM(amount) > 100

Important distinction: Logical execution order is not physical execution order. A query optimizer can reorder joins, push predicates down, and choose indexes, provided it preserves the query's semantics.

3. JOINs
3.1 Mental model

A JOIN combines rows from two tables according to a matching condition.

It does not simply merge columns. It produces a result row for each qualifying combination of input rows.

Consider the following two tables.

users

id

	

name




1

	

Alice




2

	

Bob




3

	

Carol

orders

id

	

user_id

	

amount




101

	

1

	

100




102

	

1

	

200




103

	

2

	

80




104

	

NULL

	

50

Alice matches two orders, Bob matches one, and Carol matches none.

3.2 Six types of JOIN

INNER JOIN

Only matched rows

LEFT JOIN

Keep every left row

RIGHT JOIN

Keep every right row

FULL JOIN

Keep both sides

CROSS JOIN

Every possible pair

SELF JOIN

Join a table to itself

These diagrams illustrate row preservation, not duplicate multiplicity. SQL JOINs can produce multiple rows from the same input row.

3.3 INNER JOIN vs LEFT JOIN
JOIN result explorer
INNER
LEFT
RIGHT
FULL

SELECT u.name, o.id, o.amount
FROM users u
INNER JOIN orders o
    ON u.id = o.user_id;

name	order_id	amount


Alice

	

101

	

100




Alice

	

102

	

200




Bob

	

103

	

80

3 result rows · Only matching records

The critical difference is:

INNER JOIN removes unmatched rows.

LEFT JOIN preserves unmatched left rows and fills right-side columns with NULL.

RIGHT JOIN does the opposite.

FULL OUTER JOIN preserves unmatched rows from both sides.

CROSS JOIN produces the Cartesian product: here, 3 × 4 = 12 rows.

A self-join uses two aliases for the same table, commonly for hierarchical relationships or comparing records.

MySQL does not directly support FULL OUTER JOIN; PostgreSQL does.

3.4 Self-join example

An employee table contains each employee's manager ID.

id

	

name

	

manager_id




1

	

Alice

	

NULL




2

	

Bob

	

1




3

	

Carol

	

1




4

	

David

	

2

SQL
SELECT
    e.name AS employee,
    m.name AS manager
FROM employees e
LEFT JOIN employees m
    ON e.manager_id = m.id;

Result:

employee

	

manager




Alice

	

NULL




Bob

	

Alice




Carol

	

Alice




David

	

Bob

3.5 Classic trap: LEFT JOIN becomes INNER JOIN

Suppose you want every customer, including those with no paid orders.

Incorrect:

SQL
SELECT u.id, o.id
FROM users u
LEFT JOIN orders o
    ON u.id = o.user_id
WHERE o.status = 'PAID';

For users without orders, o.status is NULL. The WHERE condition evaluates to UNKNOWN, so those users disappear.

Correct:

SQL
SELECT u.id, o.id
FROM users u
LEFT JOIN orders o
    ON u.id = o.user_id
   AND o.status = 'PAID';

ON controls which rows match. WHERE controls which resulting rows survive.

This distinction is especially important for outer joins.

3.6 Classic trap: JOIN fan-out inflates aggregates

This is one of the most important SQL interview problems because it also causes real production reporting errors.

Suppose Alice has two orders and three payment records.

orders

order_id

	

amount




101

	

100




102

	

200

payments

payment_id

	

amount




201

	

50




202

	

100




203

	

150

Both tables contain user_id = 1.

Incorrect query:

SQL
SELECT
    u.id,
    SUM(o.amount) AS order_total,
    SUM(p.amount) AS payment_total
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
LEFT JOIN payments p ON u.id = p.user_id
GROUP BY u.id;

Intermediate rows for Alice:

order_id

	

order_amount

	

payment_id

	

payment_amount




101

	

100

	

201

	

50




101

	

100

	

202

	

100




101

	

100

	

203

	

150




102

	

200

	

201

	

50




102

	

200

	

202

	

100




102

	

200

	

203

	

150

The effect of JOIN fan-out
Correct order total
$300
Incorrect JOIN total
$900
Order totals

Correct

$300

Fan-out

$900

Payment totals

Correct

$300

Fan-out

$600

The intermediate result has 2 × 3 = 6 rows. Every order appears three times, and every payment appears twice.

The fix: aggregate each one-to-many relationship before joining.

SQL
WITH order_totals AS (
    SELECT user_id, SUM(amount) AS total
    FROM orders
    GROUP BY user_id
),
payment_totals AS (
    SELECT user_id, SUM(amount) AS total
    FROM payments
    GROUP BY user_id
)
SELECT
    u.id,
    COALESCE(o.total, 0) AS order_total,
    COALESCE(p.total, 0) AS payment_total
FROM users u
LEFT JOIN order_totals o ON u.id = o.user_id
LEFT JOIN payment_totals p ON u.id = p.user_id;

Correct result for Alice:

user_id

	

order_total

	

payment_total




1

	

300

	

300

Do not fix this using SUM(DISTINCT amount). Two legitimate orders may both cost $100, and SUM(DISTINCT amount) would incorrectly count only one.

Interview rule: Before writing a JOIN, identify the cardinality of every relationship: one-to-one, one-to-many, or many-to-many. Before writing an aggregate, identify the granularity of the intermediate result.

4. Aggregation and window functions
4.1 GROUP BY vs window functions

The fundamental distinction:

GROUP BY collapses multiple rows into one row per group. Window functions calculate values across related rows while preserving individual rows.

Consider an employees table. Salaries are annual salaries in USD.

id

	

name

	

department

	

salary




1

	

Alice

	

Engineering

	

150,000




2

	

Bob

	

Engineering

	

130,000




3

	

Carol

	

Engineering

	

130,000




4

	

David

	

Engineering

	

100,000




5

	

Eve

	

Trading

	

180,000




6

	

Frank

	

Trading

	

160,000




7

	

Grace

	

Trading

	

140,000

Using GROUP BY:

SQL
SELECT department, AVG(salary) AS avg_salary
FROM employees
GROUP BY department;

Result:

department

	

avg_salary




Engineering

	

127,500




Trading

	

160,000

Seven rows become two.

Using a window function:

SQL
SELECT
    name,
    department,
    salary,
    AVG(salary) OVER (
        PARTITION BY department
    ) AS dept_avg
FROM employees;

Result:

name

	

department

	

salary

	

dept_avg




Alice

	

Engineering

	

150,000

	

127,500




Bob

	

Engineering

	

130,000

	

127,500




Carol

	

Engineering

	

130,000

	

127,500




David

	

Engineering

	

100,000

	

127,500




Eve

	

Trading

	

180,000

	

160,000




Frank

	

Trading

	

160,000

	

160,000




Grace

	

Trading

	

140,000

	

160,000

All seven rows remain.

4.2 Window function syntax
SQL
function_name(...) OVER (
    PARTITION BY column
    ORDER BY column
    ROWS BETWEEN ... AND ...
)

Component

	

Purpose




OVER

	

Defines the window over which a function operates




PARTITION BY

	

Divides rows into independent groups




ORDER BY

	

Determines the order within each partition




ROWS / RANGE

	

Defines the window frame used by frame-sensitive functions

PARTITION BY resembles GROUP BY, but it does not collapse rows.

4.3 ROW_NUMBER vs RANK vs DENSE_RANK
SQL
SELECT
    name,
    salary,
    ROW_NUMBER() OVER (
        ORDER BY salary DESC, id
    ) AS row_num,
    RANK() OVER (
        ORDER BY salary DESC
    ) AS salary_rank,
    DENSE_RANK() OVER (
        ORDER BY salary DESC
    ) AS dense_rank
FROM employees
WHERE department = 'Engineering';

Result:

name

	

salary

	

ROW_NUMBER

	

RANK

	

DENSE_RANK




Alice

	

150,000

	

1

	

1

	

1




Bob

	

130,000

	

2

	

2

	

2




Carol

	

130,000

	

3

	

2

	

2




David

	

100,000

	

4

	

4

	

3

ROW_NUMBER: unique sequential numbers, even for ties.

RANK: tied values share a rank, and subsequent ranks skip positions.

DENSE_RANK: tied values share a rank, without gaps.

A useful mnemonic:

Plain text
ROW_NUMBER : 1, 2, 3, 4
RANK       : 1, 2, 2, 4
DENSE_RANK : 1, 2, 2, 3
4.4 Classic interview question: top 2 highest-paid employees per department

A normal LIMIT 2 would return only two employees across the entire company.

Instead, calculate rankings independently within each department.

SQL
WITH ranked AS (
    SELECT
        id,
        name,
        department,
        salary,
        ROW_NUMBER() OVER (
            PARTITION BY department
            ORDER BY salary DESC, id ASC
        ) AS rn
    FROM employees
)
SELECT name, department, salary
FROM ranked
WHERE rn <= 2
ORDER BY department, rn;

Result:

name

	

department

	

salary




Alice

	

Engineering

	

150,000




Bob

	

Engineering

	

130,000




Eve

	

Trading

	

180,000




Frank

	

Trading

	

160,000

Why use a CTE? Window functions are logically evaluated after WHERE, so most SQL dialects do not allow filtering their results directly in the same query's WHERE clause.

Some analytical databases support QUALIFY specifically for this purpose.

Clarify the tie policy with the interviewer. Do they want exactly two employees, or everyone whose salary qualifies for the top two ranks?

Top-N per department simulator
ROW_NUMBER
RANK
DENSE_RANK
Rank cutoff
1
2
3

ROW_NUMBER() OVER (
  PARTITION BY department
  ORDER BY salary DESC, id
)
-- Outer filter: rank <= 2

Engineering

Alice

$150k

#1

Bob

$130k

#2

Carol

$130k

#3

David

$100k

#4

Trading

Eve

$180k

#1

Frank

$160k

#2

Grace

$140k

#3

Returned rows

4
Returns at most N employees per department with deterministic tie-breaking.
4.5 LAG and LEAD

These functions are particularly useful in trading, time-series analysis, and financial data engineering.

Suppose we have the following daily prices:

trade_date

	

close_price




2026-01-05

	

100




2026-01-06

	

105




2026-01-07

	

102




2026-01-08

	

108

SQL
SELECT
    trade_date,
    close_price,
    LAG(close_price) OVER (
        ORDER BY trade_date
    ) AS prev_close,
    LEAD(close_price) OVER (
        ORDER BY trade_date
    ) AS next_close
FROM daily_prices;

Result:

trade_date

	

close

	

prev_close

	

next_close




Jan 5

	

100

	

NULL

	

105




Jan 6

	

105

	

100

	

102




Jan 7

	

102

	

105

	

108




Jan 8

	

108

	

102

	

NULL

To calculate daily percentage returns across multiple stocks:

SQL
WITH prices AS (
    SELECT
        symbol,
        trade_date,
        close_price,
        LAG(close_price) OVER (
            PARTITION BY symbol
            ORDER BY trade_date
        ) AS prev_close
    FROM daily_prices
)
SELECT
    symbol,
    trade_date,
    100.0 * (close_price - prev_close)
          / NULLIF(prev_close, 0) AS return_pct
FROM prices;

For the example data:

Date

	

Daily return




Jan 5

	

NULL




Jan 6

	

+5.00%




Jan 7

	

−2.86%




Jan 8

	

+5.88%

In a backtesting interview, explicitly mention that using LEAD as a trading signal can introduce look-ahead bias, because future observations would not have been available at decision time.

4.6 Running SUM and moving averages

Suppose an executed trade log contains signed position changes:

trade_id

	

quantity




1

	

+100




2

	

−30




3

	

+50




4

	

−80




5

	

−40

SQL
SELECT
    trade_id,
    quantity,
    SUM(quantity) OVER (
        ORDER BY trade_id
        ROWS BETWEEN UNBOUNDED PRECEDING
                 AND CURRENT ROW
    ) AS position
FROM trades;
Running net position
0
35
70
105
140
Trade 1
Trade 2
Trade 3
Trade 4
Trade 5
Trade 1: Net position 100
Trade 2: Net position 70
Trade 3: Net position 120
Trade 4: Net position 40
Trade 5: Net position 0

Trade

	

Quantity

	

Position




1

	

+100

	

100




2

	

−30

	

70




3

	

+50

	

120




4

	

−80

	

40




5

	

−40

	

0

A three-observation moving average:

SQL
AVG(close_price) OVER (
    PARTITION BY symbol
    ORDER BY trade_date
    ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
)

The first two observations have incomplete windows unless explicitly filtered.

ROWS vs RANGE

Consider three trades:

trade_id

	

time

	

quantity




1

	

09:30

	

10




2

	

09:30

	

20




3

	

09:31

	

5

trade_id

	

Running SUM with ROWS*

	

Running SUM with RANGE




1

	

10

	

30




2

	

30

	

30




3

	

35

	

35

*Assuming ROWS uses ORDER BY time, trade_id, while RANGE uses ORDER BY time.

ROWS counts individual rows. A RANGE frame ending at the current value includes peer rows with the same ordering value.

Many databases use a default RANGE frame for aggregate window functions with ORDER BY.

For deterministic running totals, explicitly specify the frame and a unique ordering key.

5. Subqueries vs CTEs vs temporary tables

All three mechanisms help decompose a complex query into smaller steps. They differ primarily in scope, reuse, and materialization behavior.

5.1 Subquery

Find employees whose salaries exceed the company average:

SQL
SELECT name, salary
FROM employees
WHERE salary > (
    SELECT AVG(salary)
    FROM employees
);

A subquery can appear in SELECT, FROM, WHERE, and other supported clauses.

A correlated subquery references the outer query:

SQL
SELECT e.name, e.salary
FROM employees e
WHERE e.salary > (
    SELECT AVG(e2.salary)
    FROM employees e2
    WHERE e2.department = e.department
);

This finds employees earning more than their department average.

Conceptually, the inner query is evaluated for each outer row. However, the optimizer may decorrelate it into a more efficient execution plan.

5.2 CTE (Common Table Expression)

The same problem expressed with a CTE:

SQL
WITH dept_avg AS (
    SELECT
        department,
        AVG(salary) AS avg_salary
    FROM employees
    GROUP BY department
)
SELECT e.name, e.salary
FROM employees e
JOIN dept_avg d
    ON e.department = d.department
WHERE e.salary > d.avg_salary;

Result:

name

	

salary




Alice

	

150,000




Bob

	

130,000




Carol

	

130,000




Eve

	

180,000

A CTE gives an intermediate logical result a meaningful name. It is particularly helpful for multi-stage aggregation, recursive queries, and window-function filtering.

5.3 Temporary table
SQL
CREATE TEMP TABLE dept_avg AS
SELECT
    department,
    AVG(salary) AS avg_salary
FROM employees
GROUP BY department;

CREATE INDEX idx_temp_dept
ON dept_avg(department);

SELECT e.name, e.salary
FROM employees e
JOIN dept_avg d
    ON e.department = d.department
WHERE e.salary > d.avg_salary;

Unlike an ordinary CTE, a temporary table is an actual intermediate database object. It can generally be queried by subsequent statements within its lifetime and can have indexes.

5.4 Comparison

Feature

	

Subquery

	

CTE

	

Temporary table




Scope

	

Containing statement

	

Single statement

	

Usually session or transaction




Readability

	

Good for simple logic

	

Good for complex pipelines

	

Good for multi-statement workflows




Reuse across statements

	

No

	

No

	

Yes




Explicit indexes

	

No

	

No

	

Yes




Materialization

	

Optimizer-dependent

	

Engine and query-dependent

	

Yes




Creation overhead

	

Low

	

Low

	

Additional writes and setup

5.5 Is a CTE a performance optimization?

Not necessarily. A CTE is primarily a query-structuring mechanism.

In PostgreSQL 12 and later, eligible non-recursive, side-effect-free CTEs may be inlined. Materialization can also be requested explicitly.

SQL
WITH data AS MATERIALIZED (
    SELECT *
    FROM large_table
)
SELECT *
FROM data
WHERE id = 42;

Materializing this result could force the database to process far more data than necessary, preventing the outer filter from being pushed down into the underlying scan.

Other database engines apply different merging and materialization rules.

Practical decision:

Situation

	

Prefer




Simple membership or scalar calculation

	

Subquery




Readable multi-stage analytical SQL

	

CTE




Large intermediate result reused across multiple queries

	

Temporary table




Intermediate result requires an explicit index

	

Temporary table




Hierarchical or recursive traversal

	

Recursive CTE

When asked which is faster, explain the relevant factors: intermediate result size, repeated computation, predicate pushdown, indexing, memory usage, disk spills, and optimizer behavior.

Use EXPLAIN or EXPLAIN ANALYZE to verify rather than guessing from SQL syntax.

6. NULL semantics

NULL is one of the most frequently misunderstood concepts in SQL.

6.1 NULL means missing or unknown

NULL is not:

Zero.

An empty string.

Boolean FALSE.

A normal value comparable through ordinary equality operators.

An important correction to the common phrase NULL != NULL:

SQL
NULL = NULL       -- UNKNOWN
NULL <> NULL      -- UNKNOWN
NULL IS NULL      -- TRUE
NULL IS NOT NULL  -- FALSE

Both equality and inequality comparisons involving NULL generally evaluate to UNKNOWN, not TRUE.

6.2 Three-valued logic

SQL operates with three logical states:

TRUE

FALSE

UNKNOWN

AND truth table

AND

	

TRUE

	

FALSE

	

UNKNOWN




TRUE

	

TRUE

	

FALSE

	

UNKNOWN




FALSE

	

FALSE

	

FALSE

	

FALSE




UNKNOWN

	

UNKNOWN

	

FALSE

	

UNKNOWN

OR truth table

OR

	

TRUE

	

FALSE

	

UNKNOWN




TRUE

	

TRUE

	

TRUE

	

TRUE




FALSE

	

TRUE

	

FALSE

	

UNKNOWN




UNKNOWN

	

TRUE

	

UNKNOWN

	

UNKNOWN

NOT UNKNOWN remains UNKNOWN.

In a WHERE clause, only TRUE survives. Both FALSE and UNKNOWN are filtered out.

6.3 Comparing NULL incorrectly

Consider:

id

	

bonus




1

	

1000




2

	

NULL




3

	

0

Incorrect:

SQL
SELECT *
FROM employees
WHERE bonus = NULL;

Result: zero rows.

Correct:

SQL
SELECT *
FROM employees
WHERE bonus IS NULL;

Result: employee 2.

Another trap:

SQL
SELECT *
FROM employees
WHERE bonus <> 1000;

This returns employee 3, not employee 2.

To include missing bonuses:

SQL
WHERE bonus <> 1000
   OR bonus IS NULL;

PostgreSQL also provides IS DISTINCT FROM for NULL-safe comparison.

6.4 COUNT(*) vs COUNT(column)
SQL
SELECT
    COUNT(*) AS total_rows,
    COUNT(bonus) AS known_bonuses,
    SUM(bonus) AS total_bonus,
    AVG(bonus) AS avg_bonus
FROM employees;

Result:

total_rows

	

known_bonuses

	

total_bonus

	

avg_bonus




3

	

2

	

1000

	

500

COUNT(*) counts all rows. COUNT(column) counts non-NULL values. SUM, AVG, MIN, and MAX generally ignore NULL values.

If every bonus is NULL, SUM(bonus) returns NULL rather than zero.

This is why reports often use:

SQL
COALESCE(SUM(bonus), 0)
6.5 COUNT with LEFT JOIN

Find how many orders each customer has:

SQL
SELECT
    u.id,
    COUNT(*) AS wrong_count,
    COUNT(o.id) AS correct_count
FROM users u
LEFT JOIN orders o
    ON u.id = o.user_id
GROUP BY u.id;

Using the earlier users/orders example:

user_id

	

COUNT(*)

	

COUNT(o.id)




1

	

2

	

2




2

	

1

	

1




3

	

1

	

0

Carol has no orders, but the LEFT JOIN creates a NULL-extended result row. COUNT(*) counts that row.

Use COUNT(o.id) to count matched orders, assuming o.id cannot be NULL in actual order records.

6.6 NOT IN with NULL

Suppose:

SQL
SELECT id
FROM users
WHERE id NOT IN (1, NULL);

You might expect every user except user 1.

Actual result: zero rows.

For user 2, the expression is equivalent to:

SQL
2 <> 1 AND 2 <> NULL

-- TRUE AND UNKNOWN = UNKNOWN

The row is filtered out.

For anti-join problems, prefer:

SQL
SELECT u.id
FROM users u
WHERE NOT EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.user_id = u.id
);

This finds users who have no matching order without the same NULL contamination problem.

6.7 NULL and unique constraints
SQL
CREATE TABLE users (
    id INT PRIMARY KEY,
    email VARCHAR(255) UNIQUE
);

Can two users have NULL emails?

Database

	

Default single-column UNIQUE behavior




PostgreSQL

	

Multiple NULL values allowed




MySQL

	

Multiple NULL values allowed




SQLite

	

Multiple NULL values allowed




SQL Server

	

Normally only one NULL allowed

PostgreSQL supports UNIQUE NULLS NOT DISTINCT to treat NULL values as equal for uniqueness enforcement.

If the business requirement is that every user has an email and no two users share one, the clearest definition is:

SQL
email VARCHAR(255) NOT NULL UNIQUE

A related interview trap is that a CHECK constraint generally rejects FALSE but accepts UNKNOWN.

SQL
salary DECIMAL(12,2) CHECK (salary > 0)

This alone does not prevent NULL salaries. Add NOT NULL if required.

7. Database normalization: 1NF, 2NF and 3NF
7.1 Why normalization exists

Normalization is the process of organizing relational data to reduce unnecessary redundancy and prevent inconsistencies caused by inserts, updates, and deletes.

Imagine an online shopping system initially storing everything in one table.

Unnormalized table:

order_id

	

customer

	

products

	

quantities




101

	

Alice

	

Keyboard, Mouse

	

1, 2




102

	

Bob

	

Mouse

	

1

Problems: querying individual products is awkward, quantity-to-product relationships are implicit, and ordinary foreign keys cannot validate the individual comma-separated product IDs.

7.2 First Normal Form (1NF): atomic attributes

Store one product per order line.

order_id

	

product_id

	

customer_id

	

customer_name

	

product_name

	

quantity




101

	

10

	

1

	

Alice

	

Keyboard

	

1




101

	

20

	

1

	

Alice

	

Mouse

	

2




102

	

20

	

2

	

Bob

	

Mouse

	

1

Assuming a product appears at most once per order, the composite primary key is:

SQL
PRIMARY KEY (order_id, product_id)

Each attribute now contains a single value from its intended domain.

However, customer information is repeated for every product in the order.

7.3 Second Normal Form (2NF): no partial dependency

A table must satisfy 1NF, and every non-prime attribute must depend on the whole of every candidate key, not merely a subset.

In the current table:

Plain text
(order_id, product_id) → quantity

order_id   → customer_id, customer_name
product_id → product_name

quantity depends on the complete key.

But customer information depends only on order_id, and product information depends only on product_id.

Decompose into three tables:

orders

order_id

	

customer_id

	

customer_name




101

	

1

	

Alice




102

	

2

	

Bob

products

product_id

	

product_name




10

	

Keyboard




20

	

Mouse

order_items

order_id

	

product_id

	

quantity




101

	

10

	

1




101

	

20

	

2




102

	

20

	

1

Now the partial dependencies are removed.

7.4 Third Normal Form (3NF): remove transitive dependencies

The orders table still has the following dependency:

Plain text
order_id → customer_id → customer_name

Customer name depends on customer ID, which in turn depends on order ID.

If Alice makes 100 orders and changes her name, the database must update 100 rows.

Move customer information to a separate customers table.

Normalized order-system schema
PK = primary key · FK = foreign key · 1:N = one-to-many relationship

Technically, 3NF requires that for every nontrivial functional dependency 
𝑋
→
𝐴
X→A, either 
𝑋
X is a superkey or 
𝐴
A is a prime attribute. Removing transitive dependencies between ordinary non-key attributes is the common practical interpretation.

7.5 What problems does normalization prevent?

Anomaly

	

Example




Update anomaly

	

Changing Alice's name requires updating many order rows




Insertion anomaly

	

Cannot add a new product without creating an order




Deletion anomaly

	

Deleting the last order for a product accidentally deletes its product information

7.6 Normal forms at a glance

Normal form

	

Core requirement

	

Removes




1NF

	

Atomic attributes

	

Repeating groups




2NF

	

No partial dependency of non-prime attributes

	

Partial-key dependencies




3NF

	

Non-key dependencies satisfy 3NF rules

	

Typical transitive dependencies




BCNF

	

Every nontrivial determinant is a superkey

	

Remaining determinant anomalies

A common mnemonic is:

Every non-key attribute should depend on the key, the whole key, and nothing but the key.

It is useful for intuition, although it is not a complete formal definition for all schemas with overlapping candidate keys.

7.7 When to deliberately denormalize

Normalization improves integrity, but highly normalized schemas may require additional joins.

Denormalization can be justified when the read workload is large, the required queries are known, and repeated computation or joins have been measured as bottlenecks.

Example

	

Benefit

	

Cost




Store total_amount in orders

	

Avoid aggregating all order items on every read

	

Must keep totals synchronized




Store daily revenue summaries

	

Faster analytical dashboards

	

Refresh delay or maintenance overhead




Store latest market quote separately

	

Fast symbol lookup

	

Must handle stale or out-of-order events




Materialized views

	

Precomputed analytical results

	

Storage and refresh overhead

An important distinction: storing unit_price in order_items is not necessarily redundant data.

A product's current catalog price might be $120, while the historical order was executed at $100. These represent different business facts.

Good interview answer: Start with normalized transactional tables for correctness. Add denormalized read models or summaries only for measured access patterns, with an explicit synchronization strategy.

8. End-to-end example: a tiny order system

This section combines schema design, constraints, joins, aggregates, CTEs, and window functions into one realistic exercise.

8.1 Database schema
SQL
CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE
);

CREATE TABLE products (
    product_id INT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    price DECIMAL(10, 2) NOT NULL
        CHECK (price >= 0)
);

CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    customer_id INT NOT NULL,
    status VARCHAR(20) NOT NULL
        CHECK (
            status IN (
                'PENDING', 'PAID', 'CANCELLED'
            )
        ),
    created_at TIMESTAMP NOT NULL,
    FOREIGN KEY (customer_id)
        REFERENCES customers(customer_id)
);

CREATE TABLE order_items (
    order_id INT NOT NULL,
    product_id INT NOT NULL,
    quantity INT NOT NULL
        CHECK (quantity > 0),
    unit_price DECIMAL(10, 2) NOT NULL
        CHECK (unit_price >= 0),

    PRIMARY KEY (order_id, product_id),

    FOREIGN KEY (order_id)
        REFERENCES orders(order_id),

    FOREIGN KEY (product_id)
        REFERENCES products(product_id)
);

Design decisions:

DECIMAL is used instead of floating-point types for monetary values.

unit_price preserves the price at the time of purchase.

The composite key prevents duplicate product lines within the same order.

Foreign keys prevent orphaned order items.

Status constraints prevent invalid status names, but do not enforce legal status transitions.

If duplicate product lines must be supported, introduce a separate order_item_id primary key.

8.2 Sample data

customers

customer_id

	

name




1

	

Alice




2

	

Bob




3

	

Carol




4

	

David

products

product_id

	

name

	

price




10

	

Keyboard

	

100




20

	

Mouse

	

50




30

	

Monitor

	

300

orders

order_id

	

customer_id

	

status

	

created_at




101

	

1

	

PAID

	

Jan 1




102

	

1

	

PAID

	

Jan 3




103

	

2

	

PAID

	

Jan 2




104

	

2

	

CANCELLED

	

Jan 4




105

	

3

	

PAID

	

Jan 5

order_items

order_id

	

product_id

	

quantity

	

unit_price




101

	

10

	

1

	

100




101

	

20

	

2

	

50




102

	

30

	

1

	

300




103

	

20

	

3

	

50




104

	

30

	

1

	

300




105

	

10

	

2

	

100




105

	

20

	

1

	

50

Manually calculated paid order totals:

order_id

	

customer

	

total




101

	

Alice

	

200




102

	

Alice

	

300




103

	

Bob

	

150




105

	

Carol

	

250

Total paid revenue: $900.

8.3 Interview query 1: total spending per customer

Question: Return all customers, their number of paid orders, and total spending. Include customers who have never ordered.

SQL
SELECT
    c.customer_id,
    c.name,
    COUNT(DISTINCT o.order_id) AS paid_orders,
    COALESCE(
        SUM(oi.quantity * oi.unit_price), 0
    ) AS total_spent
FROM customers c
LEFT JOIN orders o
    ON c.customer_id = o.customer_id
   AND o.status = 'PAID'
LEFT JOIN order_items oi
    ON o.order_id = oi.order_id
GROUP BY c.customer_id, c.name
ORDER BY total_spent DESC, c.customer_id;

Result:

customer_id

	

name

	

paid_orders

	

total_spent




1

	

Alice

	

2

	

500




3

	

Carol

	

1

	

250




2

	

Bob

	

1

	

150




4

	

David

	

0

	

0

Alice

$500

Carol

$250

Bob

$150

David

$0

Why this query is correct:

The status filter is inside ON, preserving customers without paid orders.

COUNT(DISTINCT o.order_id) avoids counting an order once for every order item.

SUM operates at the order-item granularity.

COALESCE converts the missing spending total to zero.

8.4 Interview query 2: the top two products by paid revenue
SQL
SELECT
    p.product_id,
    p.name,
    SUM(oi.quantity) AS units_sold,
    SUM(oi.quantity * oi.unit_price) AS revenue
FROM order_items oi
JOIN orders o
    ON oi.order_id = o.order_id
JOIN products p
    ON oi.product_id = p.product_id
WHERE o.status = 'PAID'
GROUP BY p.product_id, p.name
ORDER BY revenue DESC, p.product_id
LIMIT 2;

Intermediate product totals:

Product

	

Units sold

	

Revenue




Keyboard

	

3

	

300




Mouse

	

6

	

300




Monitor

	

1

	

300

All three products have the same revenue.

The query returns:

product_id

	

name

	

units_sold

	

revenue




10

	

Keyboard

	

3

	

300




20

	

Mouse

	

6

	

300

This is deterministic because of the secondary sort by product_id.

However, if the requirement is to include ties, all three products should appear. Replace LIMIT with a ranking-based filter using DENSE_RANK or RANK, according to the requested tie policy.

This is precisely the kind of edge case that separates a good interview answer from a memorized one.

8.5 Interview query 3: each customer's latest paid order

A common interview question is to retrieve the latest complete record per group.

Incorrect:

SQL
SELECT
    customer_id,
    MAX(created_at),
    order_id
FROM orders
GROUP BY customer_id;

This is invalid in strict SQL because order_id is neither grouped nor aggregated nor functionally determined by customer_id. In permissive modes, it may return an unrelated order ID.

Correct:

SQL
WITH order_totals AS (
    SELECT
        order_id,
        SUM(quantity * unit_price) AS total
    FROM order_items
    GROUP BY order_id
),
ranked_orders AS (
    SELECT
        o.customer_id,
        o.order_id,
        o.created_at,
        ot.total,
        ROW_NUMBER() OVER (
            PARTITION BY o.customer_id
            ORDER BY o.created_at DESC,
                     o.order_id DESC
        ) AS rn
    FROM orders o
    LEFT JOIN order_totals ot
        ON o.order_id = ot.order_id
    WHERE o.status = 'PAID'
)
SELECT
    c.name,
    r.order_id,
    r.created_at,
    r.total
FROM customers c
LEFT JOIN ranked_orders r
    ON c.customer_id = r.customer_id
   AND r.rn = 1
ORDER BY c.customer_id;

Result:

name

	

order_id

	

created_at

	

total




Alice

	

102

	

Jan 3

	

300




Bob

	

103

	

Jan 2

	

150




Carol

	

105

	

Jan 5

	

250




David

	

NULL

	

NULL

	

NULL

Notice that Bob's latest order overall is order 104, but it is cancelled. Filtering paid orders before ranking ensures that we obtain his latest paid order.

8.6 Test cases a strong candidate should mention

Whenever writing interview SQL, mentally test the following cases.

SQL edge-case checklist

0/8
Customer with no orders
Order with multiple order items
Cancelled order that must be excluded
Two records with the same timestamp
Two products with identical revenue
Nullable fields and missing relationships
Empty input table
Multiple matching rows on both sides of a JOIN
9. Common misconceptions and interview follow-ups
9.1 Common misconceptions

Misconception

	

Correct understanding




SQL executes in the order it is written

	

Logical evaluation starts from FROM; physical execution is optimizer-dependent




JOIN always returns one row per source record

	

One-to-many and many-to-many joins can multiply rows




LEFT JOIN always preserves every left row in the final result

	

A later WHERE condition can remove unmatched rows




NULL equals NULL

	

Ordinary equality evaluates to UNKNOWN




COUNT(*) and COUNT(col) are interchangeable

	

COUNT(col) ignores NULL values




GROUP BY and PARTITION BY are equivalent

	

GROUP BY collapses rows; window functions preserve them




CTEs automatically improve performance

	

They may be inlined or materialized; the execution plan determines cost




DISTINCT fixes incorrect JOINs

	

It may hide cardinality errors or remove legitimate records




LIMIT returns the first inserted rows

	

No deterministic row order without ORDER BY




Primary key and foreign key are both automatically indexed

	

Primary keys generally create supporting indexes; foreign-key indexing is engine-dependent




Transactions prevent every concurrency anomaly

	

Guarantees depend on isolation level and the operations used




More indexes always improve performance

	

Indexes accelerate some reads but increase write and storage costs

9.2 Rapid-fire interview questions

Use these flashcards to practice recalling the answer before revealing it.

Question 1 of 20
0 mastered
What is the difference between WHERE and HAVING?
Try answering aloud in one or two sentences.
Reveal answer
Previous
Next
10. How SQL connects to indexes, transactions, and system design

Knowing how to write correct SQL is only the first layer. Trading firms and technology companies frequently extend database questions from query semantics into performance, concurrency, and distributed-system correctness.

10.1 Indexes: from correct SQL to fast SQL

Suppose the interviewer asks:

There are 100 million orders. How would you efficiently retrieve the latest 10 orders belonging to a customer?

SQL
SELECT *
FROM orders
WHERE customer_id = 123
ORDER BY created_at DESC, order_id DESC
LIMIT 10;

Without a suitable index, the database may scan a large portion of the table, filter rows, and sort the matching records.

Create a composite index:

SQL
CREATE INDEX idx_orders_customer_time
ON orders (
    customer_id,
    created_at DESC,
    order_id DESC
);

Conceptually:

Plain text
(customer_id, created_at, order_id)

Customer 121
    Jan 15
    Jan 10

Customer 123
    Jan 20  ← start here
    Jan 18
    Jan 16
    ...
    Stop after 10 matching rows

Customer 125
    Jan 19

The index enables the database to find the relevant customer range and retrieve records in the desired order without necessarily sorting every matching row.

Follow-up concepts:

Concept

	

Why it matters




B+ tree

	

Efficient equality and range lookups




Composite index

	

Supports multi-column query patterns




Leftmost prefix

	

Index column order affects supported access paths




Covering index

	

May avoid fetching additional table data




Selectivity

	

Determines how useful an index is for filtering




Query execution plan

	

Shows the optimizer's chosen access strategy




Write amplification

	

Every relevant index must be maintained during writes

Example: applying a function to an indexed column may prevent an ordinary index range scan.

Less index-friendly:

SQL
WHERE DATE(created_at) = '2026-01-01'

More index-friendly:

SQL
WHERE created_at >= '2026-01-01 00:00:00'
  AND created_at <  '2026-01-02 00:00:00'

Expression indexes are another possible solution.

10.2 Physical JOIN algorithms

SQL describes the logical relationship between tables. The optimizer chooses how to implement that relationship physically.

Algorithm

	

Mechanism

	

Suitable scenarios




Nested Loop Join

	

Iterate outer rows and look up inner matches

	

Small outer table or indexed inner table




Hash Join

	

Build a hash table and probe it

	

Large equijoins with sufficient memory




Sort-Merge Join

	

Traverse two ordered input streams

	

Sorted inputs or large joins benefiting from ordering

For two tables of sizes 
𝑁
N and 
𝑀
M:

Naive nested loop: 
𝑂
(
𝑁
𝑀
)
O(NM).

Indexed nested loop: approximately 
𝑂
(
𝑁
log
⁡
𝑀
+
𝐾
)
O(NlogM+K) with a suitable B-tree index.

Hash join: expected 
𝑂
(
𝑁
+
𝑀
+
𝐾
)
O(N+M+K), assuming efficient hashing and sufficient memory.

Merge join: 
𝑂
(
𝑁
+
𝑀
+
𝐾
)
O(N+M+K) if both inputs are already sorted; sorting introduces additional cost.

Here, 
𝐾
K is the number of output rows. No algorithm can avoid the cost of producing a genuinely enormous result.

These are simplified algorithmic costs. Actual database performance also depends heavily on disk I/O, memory, cache locality, parallelism, and data distribution.

10.3 Transactions: ACID

Property

	

Definition

	

Order system example




Atomicity

	

All operations succeed together or are rolled back

	

Creating an order and its items




Consistency

	

Valid transactions preserve defined invariants

	

Inventory cannot become negative




Isolation

	

Controls how concurrent transactions interact

	

Two customers attempting to buy the same item




Durability

	

Committed changes survive failures within the configured guarantees

	

Paid order survives a database restart

Consistency does not mean the database automatically understands every business rule. Developers must correctly express those rules through constraints, transaction logic, or other mechanisms.

10.4 Concurrency: selling the last item

Suppose only one product remains in inventory.

Incorrect implementation:

SQL
SELECT stock
FROM inventory
WHERE product_id = 10;

-- Application checks stock > 0.

UPDATE inventory
SET stock = stock - 1
WHERE product_id = 10;

Two concurrent transactions can both observe stock equal to 1.

Race condition: two customers, one item
Illustrative interleaving under an isolation level that permits this pattern, without a nonnegative-stock constraint.

A better approach is an atomic conditional update:

SQL
UPDATE inventory
SET stock = stock - 1
WHERE product_id = 10
  AND stock > 0;

Check the affected row count:

Affected rows

	

Meaning




1

	

Inventory successfully reserved




0

	

Product unavailable or not found

For a typical PostgreSQL READ COMMITTED transaction, concurrent updates to the same row are coordinated by the database, and the waiting updater rechecks the condition against the updated row. At stronger isolation levels, a conflicting transaction may instead fail and require retry.

Also enforce the invariant at schema level:

SQL
stock INT NOT NULL CHECK (stock >= 0)

When inventory reservation and order creation must succeed together, place both operations inside a transaction.

An alternative approach is pessimistic locking:

SQL
BEGIN;

SELECT stock
FROM inventory
WHERE product_id = 10
FOR UPDATE;

-- Validate stock and create the order.

UPDATE inventory
SET stock = stock - 1
WHERE product_id = 10;

COMMIT;

This leads directly to deeper interview topics: row-level locks, optimistic locking, MVCC, transaction isolation, deadlocks, lock contention, and retry policies.

10.5 Isolation levels

The classical SQL isolation-level guarantees are:

Isolation level

	

Dirty read

	

Non-repeatable read

	

Phantom read




Read Uncommitted

	

Possible

	

Possible

	

Possible




Read Committed

	

Prevented

	

Possible

	

Possible




Repeatable Read

	

Prevented

	

Prevented

	

Possible*




Serializable

	

Prevented

	

Prevented

	

Prevented

Definitions:

Dirty read: reading another transaction's uncommitted changes.

Non-repeatable read: reading the same record twice and observing different committed values.

Phantom read: repeating a predicate query and observing a different matching row set.

Write skew: concurrent transactions make individually valid changes that jointly violate an invariant.

*Individual engines may provide stronger guarantees than the classical table. For example, PostgreSQL's Repeatable Read prevents phantom reads but can permit write skew.

Serializable isolation aims to produce outcomes equivalent to some serial execution order. It does not mean every transaction literally runs one at a time.

10.6 System design: cinema ticket booking

A relational database is particularly useful for systems where correctness is more important than unrestricted write throughput.

Consider a cinema ticket booking system.

A seat must not be sold twice for the same movie showing.

SQL
CREATE TABLE seat_inventory (
    showtime_id BIGINT NOT NULL,
    seat_id BIGINT NOT NULL,
    status VARCHAR(20) NOT NULL
        CHECK (
            status IN (
                'AVAILABLE', 'HELD', 'SOLD'
            )
        ),
    held_by BIGINT,
    hold_expires_at TIMESTAMP,

    PRIMARY KEY (showtime_id, seat_id)
);

Atomic seat reservation:

SQL
UPDATE seat_inventory
SET status = 'HELD',
    held_by = 123,
    hold_expires_at =
        CURRENT_TIMESTAMP + INTERVAL '5 minutes'
WHERE showtime_id = 1001
  AND seat_id = 25
  AND status = 'AVAILABLE';

Only a successful update reserves the seat. For a multi-seat booking, all reservations should succeed atomically or be rolled back.

Seat inventory state machine

A production implementation also needs expired-hold reclamation, ownership verification, payment idempotency, and coordination between payment confirmation and reservation expiry.

The database is the authoritative source of seat ownership. Redis can accelerate availability lookups or temporary coordination, but a cache alone should not be the final guarantee against overselling.

10.7 Trading systems: where relational databases fit

Workload

	

Key requirements

	

Common storage approach




Order management

	

State transitions, uniqueness, consistency

	

Relational database




Executed trade records

	

Durability, auditability, idempotency

	

Relational database and event log




Account balances

	

Transactional integrity

	

Relational database / ledger




Historical market data

	

Large time-series scans

	

Time-series or columnar storage




Live order book

	

Extremely low latency

	

In-memory data structures




Risk reporting

	

Aggregation across large datasets

	

Analytical database

For example, an exchange may deliver the same execution report more than once. A unique constraint on the external execution ID can prevent double-counting a trade.

SQL
CREATE TABLE executions (
    execution_id VARCHAR(100) PRIMARY KEY,
    order_id BIGINT NOT NULL,
    symbol VARCHAR(20) NOT NULL,
    side VARCHAR(4) NOT NULL
        CHECK (side IN ('BUY', 'SELL')),
    quantity BIGINT NOT NULL
        CHECK (quantity > 0),
    price DECIMAL(18, 6) NOT NULL
        CHECK (price > 0),
    executed_at TIMESTAMP NOT NULL
);

PostgreSQL idempotent insertion:

SQL
INSERT INTO executions (
    execution_id,
    order_id,
    symbol,
    side,
    quantity,
    price,
    executed_at
)
VALUES (
    'EX-10001',
    501,
    'AAPL',
    'BUY',
    100,
    150.25,
    CURRENT_TIMESTAMP
)
ON CONFLICT (execution_id) DO NOTHING;

A repeated delivery does not create a duplicate execution row. However, updating account balances or publishing downstream events must also be made idempotent and transactionally coordinated.

If a duplicate execution ID arrives with different economic details, it should be investigated rather than silently treated as a valid replay.

This is how a seemingly basic SQL constraint connects to distributed-system concepts such as at-least-once delivery, idempotency, reconciliation, and transactional outbox patterns.

11. Interview revision cheat sheet

Problem

	

SQL pattern




Filter individual records

	

WHERE




Filter aggregate results

	

HAVING




Combine matching records

	

INNER JOIN




Preserve unmatched records

	

LEFT JOIN




Find missing relationships

	

NOT EXISTS




Find duplicates

	

GROUP BY ... HAVING COUNT(*) > 1




Count matching child records

	

COUNT(child.id)




Remove fan-out inflation

	

Pre-aggregate before joining




Top N records per group

	

ROW_NUMBER()




Top N distinct values per group

	

DENSE_RANK()




Latest record per group

	

ROW_NUMBER() with descending timestamp




Previous or next observation

	

LAG() / LEAD()




Cumulative total

	

SUM() OVER (...)




Moving average

	

AVG() OVER (... ROWS ...)




Conditional aggregation

	

SUM(CASE WHEN ... END)




Handle missing values

	

COALESCE()




Prevent division by zero

	

NULLIF(denominator, 0)




Structure complex queries

	

WITH / CTE




Avoid duplicate insertions

	

UNIQUE constraint + conflict handling




Prevent inventory overselling

	

Atomic conditional UPDATE




Optimize filtering and sorting

	

Composite index




Investigate slow SQL

	

EXPLAIN ANALYZE

12. Recommended learning roadmap

For database interview preparation, I would organize the database section of a technical wiki into the following pages rather than putting everything into one enormous database article.

01

Relational Databases & SQL Current chapter

JOIN, aggregation, windows, NULL, normalization

02

Indexes & Query Optimization

B+ trees, composite indexes, execution plans, JOIN algorithms

03

Transactions & ACID

Isolation levels, concurrency anomalies, atomicity

04

MVCC & Database Locks

Snapshots, optimistic/pessimistic locks, deadlocks

05

Database Storage Engines

Pages, buffer pools, WAL, redo/undo logs, LSM trees

06

Distributed Databases

Replication, sharding, consistency, distributed transactions

07

Redis & NoSQL

Data structures, persistence, caching, eviction policies

08

Database Interview Questions

SQL exercises, concurrency scenarios, performance diagnosis

The most important habits to develop throughout these chapters are:

Identify data granularity. What exactly does one row represent at each stage of a query?

Understand cardinality. How many rows can each JOIN produce?

Consider edge cases. What happens with NULL, ties, empty inputs, and duplicate records?

Define correctness invariants. What must remain true even under concurrent operations?

Understand physical cost. How will the database access, filter, join, sort, and aggregate the data?

A junior candidate demonstrates that they can write SQL. A strong engineering candidate demonstrates that their SQL remains correct under edge cases, efficient at scale, and safe under concurrent access.

Scope note: The examples use illustrative datasets and predominantly PostgreSQL-compatible SQL. Results have been derived from the supplied sample data rather than executed against a live database. Engine-specific optimizer behavior, isolation guarantees, and syntax should be verified when implementing these examples in a particular database.